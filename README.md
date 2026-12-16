# My Friend’s Closet

A private, invite-only web app where friends share what’s in their closets, lend items for special events, give away things they no longer want, and ask each other for help finding an outfit.

Built as a single mobile-first HTML file with no build step and no dependencies.

## Features

- **Private groups** joined with a six-character invite code. One person can belong to several groups.
- **Closet:** post items you’re willing to lend, filter by category, and search.
- **Borrow requests:** pick dates and an occasion, the owner approves or declines, and double-bookings are blocked.
- **Giveaways:** post things you’re passing on, and friends can claim them.
- **Feed:** “I’m wearing…” photos and “I’m looking for…” requests, with likes and comments.
- **Activity:** incoming and outgoing requests in one place.
- Soft, feminine design with large readable text, line icons, illustrated placeholders for items without photos, and automatic light and dark mode.

## What’s in this repo

```
index.html              the whole app
manifest.webmanifest    lets it install to a phone home screen
icons/                  app icon (SVG and PNG sizes) and favicon
LICENSE                 MIT
```

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. On a phone, use “Add to Home Screen” and the app icon will appear.

## Deploy with GitHub Pages

1. Push these files to the **root** of a GitHub repository (not inside a subfolder).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

## Important: where data is stored

This version saves everything in the browser’s `localStorage`, so data stays on one device. Friends will **not** see each other’s closets yet.

To make groups truly shared and private, the next step is a backend. Good options:

- [Supabase](https://supabase.com): Postgres, auth, photo storage and row-level security for per-group privacy.
- [Firebase](https://firebase.google.com): Firestore, auth and storage.

All reads and writes go through the small `Store` object near the top of the script in `index.html` (`put`, `del`, `get`, `sub`), so swapping in a backend means replacing that one object.

## Roadmap

- Shared backend with real sign-in and per-group security rules
- Photo storage outside the database
- Push notifications for requests and return reminders
- Offline support (service worker)
- Admin tools: remove members, regenerate invite code

## License

Released under the [MIT License](LICENSE).
