# ◈ passkeep

A lightweight, single-file credential manager for school projects. Store user types and test passwords locally in your browser — no server, no account, no tracking.

---

## What it does

passkeep lets you organise test credentials by project. If you're building a web app with multiple user roles (Admin, Student, Librarian, etc.), you can store all their passwords in one place and copy them instantly during testing or demos.

---

## Features

- 📁 **Projects** — group credentials by project name with a colour tag
- 👥 **User types** — store multiple user types and passwords per project
- 🔒 **Hidden passwords** — passwords are hidden by default, reveal with one click
- 📋 **One-click copy** — copy any password to clipboard instantly
- ✎ **Inline editing** — edit user types and passwords directly, no popups
- 💪 **Password strength indicator** — visual bar when adding a new password
- 🔍 **Search** — filter across all projects and user types
- ▼ **Collapsible projects** — keeps the page clean when you have many projects
- 💾 **Export / Import** — back up your data as a JSON file and restore it anytime

---

## Usage

1. Download `passwords.html`
2. Open it in any browser — no installation needed
3. Add a project, then add user types and passwords under it
4. Use the **Export** button regularly to back up your data

> ⚠️ Data is stored in your **browser's localStorage**. Clearing your browser data will delete it. Always keep an exported backup.

---

## Hosting on GitHub Pages

1. Create a new GitHub repository
2. Upload `passwords.html` and `README.md`
3. Go to **Settings → Pages**
4. Set source to your `main` branch, root folder
5. Your app will be live at:
   ```
   https://yourusername.github.io/your-repo-name/passwords.html
   ```

---

## Data & Privacy

- All data lives in `localStorage` in your own browser
- Nothing is ever sent to a server
- The app works fully offline once loaded
- To move your data to another browser or device, use **Export → Import**

---

## File Structure

```
your-repo/
├── passwords.html   ← the full app (single file)
└── README.md        ← this file
```

---

## Built with

- Vanilla HTML, CSS, JavaScript — zero dependencies, zero build steps
- [IBM Plex Mono + IBM Plex Sans](https://fonts.google.com/) via Google Fonts

---

*Made for school projects. Not intended for storing sensitive or production credentials.*