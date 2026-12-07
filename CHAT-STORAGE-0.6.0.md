# AETHER 0.6.0 — Chat storage

- Cloud AI chats are stored in the AETHER backend database and are scoped to the signed-in user.
- Local AI chats are stored in browser/WebView local storage under a key scoped to the AETHER user ID.
- Local AI chat transcripts stay on the device and are not sent to the backend by the Local AI send path.
- Each Local AI conversation receives its own native LiteRT-LM conversation session.
- When a session is recreated after an app restart or cache eviction, the latest eight transcript messages are supplied as context.
- Up to three native Local AI sessions are cached at once to keep memory usage bounded.
- Local chat history is included in the explicit JSON backup export. Clearing local app/site data removes the device-only copy.
- Cloud chats can be renamed and deleted through authenticated, owner-scoped API routes.
