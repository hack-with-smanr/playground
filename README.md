<div align="center">

# hack-with-smanr · Hacking Playgrounds

**Understand hacking by breaking things.**
Free, interactive security playgrounds for complete beginners — watch each attack happen live in your browser, then see exactly how developers stop it.

### [▶ Open the playground](https://hack-with-smanr.github.io/playground/)

![SQL Injection](https://img.shields.io/badge/lab-SQL_Injection-2dd4bf) ![XSS](https://img.shields.io/badge/lab-Cross--Site_Scripting-2dd4bf) ![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![No install](https://img.shields.io/badge/setup-none-brightgreen)

![hack-with-smanr playground home](screenshot-home.png)

</div>

---

No signup, no setup, nothing to install. Every playground runs **safely inside your own browser** — nothing you type is ever sent anywhere.

## Why these are different

- **See the invisible.** Other labs show you the result. These show you the *mechanism* — the query being built, the request travelling, your input turning from **data into code**.
- **Why before how.** Every attack opens with a plain-language reason it exists, using real analogies, before any payload.
- **Step 0, not step 10.** Understand it here, then go practise on PortSwigger, TryHackMe and Hack The Box with real confidence.

---

## 🧪 The playgrounds

### 1. SQL Injection &nbsp;·&nbsp; [▶ Try it live](https://hack-with-smanr.github.io/playground/sql/)
*Attacks the **database**.*

![SQL Injection playground](screenshot-sql.png)

- Type into a login form and watch the **SQL query build live**, colour-coded: grey = the app's code, teal = your input as data, red = your input that became code.
- Log in as **admin with no password** using `admin' --`.
- **Follow the request** animation: browser → backend → database → back.
- An interactive **"how a website works"** architecture diagram.
- **4 challenges** with hints, plus a **Secure mode** that shows the parameterized-query fix.

---

### 2. Cross-Site Scripting (XSS) &nbsp;·&nbsp; [▶ Try it live](https://hack-with-smanr.github.io/playground/xss/)
*Attacks the **victim's browser**.*

![XSS playground](screenshot-xss.png)

- **Find the bug first:** probe a search box and watch your input get interpreted as HTML instead of text.
- **Craft a malicious link**, watch a simulated victim click it, and see the injected script run in their session.
- The stolen **session cookie and live keystrokes arrive on the attacker's server**, in real time.
- **4 challenges** with hints, plus a **Secure mode** showing the output-encoding fix.

---

## 🗺️ Roadmap

- [x] SQL Injection
- [x] Cross-Site Scripting (XSS)
- [ ] Broken Access Control (IDOR)
- [ ] Authentication flaws (sessions, tokens, brute force)
- [ ] Urdu / Roman Urdu explanations

## 🏃 Run offline

Each playground is a single `index.html` file. Download it and open it in any browser — no server needed.

## 📁 Repo layout

```
playground/
├── index.html    # landing page
├── sql/          # SQL Injection playground
└── xss/          # Cross-Site Scripting playground
```

## 🙌 Contributing

Found a bug or have an idea for a new playground? Open an issue. If these helped you, a ⭐ helps other beginners find them.

## 👤 Author

**S M Ali Naqi Rizvi** (`hack-with-smanr`) — penetration tester & ethical hacking instructor.
[LinkedIn](https://linkedin.com/in/smanr) · [GitHub](https://github.com/hack-with-smanr)

> ⚠️ **For learning only.** Practise only on systems you own or are explicitly authorised to test. Testing systems without permission is illegal in most countries.

## 📄 License

[MIT](LICENSE)
