# DB Sessions

Last updated: 2026-06-13 01:27 EDT

`gabbie.db` is the raw chat-record foundation.

## Sessions

| Session | Kind | Messages | First Message | Last Message | Notes |
| --- | --- | ---: | --- | --- | --- |
| 107 | group | 5 | 2026-06-13T03:52:26.960231+00:00 | 2026-06-13T03:54:45.968121+00:00 | Local group chat with Human, CC, and Gabbie. |
| 108 | private | 11 | 2026-06-13T04:55:07.575092+00:00 | 2026-06-13T05:27:28.057176+00:00 | Current local private chat with Da Xiong and Gabbie as of this summary. |
| 900001 | private | 80 | 2025-08-24T17:53:16.645132Z | 2025-08-31T23:19:59.028351Z | Imported from GCP `Chat history 1.json`. |
| 900002 | private | 1,523 | 2025-09-01T19:15:44.286104Z | 2025-11-25T19:12:24.62088Z | Imported from GCP `Chat history 2.json`. |

## Important Tables

- `archive_sessions`: session metadata.
- `messages`: canonical message table.
- `attachments`: attachment metadata.
- `gcp_thread_imports`: mapping from imported GCP thread ids to local session ids.
- `gcp_message_metadata`: original GCP UUIDs and raw JSON metadata.

## Views

- `messages_session_107`
- `messages_session_108`
- `messages_session_900001`
- `messages_session_900002`
