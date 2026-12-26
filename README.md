# EduShelf — static library prototype

EduShelf is an early, browser-only concept for presenting digital textbook and course listings. The repository currently contains:

- `code.html` — catalogue/landing-page prototype.
- `library.html` — a separate login-screen prototype.
- `logo.png` — the prototype logo.

## Run locally

No package installation or build step is required.

From the repository root, start a local static server:

```bash
python -m http.server 8000
```

Open the pages directly:

- Catalogue: http://localhost:8000/code.html
- Login mock-up: http://localhost:8000/library.html

The pages load Bootstrap and fonts from public CDNs, so those external assets require an internet connection.

## Important security and product limitations

This repository is a UI prototype, **not a production library, authentication system, or payment service**.

- The password check in `library.html` runs entirely in browser JavaScript. Anyone can inspect the page source and bypass the check; it does not protect textbook files.
- The login page stores the entered email address in browser `localStorage`. Do not enter real account credentials or sensitive personal information.
- There is no backend, server-side authentication, role authorization, payment processor, order handling, or protected file delivery.
- Catalogue prices are display text only. They do not represent a working checkout or completed purchase.
- The catalogue links to course pages such as `bsc-cs-1.html` and `data-science-1.html`; those pages are not present in the repository root at the time of this review and may not open.
- Only publish textbook files or other learning material that you own or have permission to distribute.

Before using this for real customers, replace the browser-only login with server-side authentication and authorization, implement a trusted payment and order flow, and serve purchased files through an access-controlled backend.

## Validation

There is no automated test suite or dependency manifest in this repository. A basic manual check is to open both pages using the local server and verify that their layout and navigation render. This does not validate authentication, payment, or protected content delivery.
