# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude Code (claude-sonnet-4-6) throughout this project. Here is an honest account of how and where:

**Codebase orientation:** I asked the AI to read each service file and summarize its responsibilities, key functions, and any patterns it noticed. This helped me build a mental model faster than reading cold — but I verified every claim by re-reading the relevant sections myself. In particular, the AI flagged the `[:-1]` slice in `playlist_service.py` and the missing `create_notification()` call in `rate_song()` during the initial read-through.

**Bug identification:** For each bug, I read the code myself first to form a hypothesis, then asked the AI to confirm or challenge my reading. For Bug #1 (streak), I already suspected the weekday guard was wrong before asking; the AI confirmed that `weekday()` returns 6 for Sunday and that the condition was inverting the logic. For Bug #2 (feed), I asked: "What's the difference between a 24-hour rolling window and a calendar-day boundary?" — useful clarification.

**Code I wrote without AI:** All five fixes are single-line or small targeted changes. I wrote them directly after identifying the root cause. The `create_notification()` call added to `rate_song()` was modeled directly on the existing call in `add_to_playlist()` in the same file — no AI needed, just pattern matching.

**Where AI was wrong or incomplete:** The second Explore agent initially said the feed service had "no bugs" (because the 24-hour window is technically functional, just semantically wrong). I caught this by re-reading the issue description carefully and tracing what "friends listening now" is supposed to mean.

---

## Codebase Map

### Main Files and Their Roles

**`app.py`**
Flask application factory. Exports a `db = SQLAlchemy()` singleton and a `create_app()` function that configures the database (SQLite by default), registers the four route blueprints, and calls `db.create_all()`. Never imported directly as a running server — always invoked via `FLASK_APP=app:create_app flask run`.

**`models.py`**
Defines all five SQLAlchemy models and three association tables:
- `User` — username, email, `listening_streak` (int), `last_listened_at` (datetime), friends (self-referential many-to-many via `friendships` table)
- `Song` — title, artist, album, genre, `shared_by` (FK to User), tags (many-to-many via `song_tags`)
- `ListeningEvent` — records each listen: `user_id`, `song_id`, `listened_at`
- `Rating` — a user's score (1–5) for a song; unique constraint on (user_id, song_id)
- `Playlist` — name, `created_by`, `is_collaborative`; songs via `playlist_entries` join table (which adds `position`, `added_by`, `added_at` columns)
- `Notification` — `user_id`, `notification_type`, `body`, `read` flag

All IDs are UUID strings. All models have `to_dict()` for JSON serialization.

**`routes/`** — Four blueprints, one per domain:
- `songs.py` — `/songs/search`, `/songs/<id>`, `/songs/<id>/rate`, `/songs/<id>/listen`
- `users.py` — `/users/<id>`, `/users/<id>/streak`, `/users/<id>/notifications`
- `feed.py` — `/feed/<id>/listening-now`, `/feed/<id>/activity`
- `playlists.py` — CRUD for playlists and `/playlists/<id>/songs`

Routes do input parsing and JSON response formatting only. All business logic is delegated to services.

**`services/`** — Five service modules, each responsible for one domain:
- `streak_service.py` — `record_listening_event()`, `update_listening_streak()`, `get_streak()`
- `feed_service.py` — `get_friends_listening_now()`, `get_activity_feed()`
- `notification_service.py` — `create_notification()`, `add_to_playlist()`, `rate_song()`, `get_notifications()`
- `playlist_service.py` — `create_playlist()`, `get_playlist_songs()`, `get_playlist()`
- `search_service.py` — `search_songs()`, `get_song()`

**`seed_data.py`**
Drops and recreates all tables, then inserts 5 users, 10 tags, 13 songs (including songs with 0, 1, and 3+ tags), 3 playlists with songs, and listening events at varying timestamps (recent and older). Designed to reproduce all five bugs.

### Data Flow: User rates a song → notification sent to sharer

1. Client sends `POST /songs/<song_id>/rate` with `{ "user_id": "...", "score": 4 }`
2. `routes/songs.py` parses the request body and calls `notification_service.rate_song(user_id, song_id, score)`
3. `rate_song()` validates score range, fetches Song and User from DB, checks for an existing Rating, then upserts the Rating record and commits.
4. *(After the fix)* `rate_song()` calls `create_notification(user_id=song.shared_by, ...)` to notify the song's original sharer.
5. `create_notification()` inserts a `Notification` row and commits.
6. The route returns a 200 JSON response with the rating data.

### Patterns observed
- Every route delegates immediately to a service — zero business logic in route handlers.
- Services import `db` from `app` and `models` from `models`. No service calls another service except `notification_service` importing `playlist_service.get_playlist_songs` (for deduplication in `add_to_playlist`).
- All timestamps are stored and compared in UTC.

---

## Root Cause Analyses

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it**

After seeding the database, I called `GET /playlists/<playlist_id>/songs` on a playlist with 5 songs. The response contained only 4 songs. Adding a sixth song via `POST /playlists/<playlist_id>/songs` and re-fetching returned 5 songs — the previously-missing 5th appeared, but the new 6th was now missing. This matched the bug report exactly.

**How I found the root cause**

I went straight to `services/playlist_service.py` (the issue description pointed to it). Reading `get_playlist_songs()`, the SQL query looked correct — it joins `playlist_entries`, filters by playlist, and orders by position. The last line immediately stood out:

```python
return [song.to_dict() for song in songs[:-1]]
```

Python's `[:-1]` slice notation returns all elements except the last. The query fetches every song correctly; the slice silently discards the final one.

**The root cause**

`songs[:-1]` was used instead of `songs`. Python's slice `[:-1]` returns all items up to (but not including) the last. This dropped exactly one song — the highest-position entry — on every call. Because the playlist is ordered by insertion position, the newest song always had the highest position value and was always the one removed.

**My fix and side-effect check**

Changed line 66:
```python
# Before
return [song.to_dict() for song in songs[:-1]]
# After
return [song.to_dict() for song in songs]
```

I verified with two playlists from the seed data. Both returned their correct full song counts. I checked `get_playlist()` (metadata only) and `create_playlist()` — neither touch `songs[:-1]`, so no related code was affected. The existing test `test_playlist_returns_all_songs` (previously failing) now passes.

---

### Issue #1 — My listening streak keeps resetting

**How I reproduced it**

I used the Flask shell to simulate the Saturday → Sunday scenario directly against the service function:

```python
from services.streak_service import update_listening_streak
from models import User
from app import create_app, db
from datetime import datetime, timezone

app = create_app()
with app.app_context():
    user = db.session.query(User).first()
    saturday = datetime(2024, 6, 15, 12, 0, 0, tzinfo=timezone.utc)
    sunday = datetime(2024, 6, 16, 12, 0, 0, tzinfo=timezone.utc)
    update_listening_streak(user, saturday)
    print(user.listening_streak)  # 1
    update_listening_streak(user, sunday)
    print(user.listening_streak)  # Expected 2, got 1
```

The streak reset to 1 on Sunday despite listening on Saturday (consecutive days).

**How I found the root cause**

I read `update_listening_streak()` in `services/streak_service.py`. The logic is:
- `days_since_last == 0` → no change (already listened today)
- `days_since_last == 1 and today.weekday() != 6` → increment
- else → reset to 1

The Saturday→Sunday case has `days_since_last == 1` (correct), but `today.weekday()` on Sunday returns `6` (Python's `weekday()` uses 0=Monday … 6=Sunday). So `today.weekday() != 6` is `False` on Sundays — the condition fails and execution falls to the `else` branch, resetting the streak.

**The root cause**

`today.weekday() != 6` was intended to exclude Sundays from consecutive-day increments — but the intent was backwards. The correct behavior is to increment on Sunday if the user listened on Saturday, just like any other day pair. The weekday guard was presumably added to handle some week-boundary logic but implemented with the wrong day value and wrong direction, blocking Sunday entirely.

**My fix and side-effect check**

Removed the weekday guard from the condition:
```python
# Before
elif days_since_last == 1 and today.weekday() != 6:
# After
elif days_since_last == 1:
```

I verified the four streak scenarios: new user (streak=1 ✓), same-day repeat (no change ✓), consecutive days including Sat→Sun (increments ✓), skipped day (resets ✓). The existing test `test_streak_increments_on_sunday` (previously failing) now passes. No other code references `weekday()` in this file.

---

### Issue #3 — The same song keeps showing up twice in search

**How I reproduced it**

After seeding, I called `GET /songs/search?q=Anthem`. "Crown Heights Anthem" by Borough Kings appeared 3 times in the results. "Block Party" (one tag) appeared once. "Midnight Drive" (no tags) appeared once. Songs with more tags duplicated more.

**How I found the root cause**

In `services/search_service.py`, the query is:

```python
db.session.query(Song)
    .outerjoin(song_tags, Song.id == song_tags.c.song_id)
    .filter(db.or_(Song.title.ilike(...), Song.artist.ilike(...)))
    .all()
```

The `.outerjoin(song_tags, ...)` joins the `song_tags` association table, producing one SQL row per (song, tag) pair. A song with 3 tags generates 3 rows. SQLAlchemy returns one `Song` object per row — not deduplicated — so the list comprehension `[song.to_dict() for song in results]` produces 3 identical dicts for a 3-tag song.

The join is entirely unnecessary: tags are loaded automatically via the `Song.tags` relationship (defined as `lazy="subquery"` in `models.py`) when `song.to_dict()` accesses `self.tags`. The manual outerjoin only causes duplication.

**The root cause**

The `outerjoin` on `song_tags` was added without realizing SQLAlchemy already handles tag loading through the ORM relationship. The join creates a Cartesian product with the tag rows, producing one result row per tag. Removing the join lets the ORM load tags via the subquery relationship — no duplication.

**My fix and side-effect check**

Removed the `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` line. Also removed `song_tags` from the import since it's no longer used in `search_service.py` (it's still defined in `models.py`).

I verified: "Crown Heights Anthem" (3 tags) now appears exactly once, with its full `tags` list intact. "Block Party" (1 tag) and "Midnight Drive" (0 tags) still appear once each. The existing test `test_search_no_duplicates_multi_tag_song` (previously failing) now passes.

---

### Issue #4 — No notification when a friend rates my song

**How I reproduced it**

Using the seed data, I identified a song shared by user `kenji` and had user `nova` rate it via `POST /songs/<song_id>/rate` with `{"user_id": nova_id, "score": 5}`. The rating was saved (visible on `GET /songs/<song_id>`), but `GET /users/<kenji_id>/notifications` returned only the pre-existing playlist notification — no rating notification.

**How I found the root cause**

`routes/songs.py` calls `notification_service.rate_song()` for rating requests. I read `rate_song()` in `services/notification_service.py` end-to-end. It validates the score, fetches song and rater, upserts the Rating, commits — and then returns. No `create_notification()` call anywhere. I compared this line-by-line to `add_to_playlist()` in the same file, which does call `create_notification()` after its DB write. The notification logic is simply missing from `rate_song()`.

**The root cause**

`rate_song()` was implemented to save ratings but the notification step was never added. The `create_notification()` helper already exists in the same file and is used by `add_to_playlist()` for exactly this pattern. The omission appears to be an incomplete implementation — the infrastructure is all there, the call just wasn't written.

**My fix and side-effect check**

Added the notification call after `db.session.commit()` in `rate_song()`:

```python
if song.shared_by and song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score} stars.",
    )
```

The guard `song.shared_by != user_id` prevents self-notification when a user rates their own shared song. I verified: rating a song now creates a notification for the sharer, and rating one's own song creates no notification. The `get_notifications()` function and `mark_as_read()` are unaffected.

---

### Issue #2 — Friends Listening Now shows people from yesterday

**How I reproduced it**

The seed data includes listening events at various ages. I called `GET /feed/<user_id>/listening-now` and checked whether friends with listens from 12–14 hours ago (still within 24 hours but yesterday by calendar) appeared. They did. A friend who last listened at 11pm the prior night showed up at 9am the next morning — within the 24-hour window but not "today."

**How I found the root cause**

In `services/feed_service.py`:

```python
RECENT_THRESHOLD = timedelta(hours=24)

cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```

This is a rolling 24-hour window: "listened in the last 24 hours." But the feature is named "Friends Listening Now" and the issue report says it should show friends active "today." These are different concepts. If a friend listened at 11pm Friday and you check at 9am Saturday, they're within the 24-hour window (10 hours ago) but not today by the calendar.

**The root cause**

The cutoff should be midnight of the current calendar day (UTC), not `now - 24h`. The bug is a semantic mismatch: a rolling window was used for a feature that users understand as calendar-based ("today").

**My fix and side-effect check**

Replaced the module-level constant with a dynamic midnight cutoff computed inside the function:

```python
from datetime import time as dt_time

# Inside get_friends_listening_now():
today_utc = datetime.now(timezone.utc).date()
cutoff = datetime.combine(today_utc, dt_time.min).replace(tzinfo=timezone.utc)
```

`datetime.combine(today, time.min)` gives midnight at the start of the current UTC day. I removed the now-unused `RECENT_THRESHOLD` constant and the `timedelta` import (no longer needed). I verified: listens from yesterday are excluded regardless of age (a listen at 11pm yesterday is correctly excluded at 9am today). Listens from earlier today are included. `get_activity_feed()` is not affected — it intentionally has no time filter.

---

## Screenshot

*(Include a screenshot of `git log --oneline` on the `bugfix/mixtape` branch here before submitting.)*
