LOVE CARDS — MULTIPLAYER WEBSITE

1. Unzip this folder.
2. Open index.html only after uploading the folder to a static host (Netlify Drop is an easy option).
3. Supabase project URL and publishable key are already configured in index.html.
4. The app uses the love_rooms table created in Supabase and Supabase Realtime.

IMPORTANT:
- The publishable key is intended for public browser use. Never put a service_role/secret key in this file.
- The SQL policies created for this prototype allow anyone with the project URL to read and update room rows. Use this only as a private, low-stakes prototype. Do not store sensitive information.
- Invite links contain a six-character room code. Anyone with that code can attempt to join.
