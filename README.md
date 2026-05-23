# جنتي ودنيتي ❤️ — Romantic Love Page

A beautiful, password-protected romantic web page with photo album, love timer, and music.

## 📁 Project Structure

```
jannati-project/
├── index.html              ← Main page (open this in browser)
├── config.js               ← ✏️ EDIT THIS: PIN, name, dates, messages
├── css/
│   └── style.css           ← All styles & animations
├── js/
│   ├── lockscreen.js       ← PIN lock logic
│   ├── timer.js            ← Love countdown timer
│   ├── gallery.js          ← Photo album (upload & persist)
│   ├── music.js            ← Music player logic
│   └── particles.js        ← Floating heart particles
└── assets/
    ├── music/
    │   └── README.md       ← Drop your .mp3 here
    └── photos/
        └── README.md       ← Drop default photos here (optional)
```

## 🚀 Deploy to GitHub Pages

1. Push this folder to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your page will be live at `https://yourusername.github.io/repo-name`

## ✏️ How to Customize

### Change PIN
Open `config.js` and change:
```js
SECRET_PIN: "2651"
```

### Change Names / Messages
Edit the `loveMessages` array and the `heroTitle` in `config.js`

### Add Your Music
Drop an `.mp3` file into `assets/music/` and update `config.js`:
```js
musicSrc: "assets/music/your-song.mp3"
```

### Change Love Start Date
Edit `config.js`:
```js
loveStartDate: "2024-06-25"
```

## 📸 Adding Photos
Photos are uploaded by the user directly in the browser and saved to `localStorage`.
They persist between visits on the same device/browser.

---
Made with love ❤️
