# Capability map — connected services (names and capabilities only, no credentials)

Purpose: Muse checks this first and reaches for the right tool, instead of discovering limits mid-task.
Maintained by the twice-daily repo scan (source E). Connection status must be re-verified live before relying on it.

| Service | Muse can |
|---|---|
| GitHub | Read/write repositories the user has selected for the Muse GitHub App |
| Gmail | Search/read mail; draft, send, reply with approval; label/archive/trash |
| Google Calendar | Read calendars and free/busy; create/change/cancel events |
| Google Drive | Find, upload, download, organise, share files |
| Google Docs | Read, create, edit documents |
| Facebook | Read friends/timeline/groups/events/saved; post/comment as the user; Marketplace buy/sell |
| Messenger | Read, search, send messages, incl. Marketplace threads |
| Instagram | Read profiles/posts/stories; publish/schedule; reply to comments |
| Walmart | Search catalogue, build cart, place approved orders |
| Expedia / Duffel | Search/book lodging and flights (per connector rules) |
| Spotify | Search/play, manage library and playlists |
| Places Search | Find places, addresses, hours, ratings, reviews, photos |
| Plaid (Finances) | Read linked accounts, balances, transactions (read-only) |
| Muse Mail | Muse's own mailbox: receive forwarded mail, send from Muse's address |

Rule: before promising work that depends on a service, verify the connection live. A service missing here may still exist — search connectors before concluding anything is unavailable.
