# YAP 0.0.1

**Nothing stays unsaid.**

Yap is an anonymous confessions app with a dark violet look. Say what you can't say anywhere else, with no email, no password and no real name. Think Reddit's community feel mixed with Telegram's stranger chat.

> **Version 0.0.1: first prototype.** It is a front-end only demo. Posts, votes and chats use mock data or stay on your device. Nothing is sent to a server.

## Introduction

Most social apps ask who you are before they let you speak. Yap does the opposite. When you want to post, your browser generates a cryptographic key pair and that key becomes your pseudonymous identity. There is no account to create and no personal data to hand over. You can export the key as a backup to keep the same identity later, or just browse without one.

## Features

- **Confession feed** with categories, sorting (For You, Latest, Trending, Most Discussed), search (`Ctrl/⌘ + K`) and post pages with replies
- **Anonymous identity** via an ECDSA P-256 key generated locally, with export and import
- **Battles** where you vote on a debate, and **Judge Me** situations where you give a verdict
- **Communities** you can join around shared topics
- **Stranger chat** with simulated replies (live matching needs a backend)
- **Profile** with on-device resized photo, bio and saved posts
- **Safety basics:** links, emails and phone numbers are blocked, and posts and chats can be reported
- **Settings:** hide like counts, reduce motion, erase local data
- **Mobile-first** layout with bottom navigation and pull-to-refresh

## Run locally

A single static file, no build step.

```bash
git clone https://github.com/<your-username>/yap.git
cd yap
python3 -m http.server 8000   # then visit http://localhost:8000
```

You can also just open `index.html` in a browser.

## Deploy to GitHub Pages

A workflow is included at `.github/workflows/pages.yml`.

1. Push to the `main` branch.
2. In the repo go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The site goes live at `https://<your-username>.github.io/yap/`.

## Other hosts

No build step. Use HTTPS, which keys require.

- **Netlify:** drag the folder onto app.netlify.com/drop
- **Cloudflare Pages:** upload the folder, leave the build command empty
- **Vercel:** import the repo with framework "Other"
- **cPanel or any web server:** upload `index.html` to the web root

## Privacy notes

- The private key lives only in the browser tab's memory and is never stored. Export a backup to reuse it.
- Profile, saves, votes and your own posts are stored in `localStorage` under `yapspace.v1`.
- Pseudonymity is not absolute anonymity. Your network, device and writing style can still reveal you.
- Fonts (Inter, Orbitron) load from Google Fonts. Self-host them for zero third-party requests.

## Roadmap

- Backend for real posts, replies and votes
- Live stranger matching
- Moderation tools
- Signed posts using the local key

## Tech

Vanilla HTML, CSS and JavaScript in one file, using the Web Crypto API.

## License

[MIT](LICENSE). See [CHANGELOG](CHANGELOG.md) for release notes.
