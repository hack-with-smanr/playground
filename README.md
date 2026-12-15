# hack-with-smanr · Hacking Playgrounds

**Understand hacking by breaking things.** Free, interactive hacking playgrounds for complete beginners — each one shows an attack happen live in your browser, then shows how developers stop it.

### 👉 [Open the labs](https://hack-with-smanr.github.io/playground/)

No signup, no setup, nothing to install. Every lab runs safely inside your own browser — nothing you type is sent anywhere.

## The playgrounds

| Lab | Attacks | Status |
|---|---|---|
| [SQL Injection](https://hack-with-smanr.github.io/playground/sql/) | the database | ✅ Live |
| [Cross-Site Scripting (XSS)](https://hack-with-smanr.github.io/playground/xss/) | the victim's browser | ✅ Live |
| Broken Access Control (IDOR) | object references | 🔜 Soon |
| Authentication Flaws | sessions & tokens | 🔜 Soon |

## What makes these different

- **See the invisible.** Other labs show you the result. These show you the mechanism — the query being built, the request travelling, your input turning from **data into code**.
- **Why before how.** Every attack starts with a plain-language reason it exists, with real analogies, before any payload.
- **Step 0, not step 10.** Understand it here, then go practise on PortSwigger, TryHackMe and Hack The Box with real confidence.

## Who it's for

Students, developers, and anyone starting out in cybersecurity. If you've memorised `' OR 1=1 --` without knowing *why* it works, these are for you.

## Run offline

Each lab is a single `index.html` file. Download it and open it in any browser.

## Repo layout

```
playground/
├── index.html    # this landing page
├── sql/          # SQL Injection playground
└── xss/          # Cross-Site Scripting playground
```

## Author

**S M Ali Naqi Rizvi** (`hack-with-smanr`) — penetration tester and ethical hacking instructor.

Found these useful? Give the repo a ⭐ so more beginners can find them.

> ⚠️ For learning only. Practise only on systems you own or are explicitly authorised to test.

## License

MIT
