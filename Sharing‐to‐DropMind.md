# Sharing to DropMind

DropMind supports multiple ways to capture content from your devices.

---

## Android Share

On Android you can send content directly to DropMind using the system share menu.

Examples:

- links from a browser
- images
- selected text

Select:

Share → DropMind

---

## Apple Shortcuts

On iOS and iPadOS you can use the DropMind Shortcut to send content directly to your server.

This allows capturing:

- links
- notes
- clipboard text

from anywhere on your device.

---

## Clipboard Capture

The fastest method:

Copy → Ctrl + V → Done

When the input field is not active, DropMind automatically creates a new card.

---

# 🌐 Bookmarklet (Universal Capture)

The DropMind bookmarklet allows you to quickly send content from any webpage directly to your DropMind instance.

No extensions. No setup complexity. Just one click.

---

## What it does

The bookmarklet adapts to your context:

- If you **select text** → only the selected text is sent  
- If nothing is selected → the **page title + URL** are sent  
- Optionally → you can add a quick note before sending  

---

## Requirements

- A running DropMind instance  
- Your **API token**  
- A modern browser with bookmark support  

---

## HTTPS requirement (important)

For the bookmarklet to work correctly, your DropMind instance **must be accessible via HTTPS**.

Modern browsers block requests from HTTPS pages to non-secure (HTTP) endpoints due to security policies.

This is a browser security restriction, not a DropMind limitation.

### What this means

- If your DropMind instance uses `http://` → the bookmarklet may fail  
- If your DropMind instance uses `https://` → everything works correctly  

### Recommended setup

- Use a reverse proxy (e.g. Nginx, Traefik, Caddy)  
- Enable HTTPS with a valid certificate (Let's Encrypt is fine)  

### Common errors

If you see errors like:

- Blocked by CORS policy  
- Mixed Content / request blocked  

It is very likely due to using HTTP instead of HTTPS.

---

## Installation

### 1. Create a new bookmark

- Add a new bookmark in your browser  
- Name it e.g. `DropMind`  

---

### 2. Paste the bookmarklet code

Paste this into the bookmark URL field:

```javascript
javascript:(async()=>{const api="https://YOUR-DROPMIND-URL/api/messages";const token="YOUR_API_TOKEN";const clipboard=1;let text=window.getSelection().toString().trim();if(!text){text=document.title+"\n"+window.location.href;}let note="";if(window.getSelection().toString().trim()===""){note=prompt("Add a note (optional):")||"";}const payload={text:note?text+"\n\n"+note:text,clipboard_id:clipboard};try{await fetch(api,{method:"POST",headers:{"Content-Type":"application/json","Authorization":"Bearer "+token},body:JSON.stringify(payload)});alert("Saved to DropMind");}catch(e){alert("Error sending to DropMind");console.error(e);}})();
```

---

### 3. Customize it

Replace:

- `YOUR-DROPMIND-URL` → your instance URL  
- `YOUR_API_TOKEN` → your personal token  
- `clipboard=1` → optional, change default clipboard  

---

## Usage

### Save selected text

1. Select text on a webpage  
2. Click the bookmarklet  
3. Done  

👉 Only the selected text is sent  

---

### Save a page

1. Open a webpage  
2. Click the bookmarklet  
3. (Optional) add a note  
4. Done  

👉 The page title + URL are sent  

---

## Notes

- The API token is stored inside the bookmarklet  
- Keep it private  
- Do not share your bookmarklet  

---

## Troubleshooting

### Nothing happens

- Ensure the bookmark starts with `javascript:`  
- Some pages may block bookmarklets  

### Request blocked / errors

- Check HTTPS (see above)  
- Check browser console for errors  
