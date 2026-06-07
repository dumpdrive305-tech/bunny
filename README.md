# MyReels

TikTok-style Telegram video reel player. Runs in browser, no app install needed.

---

## How to run locally (EliteBook / Ubuntu)

```bash
cd /path/to/myreels
python3 -m http.server 8080
```

Then open: **http://localhost:8080**

That's it. Telegram API works fine from localhost.

---

## How to use

1. Open the app
2. First time → it asks for Bot Token + Chat ID automatically
3. After setup → tap **Telegram** to load instantly
4. To change credentials → tap the **⚙ gear** icon next to the Telegram button

### Controls
- **Swipe up** → next video
- **Swipe down** → previous video
- **Tap** → pause / play
- **🔇** → mute / unmute
- **⇄** → shuffle playlist
- **Load More** → fetch next batch of 50 videos

---

## How to get Bot Token + Chat ID

1. Message [@BotFather](https://t.me/botfather) on Telegram
2. `/newbot` → follow steps → copy the token
3. Add your bot to the group/channel as **Admin**
4. Send a video to the group
5. For Chat ID: message [@userinfobot](https://t.me/userinfobot) in the group
   - Or forward a message from the group to @userinfobot
   - ID starts with `-100...`

---

## How it loads videos

- Fetches up to **100 updates** per batch from Telegram
- Skips updates already seen (tracks offset) so no repeats between sessions
- Videos are **shuffled** within each batch
- At the end of a batch → **Load More** button appears to fetch next 50–100

### Why only 100 per batch?
Telegram Bot API `getUpdates` returns max 100 at a time. Each load-more call fetches the next window. Over multiple sessions you'll eventually cover all videos in the group.

---

## GitHub Pages (optional)

If you want it hosted online, push to GitHub and enable Pages.
**Note:** Telegram API blocks browser requests from most domains due to CORS.
It works from **localhost** but NOT from GitHub Pages directly.
For GitHub Pages hosting you'd need a proxy (Google Apps Script etc.).

---

## Files

```
myreels/
├── index.html      ← entire app (one file)
├── manifest.json   ← PWA config
├── sw.js           ← service worker (offline support)
├── icon-192.png    ← add your own app icon (optional)
├── icon-512.png    ← add your own app icon (optional)
└── README.md
```
