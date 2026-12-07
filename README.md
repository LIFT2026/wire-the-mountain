# Wire the Mountain

A walk-up phone game: each player draws fiber routes up a ski mountain for the lowest cost.
Players scan a QR code and play with no sign-in. Scores go to a live leaderboard automatically.

## Files

| File | What it is | How often it changes |
|---|---|---|
| `index.html` | The game, plus the leaderboard screen at `index.html#board` | With each game update |
| `firebase-config.js` | Your Firebase settings, event name, and minutes per player | Once, or when you start a new event |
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
- **Authentication → Sign-in method:** *Anonymous* is **Enabled**. *Google* is enabled only for the facilitator (see Groups). Every other provider stays off.
- **Authentication → Settings → Authorized domains:** your `your-username.github.io` is listed.
- **Firestore Database** exists and was created in *production mode*.

### 4. Upload to GitHub
In your repository: **Add file → Upload files**, drag in `index.html`, `firebase-config.js`,
`firestore.rules`, and `README.md`, then **Commit changes**. Wait 1–2 minutes for Pages to update.

### 5. Test it
1. On your phone, open `https://your-username.github.io/your-repo/`. Play a quick round and tap **Submit**.
   The banner should say **"Saved to the leaderboard ✓"**.
2. On a laptop, open the same address with `#board` at the end. Your test player should appear within a few seconds.
3. If the phone instead says to show your result screen to our staff, the save didn't work.
   See *Troubleshooting* below.

### 6. Make the QR code
Point the QR code at the plain address (**without** `#board`). Put the `#board` address on the projector or TV.

## Groups (one-time setup)
The leaderboard can split scores into groups (Group 1, Group 2…) while keeping every score.
Only you, the facilitator, can start a group.

1. **Turn on Google sign-in for the facilitator:** Firebase → **Authentication → Sign-in method → Google → Enable**,
   choose your support email, then **Save**. Players still never sign in. Only the leaderboard's facilitator panel uses Google.
2. **Upload the new `index.html`** (and this `firestore.rules` copy) to GitHub.
3. Open the leaderboard (`…/#board`), click **Facilitator sign-in (Google)**, and sign in.
   The Facilitator panel then shows your **Facilitator ID**. Click **Copy**.
4. In `firestore.rules`, replace `PASTE-YOUR-FACILITATOR-ID` with that ID. Paste the whole file into
   **Firestore Database → Rules** and click **Publish**.
5. On the leaderboard, type a group name (for example `Group 1`) and click **Start**.

Scores submitted before any group was started are filed under **Test**.

## Using groups
- **This group** tab: the current group's Top 10 players and "Just finished". It starts empty for each new group.
- **All groups · Top 25** tab: the best 25 individual scores across every group, with each player's group.
  Test scores are hidden unless you tick **Include Test scores**. The Groups list shows each group's player count and best score.
- **Start a new group:** type the name in the Facilitator panel and click **Start**. Names can't repeat
  (capitalization doesn't matter), and "Test" is reserved.
- A player belongs to the group that was current when they tapped **Start building**, so players mid-game when you
  switch stay in their original group.
- The CSV export includes a **group** column.

## Running the event
- Each player gets their own timer (default 7 minutes), starting when they tap **Start building**.
- Players can submit as often as they like. Each new submission replaces their earlier score.
  **I'm finished**, or the timer running out, locks in their final network.
- **Play again** starts a fresh run on the same phone.
- The leaderboard re-scores every entry from its actual network. Anything that doesn't match is
  tagged **Check** and moved to the bottom.
- The leaderboard hides the cheapest possible network and the snack locations. Tick
  **Show the cheapest possible network** for a big reveal at the end.

## Common changes
- **Minutes per player:** edit `TEAM_MINUTES` in `firebase-config.js` (0 = no timer).
- **Fresh leaderboard for a new event:** change `EVENT_CODE` in `firebase-config.js`. Old results stay saved.
- **Game updates:** upload the new `index.html` to replace the old one. Nothing in Firebase needs to change.

## Moderation
To hide a rude player name or remove a test entry: **Firestore Database → Data → events → (your event code) → results**,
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
| "Firebase refused the change" when starting a group | The facilitator ID in the rules doesn't match yours, or the rules weren't published |
| "Google sign-in is turned off" | Enable Google under Authentication → Sign-in method |

## Security notes
- Only player names (first names or nicknames), scores, and drawn networks are collected. Suggest nicknames, since names appear on the public leaderboard.
- Players can add and update only their own result. Nobody can delete anything from the game.
- Never upload a Firebase **service account** `.json` file or any password or token to GitHub.
- Stay on Firebase's free **Spark** plan, which has hard daily limits and no bill.
