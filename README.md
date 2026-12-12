# YES 2026 Planning

Public pages for the District Year-End Socializing (Sun Dec 27, 2026, 4–8 PM, San Jose Chapel Compound).

- `index.html`: registration, announcements, site map, karaoke and games sign-ups (for attendees)
- `planning.html`: planning board with kanban tasks, timeline, and editable site map (for the planning team)

## Setup (one time)

1. Create the repo `yes-2026-planning` on GitHub (public) and push these files.
2. In the repo, go to Settings > Pages, pick branch `main`, folder `/ (root)`, and save.
3. Create a Firebase project at https://console.firebase.google.com, then:
   - Add a web app and copy its config into `firebase-config.js`.
   - Build > Firestore Database > Create database.
   - Under Rules, allow read and write (see below), then Publish.
4. Paste the Google survey link into `SURVEY_URL` in `index.html`.

## Firestore rules (starter)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

Anyone with the link can edit. Fine for a planning board; check the data after the event.

## Collections

- `orgs`, `tasks`, `milestones`, `comments`, `events`, `mapItems` (planning board)
- `announcements`, `signups`, `mapItems` (public page)
