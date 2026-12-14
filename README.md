# ⛳ Green Jackets Pick'em League

A no-fuss PGA Tour pick'em site for golf fans, friends, and the group chat that never shuts up about who's winning this week.

Every tournament, you pick **one golfer**. If your longshot goes low on Sunday, you get bragging rights *and* a lot of points. If your pick misses the cut, well... there's always next week.

<!-- 📸 Swap in a real screenshot: save it as docs/screenshots/picks.png and uncomment the line below -->
<!-- ![The Picks tab during a live tournament](docs/screenshots/picks.png) -->

---

## 🏌️ How it works

1. **Sign in** with Google or an email and password.
2. **Pick a golfer** from this week's field. Each golfer can only be taken by one person per tournament, so whoever picks first gets them.
3. **Change your mind** as often as you want until your golfer tees off. Once they're on the course, your pick is locked in. 🔒
4. **Watch the leaderboard** update live all weekend (scores, holes played, and position).
5. **Check the standings** to see who's up for the season, with a chart of everyone's points over time.

### 🧮 Scoring

Points reward people who take a chance on a longshot:

```
points = (odds ÷ finishing position ÷ 100) × event multiplier
```

| Event type   | Multiplier |
| ------------ | ---------- |
| Regular      | 1×         |
| Signature    | 1.25×      |
| Major 🏆     | 2×         |

So a **+5000** longshot who finishes **5th** at a regular event earns `5000 ÷ 5 ÷ 100 = 10.00` points. If they do that at a major, it's **20.00**. Tied golfers share the better position (a T3 counts as 3rd), and a missed cut or withdrawal is worth **0**.

---

## 🖼️ A quick look

<!-- Add screenshots to docs/screenshots/ and uncomment as you go -->

| Picks | Standings | Schedule |
| :---: | :-------: | :------: |
| <!-- ![Picks](docs/screenshots/picks.png) --> *screenshot coming soon* | <!-- ![Standings](docs/screenshots/standings.png) --> *screenshot coming soon* | <!-- ![Schedule](docs/screenshots/schedule.png) --> *screenshot coming soon* |

- **Picks**: this week's field with odds and tee times, plus everyone's picks and live scores.
- **Schedule**: the season's events, each marked as regular, signature, or major.
- **Standings**: the season leaderboard and a points-over-time chart. Points start fresh each season (a tournament counts toward the year it starts in), and a **Season** menu shows past seasons' final standings, champion, and schedule with winners.
- **Admin** (commissioner only): set up tournaments, import the schedule, update results, and clear picks if someone needs a do-over.

---

## 🤖 What runs behind the scenes

The site is one static page, and GitHub Actions do the boring work so the commissioner doesn't have to.

| Workflow | When it runs | What it does |
| -------- | ------------ | ------------ |
| **Weekly field and odds** ([`pga-setup.js`](pga-setup.js)) | Tue & Wed, twice a day | Gets this week's field, Round 1 tee times, and odds from pgatour.com and saves them to Firestore. It won't write anything once the first group has teed off, so the odds stay put. When something actually changes, [`notify.js`](notify.js) emails everyone: an "odds are up" email the first time each week, then an "odds updated" email listing what moved. If nothing changes, nothing is saved and no email is sent. |
| **Sync ESPN leaderboard** ([`sync.js`](sync.js)) | Every 5 min, Thu–Mon | Copies the live ESPN leaderboard (scores, holes played, positions, cuts) into Firestore so everyone's points update live. Keeps going until ESPN marks the event complete, so weather-delayed Monday finishes are covered. When it does, [`notify.js`](notify.js) emails everyone the results, once: the week's winner, the season standings and who moved, the best pick of the week, and a preview of the next event. |
| **Results email** ([`results-email.js`](results-email.js)) | By hand only | Previews, sends, or re-sends the results email for a tournament. Use it when an event went final before the automatic email existed, or to check what the email will say. Dry run is on by default. |

All of these can be started by hand from the **Actions** tab, and they include dry-run and preview options so you can see what would change before anything is saved or sent.

---

## 🧰 Tech stack

- **Frontend:** one [`index.html`](index.html) with plain JavaScript. No framework and no build step.
- **Auth & data:** Firebase Authentication and Cloud Firestore.
- **Automation:** GitHub Actions running Node 20 with `firebase-admin`.
- **Data sources:** pgatour.com (field, tee times, odds) and ESPN's public scoreboard feed (live scores).

```
pickem-site/
├── index.html          # the whole app: picks, schedule, standings, admin
├── sync.js             # ESPN → Firestore live leaderboard sync
├── pga-setup.js        # pgatour.com → Firestore weekly field + odds
├── notify.js           # the emails: odds posted/updated, and weekly results
├── results-email.js    # preview or re-send a results email by hand
├── package.json        # firebase-admin + nodemailer
└── .github/workflows/
    ├── sync.yml          # runs sync.js during tournament play (and the results email at the end)
    ├── pga-setup.yml     # runs pga-setup.js early in the week
    └── results-email.yml # results email by hand
```

---

## 🚀 Running your own league

Want to start one with your own crew? Here's how to set it up:

1. **Create a Firebase project.** Turn on Authentication (Google + Email/Password) and Firestore.
2. **Update the config.** In `index.html`, paste your Firebase config and set the admin email (look for the `PASTE YOUR FIREBASE CONFIG HERE` comment). The admin email needs to match your Firestore security rules.
3. **Host it.** Because it's a single static file, GitHub Pages, Firebase Hosting, or any other static host will work.
4. **Add the repo secrets** under *Settings → Secrets and variables → Actions*:
   - `FIREBASE_SERVICE_ACCOUNT`: the JSON key for a Firebase service account. Give it the **Firebase Rules Admin** role too, so the *Deploy Firestore rules* workflow can publish `firestore.rules` whenever it changes (also set your project id in `.firebaserc`).
   - `PGA_API_KEY`: the public pgatour.com site key (used by the weekly setup)
   - *(optional, for odds emails)* `SMTP_HOST`, `SMTP_PORT` (default 465), `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`. For Gmail, use `smtp.gmail.com` and an [app password](https://myaccount.google.com/apppasswords). Without these, the emails are skipped. You can also add an Actions **variable** `SITE_URL` to put a link to the site in the email.
5. **Try a dry run.** Start both workflows by hand with the preview/dry options to make sure everything connects, then let the schedules take over.

To test a script locally:

```bash
npm install
PREVIEW=1 node sync.js        # print what ESPN returns, nothing is written
SELFTEST=1 node pga-setup.js  # use fake data, no network needed
```

---

## 🙌 A friendly note

This is a just-for-fun side project for a group of friends. It isn't affiliated with the PGA TOUR, ESPN, Augusta National, or any sportsbook, and no real money is involved. Hit 'em straight! ⛳🍻
