# Cause We Are Special

A static GitHub Pages package for the vintage memory book.

## Publish on GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` and `cover.jpg` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish and open the URL it provides.

## Important: storage and sharing
The site currently has a local-storage fallback so you can preview it, but local mode stores memories and uploaded media only in that browser/device. It does **not** synchronize between two devices. To enable shared online storage, configure a Supabase project and update `SUPABASE_URL` and `SUPABASE_KEY` near the top of `index.html`. Use the Supabase **anon/publishable key only**; never put a `service_role` key in a public website.

Do not use the previously supplied permissive SQL policies (`using (true)` / `with check (true)`) for a private photo book. They allow broad access. A secure shared setup needs authenticated access and matching Row Level Security and Storage policies before uploading private photos or audio. The SQL file was not included with the uploaded attachments, so this package intentionally does not invent or apply database policies.

## Cover and playlist
`cover.jpg` is the supplied cover image. The playlist button opens **Our Playlist**, where you can upload audio files, add titles and artist names, optionally add cover art, play tracks, and remove tracks.

## Current limitations
- The playlist and memory uploads work locally in preview mode, but local browser storage is not a reliable shared cloud backup.
- For two-person synchronization and secure private storage, finish the Supabase authentication/policies setup before sharing the site or uploading personal media.
