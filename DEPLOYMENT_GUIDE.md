# Python Exam Prep — Deployment Guide

A simple guide to open and share your Hinglish study site. No coding needed for the basic options.

---

## 📦 What's inside the zip

```
python-exam-prep/
├── index.html        ← START HERE (the hub that links all chapters)
├── chapter1.html     ← Working with Files (11 Qs)
├── chapter2.html     ← Regular Expressions & Threads (10 Qs)
├── chapter3.html     ← Classes & Objects / OOP (10 Qs)
├── chapter4.html     ← Inheritance & Polymorphism (10 Qs)
├── chapter5.html     ← GUI Programming / Tkinter (10 Qs)
└── DEPLOYMENT_GUIDE.md  ← this file
```

**Important:** Keep all the `.html` files in the **same folder**. The links between pages are relative, so they only work when the files sit together.

**Entry point:** Always open `index.html` first.

---

## ✅ Option 1 — Just use it on your computer (easiest)

1. Unzip the file.
2. Double-click **`index.html`** — it opens in your browser.
3. Tap any chapter card to start studying.

That's it. No internet needed. Works on Windows, Mac, and Linux.

---

## 📱 Option 2 — Use it on your phone

1. Unzip on your computer.
2. Copy the **whole folder** to your phone (via USB cable, Google Drive, or share apps).
3. Open `index.html` with your phone's browser (Chrome works best).

The pages are already mobile-friendly, so they fit phone screens nicely.

> Tip: If you put the folder in **Google Drive**, you can open `index.html` from the Drive app on any device.

---

## 🌐 Option 3 — Put it online for free (so you can open it from any device by a link)

Pick **one** of these. All are free and don't need a credit card.

### A) Netlify Drop (no account needed, ~1 minute) — recommended

1. Go to **https://app.netlify.com/drop**
2. **Drag your whole folder** onto the page.
3. You instantly get a public link like `https://your-site.netlify.app`. Share it / bookmark it.

### B) GitHub Pages (best if you want a permanent home)

1. Make a free account at **https://github.com**
2. Create a new repository (e.g. `python-exam-prep`).
3. Upload all the `.html` files (Add file → Upload files).
4. Go to **Settings → Pages**, set Source to `main` branch, `/root`, Save.
5. After a minute your site is live at `https://<username>.github.io/python-exam-prep/`

### C) Vercel or Cloudflare Pages

1. Sign up at **https://vercel.com** (or **https://pages.cloudflare.com**).
2. Either drag-and-drop the folder, or connect a GitHub repo.
3. Deploy — you get a free link.

For all of these, the site's home page is `index.html` automatically.

---

## 🔧 How the site works (good to know)

- **Self-contained:** every page is one HTML file with its CSS and JavaScript built in. No installs, no internet required, no database.
- **Progress saving:** when you tap "Mark as revised" or change the theme, it saves in your browser's local storage. So your progress stays **per-device, per-browser**. (Clearing browser data resets it. It does not sync across devices.)
- **Theme:** the dark/light toggle is shared across all chapters.
- **Search:** press `/` on a chapter page to jump to the search box.

---

## ➕ Adding more chapters later

The hub (`index.html`) is built from a small list near the bottom of the file. To add a Chapter 6:

1. Create `chapter6.html` (same style as the others).
2. In `index.html`, find the `chapters = [ ... ]` list in the `<script>` section.
3. Add a line like:

```js
{n:6, file:"chapter6.html", title:"Your Title", sub:"short description",
 icon:"📒", tags:["10 questions","Topic"], ready:true, total:10, key:"ch6_done"}
```

Save, and the new card appears on the hub automatically.

> Or just send me the new chapter's notes/PDF and I'll build it in the same format.

---

## ❓ Troubleshooting

| Problem | Fix |
|---|---|
| Chapter links don't open | Make sure all `.html` files are in the **same folder**. |
| Page looks broken | Open with a modern browser (Chrome, Edge, Firefox, Safari). |
| Progress disappeared | Browser data was cleared, or you opened it in a different browser/device. |
| Copy button didn't copy | Some browsers block clipboard on `file://`; hosting it online (Option 3) fixes this. |

---

Made for exam prep. Padhte raho — all the best! ✓
