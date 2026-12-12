# Ironwise: installable Android app with AI coach

This folder has two parts:

| Folder | What it is | Where it runs |
|---|---|---|
| `docs/` | The app (an installable web app, or PWA): workouts, recovery map, progress, coach chat | Free GitHub Pages hosting, then installed on your phone |
| `worker/` | The coach server: holds your Anthropic API key and passes coach messages to Claude | Free Cloudflare Workers account |

Your workout log is stored **on your phone only**. Use **Settings → Backup** now and then.

You need a computer with [Node.js](https://nodejs.org) (version 20 or newer) for step 3. All other steps can be done on the phone or a computer.

---

## 1. Turn on GitHub Pages (2 minutes)

The files are already in the repository **dougbenville-thing/gravl-app**.

1. In the repository on github.com: **Settings → Pages → Build and deployment**. Set the source to **Deploy from a branch**, the branch to **main**, and the folder to **/docs**. Save.
2. After a minute or two, the app is at **https://dougbenville-thing.github.io/gravl-app/**.

## 2. Get an Anthropic API key

1. Sign in at **console.anthropic.com** (a Claude Console account, separate from claude.ai) and add a payment method.
2. **API keys → Create key**. Copy it somewhere safe for the next step. Don't put it in the app or on GitHub.
3. Recommended: set a monthly **spend limit** under **Limits**.

The coach uses Claude Opus 5.5 ($4 per million input tokens, $20 per million output tokens). A typical coach message costs roughly a few cents.

## 3. Deploy the coach server on Cloudflare (about 10 minutes, on a computer)

1. Make a free account at dash.cloudflare.com.
2. Open a terminal in the `worker` folder and run:

   ```bash
   npm install
   npx wrangler login
   ```

3. `worker/wrangler.toml` is already set to allow your app's address: `ALLOWED_ORIGINS = "https://dougbenville-thing.github.io"`. Change it only if the app moves.

4. Store your two secrets. Each command asks you to paste the value:

   ```bash
   npx wrangler secret put ANTHROPIC_API_KEY   # paste the key from step 2
   npx wrangler secret put APP_TOKEN           # make up a long access code, e.g. 30+ random letters and numbers
   ```

5. Deploy:

   ```bash
   npx wrangler deploy
   ```

   It prints your server address, like `https://ironwise-coach.YOUR-NAME.workers.dev`.

Only requests from your app's address that carry your access code are answered, so nobody else can spend your credits.

## 4. Install on your Z Fold

1. On the phone, open `https://dougbenville-thing.github.io/gravl-app/` in **Chrome**.
2. Tap **Install app** in the app's header, or Chrome's **⋮ menu → Install app**. Ironwise is now in your app drawer, opens full screen, and works offline. Only the coach needs a connection.
3. In the app, go to **Settings → Coach server**. Enter the server address from step 3 and your access code, then tap **Test connection**. It should say "Connected. Your coach is ready."

That's it. Steps 5 and 6 are optional.

## 5. Optional: make an APK or Play Store package

1. Go to **pwabuilder.com**, enter `https://dougbenville-thing.github.io/gravl-app/` and choose **Package for stores → Android**.
2. Download the package. It contains:
   - an **APK** you can install directly. On the Fold, open it and allow installs from that source when asked.
   - an **AAB** for Google Play. Uploading it needs a Google Play developer account, which has a one-time $25 fee.
   - a **signing key**. Keep it safe; you need it for every future update.
   - an **`assetlinks.json`** file. Android only reads it from the root of the site, and this app lives in a sub-folder (`/gravl-app/`). Without it, the APK works but shows a slim browser bar at the top. To remove the bar, create a second repository named exactly `dougbenville-thing.github.io` and put the file at `.well-known/assetlinks.json` there, plus an empty file named `.nojekyll` at the top so GitHub Pages serves that folder.

## 6. Updating the app later

- Change files in `docs/` and push them to the repository. In `docs/sw.js`, bump `VERSION` (for example to `ironwise-v2`) so phones pick up the new version. The change appears the next time the app opens online.
- For coach server changes, run `npx wrangler deploy` again in `worker/`.

## Troubleshooting

| Message in the app | Fix |
|---|---|
| "Wrong access code" | The access code in Settings must exactly match the `APP_TOKEN` secret. |
| "This app address isn't allowed" | `ALLOWED_ORIGINS` in `wrangler.toml` must match the address in Chrome's bar (no trailing slash). Redeploy after changing it. |
| "The coach server's API key was rejected" | Run `npx wrangler secret put ANTHROPIC_API_KEY` again with a valid key. |
| "Couldn't reach your coach server" | Check the server address and your phone's connection. |
| Coach answers stop making sense after a very long chat | Tap **New chat**. The app also starts a fresh chat automatically once a conversation gets very long. |

Server logs: Cloudflare dashboard → Workers → ironwise-coach → Logs.
