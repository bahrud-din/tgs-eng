# The Grammar Surgery (English Edition) — Reading Site (GitHub Pages Frontend)

Online reading site for **The Grammar Surgery: Dissecting the Logic Behind 360 Common Errors in Learner English** by Bahruddin.

> **Important — this repository does NOT contain the book manuscript.**
> This folder contains only the *interface* (HTML, CSS, JavaScript, images). All chapter content is stored in the author's **Google Apps Script** project and is sent to readers only after the server has checked their access code. The repository is therefore safe to make **public**.
> Never upload `Data_*.html` files to this repository.

## Architecture

```
Reader ──► GitHub Pages (this repository: interface only)
               │  fetch POST (JSON)
               ▼
         Google Apps Script Web App  ──► Google Sheet "Reader Data"
         (chapter content, access codes,   (Access & Comments tabs)
          comments, settings)
```

## Deployment steps

### 1. Set up the Apps Script backend (once)
Follow `DEPLOY_GUIDE.md` in the **apps-script** package. At the end of that guide you will have a Web App URL of the form:
```
https://script.google.com/macros/s/AKfycb…/exec
```

### 2. Set the API address
Open `assets/js/config.js` and replace `PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE` with the URL above:
```js
window.TGS_CONFIG = {
  API_URL: "https://script.google.com/macros/s/AKfycb…/exec"
};
```

### 3. Upload to GitHub
1. Create a new GitHub repository, for example `tgs-en` (it can be public).
2. Upload **the entire contents of this folder** (including the hidden `.nojekyll` file) to the `main` branch:
   - on the web: **Add file → Upload files**, then drag in all files and folders; or
   - from a terminal:
     ```bash
     git init && git add . && git commit -m "The Grammar Surgery (English edition) site"
     git branch -M main
     git remote add origin https://github.com/USERNAME/tgs-en.git
     git push -u origin main
     ```
3. Open **Settings → Pages**. Under *Build and deployment*, choose **Source: Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes. The site will appear at `https://USERNAME.github.io/tgs-en/`.

### 4. (Optional) Custom domain
In **Settings → Pages → Custom domain**, enter your domain, then create a DNS `CNAME` record pointing to `USERNAME.github.io`. Tick **Enforce HTTPS**.

## Updating the site
- **Book info, prices, WhatsApp number, announcements, protection**: change them in the admin panel (tap the logo 5 times). No repository changes needed.
- **Interface/code**: edit the files in the repository and commit; GitHub Pages updates automatically.
- **New QRIS image**: replace `assets/img/qris.png` (same file name), or fill in *Alternative QRIS image URL* in the admin panel.

## Folder structure
```
index.html              main page
404.html                redirect to the home page
site.webmanifest        icon & name when installed on a phone's home screen
assets/css/style.css    styles
assets/js/config.js     ← API ADDRESS (required)
assets/js/manifest.js   book outline (chapter & section titles, no content)
assets/js/app.js        site logic
assets/img/             logo, icons, QRIS
```

## Troubleshooting
| Symptom | Cause & fix |
|---|---|
| “The API address is not set” | `config.js` does not yet contain the `/exec` URL. |
| “Could not connect to the server” | The Web App has not been deployed with access set to **Anyone**, or the URL is wrong. Open `URL?action=ping` in a browser; you should see `{"ok":true,…}`. |
| Apps Script changes are not visible | After editing `Code.gs`, create a **New version** under *Manage deployments* (the URL stays the same). |
| A reader loses access after changing phones | Admin panel → Access Codes → **Reset devices**, then the reader enters the code again. |

© 2027 Bahruddin. All book content is protected by copyright. See `LICENSE.txt`.
