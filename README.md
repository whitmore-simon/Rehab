# Rehab Programme – phone app with live heart rate

Large-print weekly rehab/gym programme with timers, loads, WhatsApp/email sharing,
programme import, and live heart rate from a Bluetooth strap (Myzone MZ-3 or any
standard heart-rate strap).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets Android install it as an app with its own icon |
| `sw.js` | Makes it open without signal once it has been opened once |
| `icon-*.png` | App icons |

## 1. Put it on GitHub Pages (free)

1. On github.com, create a new **public** repository, e.g. `rehab`.
2. **Add file → Upload files**, drag in all the files from this folder, and commit.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the address appears at the top of that page:
   `https://YOUR-USERNAME.github.io/rehab/`

Nothing personal is stored in the repository. Your loads, ticks and times stay on your phone.

## 2. Install it on your phone

1. Open the address in **Chrome** on your Android phone.
2. Tap **⋮ → Install app** (or **Add to Home screen**).
3. Open it from the new **Rehab** icon. It runs full screen like any other app.

## 3. Bring your programme across from the Claude version

1. In the Claude version: **Menu → New programme → Show my current programme**.
   Press and hold the text, then **Select all → Copy**.
2. In the new app: **Menu → New programme**, paste, tap **Check**, then **Use this programme**.

This brings over every session and your weekly plan. Loads need typing in again.

## 4. Connect the MZ-3

1. Put the strap on and moisten the pads so it wakes up.
2. Make sure the **Myzone app is not connected** to it. The MZ-3 only talks to one
   app at a time. Open the Myzone app after your session to upload the workout.
3. In the app, tap **Connect heart-rate strap** and pick the Myzone strap from the list.
4. Set your **max heart rate** in **Menu → Heart rate** to get Myzone zone colours
   (grey 50%, blue 60%, green 70%, yellow 80%, red 90%).

The screen stays on while the strap is connected. Tap **Stop** when you're done.

**If the strap doesn't appear in the list:** check that Bluetooth is on and that Chrome
has the *Nearby devices* permission (Android Settings → Apps → Chrome → Permissions).

## Backups

Everything is stored on the phone. Use **Menu → Backup → Save a backup** now and then
(you can send it to yourself by email), and **Restore a backup** on a new phone.

## Updating the app later

Upload the new `index.html` over the old one, and change `rehab-v1` to `rehab-v2`
(and so on) at the top of `sw.js`. The phone picks up the new version the second
time you open the app.
