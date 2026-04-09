# Sharing to DropMind

DropMind supports multiple ways to capture content from your devices.

---

Before using Apple Shortcuts or the bookmarklet, you need your Clipboard ID.

### How to find it

1. Open DropMind
2. Click on the "DropMind" title at the top
3. A popup will appear showing:
   - Clipboard name
   - Clipboard ID
   - App version

Use this ID in your integrations.

### Example

Clipboard: Ideas  
ID: 3

➡️ Use `3` as your target clipboard

> 💡 Tip  
> The default clipboard has ID `1` and is always available.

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

from anywhere on your device (see "Find your Clipboard ID" above to change the clipboard during setup).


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
javascript:(function(){var API="https://YOUR_SERVER_URL/api/messages";var TOKEN="YOUR_PERSONAL_TOKEN";var CLIPBOARD=1;var selection="";try{selection=window.getSelection().toString().trim();}catch(e){}var title=document.title;var url=location.href;var text="";if(selection){text=selection;}else{text="🔗 "+title+"\n"+url;var note=prompt("Add a note (optional):");if(note&&note.trim()!==""){text=text+"\n---\n"+note.trim();}}fetch(API,{method:"POST",headers:{"Content-Type":"application/json","Authorization":"Bearer "+TOKEN},body:JSON.stringify({text:text,clipboard_id:CLIPBOARD})}).then(function(){var box=document.createElement("div");box.innerText="Saved to DropMind ✓";box.style.position="fixed";box.style.top="20px";box.style.right="20px";box.style.padding="10px 16px";box.style.background="#111";box.style.color="#fff";box.style.fontSize="14px";box.style.borderRadius="6px";box.style.zIndex="999999";box.style.boxShadow="0 4px 10px rgba(0,0,0,0.3)";document.body.appendChild(box);setTimeout(function(){box.remove();},2000);}).catch(function(e){var msg=(e&&e.message)?e.message.toLowerCase():"";if(msg.includes("failed")||msg.includes("network")){alert("DropMind error.\n\nCheck API URL or token.");}else{alert("Direct capture is blocked by this website.\n\nOpen DropMind and paste manually.");}});})();
```

---

### 3. Customize it

Replace:

- `YOUR-DROPMIND-URL` → your instance URL  
- `YOUR_API_TOKEN` → your personal token  
- `clipboard=1` → optional, change default clipboard  (see "Find your Clipboard ID" above)

---

### ⚠️ Important: Copy & Paste issues

Some text editors (especially on macOS, like TextEdit) may automatically modify characters such as quotes.

This can silently break the bookmarklet.

### Common problem

Editors may convert:

- `"` → `“ ”` (smart quotes)

This will make the bookmarklet **stop working completely**.

---

### Recommended method

To avoid issues:

1. Create a new bookmark in your browser  
2. Paste the bookmarklet **directly into the bookmark URL field**  
3. Edit the required values (URL, token, clipboard) **inside the bookmark editor**

👉 Do **not** copy the code into external editors before pasting it.

---

### If it doesn't work

Check that:

- The code starts with `javascript:`  
- Quotes are standard quotes (`"` or `'`)  
- The entire code is on a **single line**  

---

### Tip

If you're on macOS:

- Disable “smart quotes” in system settings  
- Or avoid using TextEdit for editing the bookmarklet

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

## ⚠️ Some websites may block the bookmarklet

Some websites (like Wikipedia) enforce strict Content Security Policies (CSP).

This means they block external network requests from the browser, including the request used by the DropMind bookmarklet.

As a result, the bookmarklet may not work on those pages.

---

### Why this happens

The browser prevents the page from sending data to external servers that are not explicitly allowed.

This is a security feature of the website, not a limitation of DropMind.

---

### What you can do

If the bookmarklet doesn't work on a specific site:

- try it on another page (most blogs and articles work normally)
- copy & paste the content manually
- use DropMind from another entry point (mobile share, shortcuts, etc.)

---

### Good to know

Most websites work without any issue.  
This only affects a small number of highly restricted platforms.

---

## Troubleshooting

### Nothing happens

- Ensure the bookmark starts with `javascript:`  
- Some pages may block bookmarklets  

### Request blocked / errors

- Check HTTPS (see above)  
- Check browser console for errors  
