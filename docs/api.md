# Sync.Land Streamer API

Endpoints this player hits. All under `https://sync.land/wp-json/FML/v1/streamer/` and PAT-authenticated via `Authorization: Bearer <pat>`.

**Status:** v0.1 scaffold hits these against stubs in `src/api.js`. Toggle `stubMode = false` in `api.js` once these are live on production.

## GET `/streamer/me`

Sanity-check that the PAT is valid and identify the streamer.

**Response 200:**
```json
{
  "user_id": 8617,
  "display_name": "Creepzz",
  "artist_ids": [11732]
}
```

## GET `/streamer/playlists`

Return the streamer's saved playlists with their track lists.

**Response 200:**
```json
{
  "ok": true,
  "playlists": [
    { "id": 1, "name": "Chill / stream focus", "track_count": 12, "playable_count": 11, "cover_url": "" }
  ],
  "tracks": {
    "1": [
      { "song_id": 11907, "title": "Island Vibe", "artist": "Creepzz feat. Kosi Sia",
        "can_stream": true, "reason_if_blocked": null, "reason_label": "" }
    ]
  }
}
```

Each track row carries the same verdict as the clearance route (`can_stream`, `reason_if_blocked`, `reason_label`). The player skips a row marked `can_stream: false` without requesting clearance and shows the reason in the track list. The list is a snapshot: clearance is still checked before every play.

## GET `/streamer/track/{song_id}/clearance`

Per-track license check. Called before every playback to make sure the track is still cleared for live-stream use.

**Response 200:**
```json
{
  "ok": true,
  "can_stream": true,
  "tier": "SLFS-v1",
  "tier_label": "Free Sync License",
  "attribution_required": true,
  "attribution_text": "Music: Creepzz — via Sync.Land — sync.land/song/island-vibe",
  "stream_url": "https://s3.us-east-005.dream.io/fml-songs/...signed.mp3?...",
  "reason_if_blocked": null,
  "song": {
    "id": 11907,
    "title": "Island Vibe",
    "artist": "Creepzz",
    "slug": "island-vibe"
  }
}
```

**Fields:**

- `can_stream` — hard gate. If false, player skips the track and shows the reason.
- `tier` — one of `SLFS-v1`, `commercial`, `custom`, `blocked`.
- `attribution_required` — if true, player renders `attribution_text` as an overlay whenever this track plays.
- `stream_url` — short-lived signed URL (24h from issuance). Player loads and plays from it.
- `reason_if_blocked`: why `can_stream` is false. Every dock play is licensed to the streamer under the Sync.Land Free Sync License on its first play, so `can_stream` is true only when the track can be given that licence right now (`syncland_stream_song_verdict()` on the site). Codes:
  - `artist_removed`: no longer published
  - `artist_paused`: paused by the artist
  - `on_hold`: held for a disclosure review
  - `file_check`: held while its audio file is checked
  - `not_offered`: not offered for licensing (fully generated audio)
  - `unavailable`: licensing is switched off for another reason
  - `free_tier_off`: the album does not offer the free licence
  - `no_audio`: no audio file
  - `no_license`: not a song on Sync.Land
- `reason_label`: the site's plain-language line for the reason; the player shows it as is.

## POST `/streamer/track/{song_id}/played`

Log a playback event for the license audit trail.

**Request:**
```json
{ "seconds": 0 }
```

Sent at play-start (seconds=0) and optionally at fixed intervals for long tracks. Server records `stream_play` in the analytics table + optionally issues an `fml_license` CPT row tagged `use_context=live_stream`.

**Response 200:**
```json
{ "ok": true, "usage_id": 123, "can_stream": true, "licence_id": 456 }
```

`can_stream` is the verdict at the moment of the report. If it is false (the track stopped being licensable after the player's clearance check), the player stops the track, re-checks, and moves on. `licence_id` is the Free Sync License the play was recorded under (0 if none).

## Auth

All endpoints require `Authorization: Bearer <pat>`.

PATs are generated at `sync.land/account/tokens/`. Format: `sk_syncland_` followed by 40 URL-safe base64 chars. Read-only — the token can list playlists and check clearance, but cannot modify playlists, upload songs, or take any action that changes account state.

Revoke on the same page. Revoked tokens return `401 Unauthorized`.

## Errors

Standard REST semantics:

- `401` — no token / invalid token / revoked token
- `403` — token exists but doesn't have scope for that resource
- `404` — song / playlist not found
- `429` — rate-limited (default 100 req/min; configurable server-side)
- `5xx` — Sync.Land side; player shows a friendly error and retries with backoff
