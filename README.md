# Ironwise: installable Android app with AI coach

This folder has two parts:

| Folder | What it is | Where it runs |
|---|---|---|
| `docs/` | The app (an installable web app, or PWA): workouts, voice-driven workout mode, food and calorie tracking, progress, coach chat | Free GitHub Pages hosting, then installed on your phone |
| `worker/` | The coach server: holds your Anthropic API key and passes coach messages to Claude | Free Cloudflare Workers account |

Your workout and food log is stored **on your phone only**. Use **You → Backup** now and then.

## What's in the app

- **Workout mode**: one set at a time, with big − / + buttons for weight and reps and a large **Done** button. A rest timer starts on its own and buzzes, beeps and says "Go" when rest is over. The screen stays on.
- **Live coach (hands-free)**: put your earbuds in, start your music, then tap **Start workout**. The coach talks over your music: it tells you each exercise, weight and reps, logs what you say ("done", "7 at 80", "actually it was 8"), runs your rest and counts you back in, and answers anything else ("this feels too heavy", "my shoulder's tight"). Other things you can say: "skip rest", "more rest", "how long left", "what's next", "skip", "undo", "finish", "stop listening". **Pocket** turns the screen black so it doesn't register touches in your pocket; hold the screen for a second to unlock. Keep Ironwise open: Android stops the mic when you switch apps or the screen turns off. In a loud gym, turn on **You → Voice → Only answer when I say "coach"**.
- **Talk instead of typing**: tap the mic and say "8 reps at 80" or "done" to log a set, or say anything else ("this feels too heavy", "my knee hurts") and the coach answers and changes the plan. Voice works in Chrome; allow the microphone the first time.
- **Coach everywhere**: the orange button in the middle of the bottom bar opens the coach. Replies appear as they are written, and can be read aloud (speaker button). The coach can swap exercises, change weights, log sets, log food and log your body weight.
- **Food tracking (optional)**: say or type what you ate ("2 eggs, toast and a latte") and the coach logs it with calories and protein. Daily targets are worked out from your details in **You**. Turn it off under **You → Nutrition → Track food and calories** to hide the Food tab.
- **Progress**: strength, body weight, calories per day and sets per muscle.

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

The coach uses two models, set in `worker/wrangler.toml`: Claude Opus 5.5 for judgment calls (pain, injury, programming, diet planning) and Claude Haiku 5.5 for routine messages (logging sets and food, quick swaps). Roughly 1–2 cents per Opus message and under 0.1 cent per Haiku message.

## 3. Deploy the coach server on Cloudflare (from your phone, no computer needed)

The repository has a GitHub Action (`.github/workflows/deploy-coach.yml`) that deploys the coach server for you. You only create the keys and store them in GitHub.

1. **Cloudflare account.** Sign up free at dash.cloudflare.com. Open **Workers & Pages** once, so Cloudflare sets up your `workers.dev` address. Copy your **Account ID**, shown on that page.
2. **Cloudflare token.** Profile icon → **My Profile → API Tokens → Create Token → Edit Cloudflare Workers → Use template**. Under Account Resources, pick your account; under Zone Resources, **All zones**. **Continue to summary → Create Token**, then copy it. It's shown only once.
3. **Access code.** Make up a long password, for example 30 or more random letters and numbers. You'll type it into the app too.
4. **Store the four secrets in GitHub.** In the repository: **Settings → Secrets and variables → Actions → New repository secret**, once for each:

   | Name | Value |
   |---|---|
   | `CLOUDFLARE_API_TOKEN` | the token from step 2 |
   | `CLOUDFLARE_ACCOUNT_ID` | the Account ID from step 1 |
   | `ANTHROPIC_API_KEY` | the key from section 2 |
   | `APP_TOKEN` | the access code from step 3 |

   Type them into GitHub yourself. Don't paste them into a chat with any AI or bot.
5. **Deploy.** **Actions → Deploy coach server → Run workflow**. It also runs on its own whenever `worker/` changes. When it turns green, open the run and find the address in the log, like `https://ironwise-coach.YOUR-NAME.workers.dev`.
6. In the app: **You → Coach server**. Enter that address and your access code, then tap **Test connection**.

**Choosing models.** Edit `worker/wrangler.toml` (`COACH_MODEL`, `LIGHT_MODEL`, `ROUTING`) and push; the server redeploys itself. To compare models while testing, use **You → Coach server → Model** in the app: **Best** forces the main model, **Light** the cheap one, and **Auto** follows the server's routing. Each reply shows which model answered and what it cost, and the server logs the same (Cloudflare dashboard → Workers → ironwise-coach → Logs).

**From a computer instead:** in `worker/`, run `npm install`, `npx wrangler login`, `npx wrangler secret put ANTHROPIC_API_KEY`, `npx wrangler secret put APP_TOKEN`, then `npx wrangler deploy`.

Only requests from your app's address that carry your access code are answered, so nobody else can spend your credits.

## 4. Install on your Z Fold

1. On the phone, open `https://dougbenville-thing.github.io/gravl-app/` in **Chrome**.
2. Tap **Install app** in the app's header, or Chrome's **⋮ menu → Install app**. Ironwise is now in your app drawer, opens full screen, and works offline. Only the coach needs a connection.
3. In the app, go to **You → Coach server**. Enter the server address from step 3 and your access code, then tap **Test connection**. It should say "Connected. Your coach is ready."

That's it. Steps 5 and 6 are optional.

## 5. Optional: make an APK or Play Store package

1. Go to **pwabuilder.com**, enter `https://dougbenville-thing.github.io/gravl-app/` and choose **Package for stores → Android**.
2. Download the package. It contains:
   - an **APK** you can install directly. On the Fold, open it and allow installs from that source when asked.
   - an **AAB** for Google Play. Uploading it needs a Google Play developer account, which has a one-time $25 fee.
   - a **signing key**. Keep it safe; you need it for every future update.
   - an **`assetlinks.json`** file. Android only reads it from the root of the site, and this app lives in a sub-folder (`/gravl-app/`). Without it, the APK works but shows a slim browser bar at the top. To remove the bar, create a second repository named exactly `dougbenville-thing.github.io` and put the file at `.well-known/assetlinks.json` there, plus an empty file named `.nojekyll` at the top so GitHub Pages serves that folder.

## 6. Updating the app later

- Change files in `docs/` and push them to the repository. In `docs/sw.js`, bump `VERSION` (for example from `ironwise-v3` to `ironwise-v4`) so phones pick up the new version. The change appears the next time the app opens online.
- Coach server changes deploy automatically when `worker/` changes on main.

**Coach server updates** deploy on their own through the GitHub Action whenever `worker/` changes.

## Troubleshooting

| Message in the app | Fix |
|---|---|
| "Wrong access code" | The access code in **You → Coach server** must exactly match the `APP_TOKEN` secret. |
| "This app address isn't allowed" | `ALLOWED_ORIGINS` in `wrangler.toml` must match the address in Chrome's bar (no trailing slash). Redeploy after changing it. |
| "The coach server's API key was rejected" | Run `npx wrangler secret put ANTHROPIC_API_KEY` again with a valid key. |
| "Couldn't reach your coach server" | Check the server address and your phone's connection. |
| Coach answers stop making sense after a very long chat | Tap **New chat**. The app also starts a fresh chat automatically once a conversation gets very long. |

| The mic button does nothing | Use Chrome, and allow the microphone: tap the lock icon by the address, or Android Settings → Apps → Chrome → Permissions. |
| The coach says it can't log food or sets | Redeploy the coach server: **Actions → Deploy coach server → Run workflow**. |
| The deploy action fails | Open the failed run and read the red step. Usually a secret is missing or misnamed, the Cloudflare token lacks Workers permission, or the `workers.dev` address isn't set up yet (open Workers & Pages once). |

Server logs: Cloudflare dashboard → Workers → ironwise-coach → Logs.
