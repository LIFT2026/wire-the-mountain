# Wire the Mountain

A walk-up phone game: draw fiber routes up a ski mountain for the lowest cost.
Players scan a QR code and play with no sign-in. Scores go to a live leaderboard automatically.

## Files

| File | What it is | How often it changes |
|---|---|---|
| `index.html` | The game, plus the leaderboard screen at `index.html#board` | With each game update |
| `firebase-config.js` | Your Firebase settings, event name, and minutes per team | Once, or when you start a new event |
| `firestore.rules` | Security rules to paste into Firebase (this copy is for your records) | Rarely |
| `README.md` | This guide | Rarely |

## One-time setup

### 1. Paste your Firebase settings
Open `firebase-config.js` and replace each `PASTE...` value with the matching value from
**Firebase → Project settings → General → Your apps → firebaseConfig**. Keep the quotes.

These values are designed to be public. Your data is protected by the security rules, not by hiding these.

### 2. Publish the security rules
In Firebase, open **Firestore Database → Rules**, delete everything in the editor, paste in the full
contents of `firestore.rules`, and click **Publish**.

### 3. Check the Firebase settings
- **Authentication → Sign-in method:** *Anonymous* is **Enabled**. Every other provider stays off.
- **Authentication → Settings → Authorized domains:** your `your-username.github.io` is listed.
- **Firestore Database** exists and was created in *production mode*.

### 4. Upload to GitHub
In your repository: **Add file → Upload files**, drag in `index.html`, `firebase-config.js`,
`firestore.rules`, and `README.md`, then **Commit changes**. Wait 1–2 minutes for Pages to update.

### 5. Test it
1. On your phone, open `https://your-username.github.io/your-repo/`. Play a quick round and tap **Submit**.
   The banner should say **"Saved to the leaderboard ✓"**.
2. On a laptop, open the same address with `#board` at the end. Your test team should appear within a few seconds.
3. If the phone instead says to show your result screen to the team, the save didn't work.
   See *Troubleshooting* below.

### 6. Make the QR code
Point the QR code at the plain address (**without** `#board`). Put the `#board` address on the projector or TV.

## Running the event
- Each team gets its own timer (default 7 minutes), starting when they tap **Start building**.
- Teams can submit as often as they like. Each new submission replaces their earlier score.
  **I'm finished**, or the timer running out, locks in their final network.
- **Play again** starts a fresh run on the same phone.
- The leaderboard re-scores every entry from its actual network. Anything that doesn't match is
  tagged **Check** and moved to the bottom.
- The leaderboard hides the cheapest possible network and the snack locations. Tick
  **Show the cheapest possible network** for a big reveal at the end.

## Common changes
- **Minutes per team:** edit `TEAM_MINUTES` in `firebase-config.js` (0 = no timer).
- **Fresh leaderboard for a new event:** change `EVENT_CODE` in `firebase-config.js`. Old results stay saved.
- **Game updates:** upload the new `index.html` to replace the old one. Nothing in Firebase needs to change.

## Moderation
To hide a rude team name or remove a test entry: **Firestore Database → Data → events → (your event code) → results**,
find the entry, and delete it. Only people with access to your Firebase project can do this.

## After the event
1. On the leaderboard screen, click **Download all results (CSV)**.
2. Freeze the leaderboard: in **Firestore Database → Rules**, replace the `allow create` and `allow update`
   lines with `allow create, update: if false;` and click **Publish**.
3. When you no longer need it, delete the Firebase project (**Project settings → General → Delete project**)
   and archive the GitHub repository.

## Troubleshooting
| Symptom | Likely cause |
|---|---|
| Leaderboard says "Not connected to Firebase yet" | `firebase-config.js` still has `PASTE...` values, or wasn't uploaded |
| Leaderboard says "Can't read results (permission-denied)" | Rules weren't published, or were pasted incompletely |
| Phone says to show the result screen, and nothing appears on the board | Anonymous sign-in is off, or your github.io domain isn't in Authorized domains |
| Changes don't show up | GitHub Pages is still updating. Wait 2 minutes and refresh (close and reopen the tab on a phone) |
| Error that mentions an organization policy | Ask IT. Your company may restrict a Firebase feature |

## Security notes
- No personal information is collected: only team names, scores, and drawn networks.
- Players can add and update only their own result. Nobody can delete anything from the game.
- Never upload a Firebase **service account** `.json` file or any password or token to GitHub.
- Stay on Firebase's free **Spark** plan, which has hard daily limits and no bill.
