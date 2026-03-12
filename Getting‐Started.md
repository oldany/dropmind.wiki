# Getting Started

This guide helps you start using DropMind in just a few minutes.

---

## Install with Docker

Clone the repository:

``` bash
git clone https://github.com/oldany/dropmind
cd dropmind
```

Start the stack:

``` bash
docker compose up -d
```

Create a `config.js` file inside the `frontend` folder:

``` js
window.DM_CONFIG = {
  API_BASE_URL: "http://localhost:8000",
  API_TOKEN: "your-secure-token"
};
```

If running behind HTTPS (reverse proxy), use `https://` for the API URL.

Open your browser:

    http://localhost:8080

That's it.

---

## Create your first card

You can add content by:

- pasting text or a link
- uploading a file or image
- sharing content from your phone

Press **Ctrl + Enter** (or **Cmd + Enter**) to send.

---

## Basic workflow

DropMind is designed for quick capture:

capture → store → review → move or delete

Use it as a temporary inbox before organizing content elsewhere.
