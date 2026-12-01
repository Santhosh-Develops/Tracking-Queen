# Tablet Tracker: how to put it on her phone

## What the app does
- Tablet days: 1, 3, 5 ... 31 Dec 2026 (alternate days).
- Between 7 AM and 8 PM, if she has not ticked, the app plays an alert sound and
  vibrates, and repeats every 10 minutes until she ticks.
- When she ticks, hearts appear and the love note from Santhosh opens.
- After 8 PM an unticked day turns red with a "you forgot" message.
- Works offline after the first open. Ticks are saved on her phone only.

## Honest limit
A phone app made this way can only play the sound while the app is open on screen
(or recently in the background). A fully closed app cannot ring by itself.
Backup for that: import `reminders.ics` (step 5). Those reminders ring even offline
and with the app closed, but they ring on every tablet day, even if she has ticked.

## 1. Put the app online once (needed so the phone can install it)
Option A, easiest (Netlify):
1. Unzip `tablet-app-final.zip` on a laptop.
2. Go to app.netlify.com/drop, sign up free, and drag the `tablet-app-final` folder in.
3. Netlify shows a link like https://something.netlify.app. Rename it if you like.
   Make sure the site is saved to your account so the link stays working.
Option B (GitHub Pages): new public repo, upload the files, Settings > Pages > main / root.

## 2. Install on her phone (do it together)
- Android: open the link in Chrome > menu (3 dots) > Install app.
- iPhone: open the link in Safari > Share > Add to Home Screen.
Open the app once with internet so it saves itself for offline use.

## 3. Turn on the alert sound (important)
1. Open the app from the home screen icon and tap "Turn on alert sound". Allow notifications.
2. She should hear a chime. If not: raise media volume and turn off silent mode.
3. Android: Settings > Apps > Tablet > Battery > Unrestricted.
   Allow it in Do Not Disturb if she uses that.

## 4. Test it
Change the phone time to a tablet day between 7 AM and 8 PM (or wait for 1 Dec),
open the app without ticking, and the alert should ring. Tick, and it stops.

## 5. Backup reminders (works with the app closed and offline)
- Laptop: calendar.google.com > Settings > Import & export > import `reminders.ics`
  into her Google account. It syncs to her phone's calendar.
- Android phone: send the file to her, tap it, and choose Calendar.
- iPhone: tap the file and choose Add All.
Reminders ring at 8:00 AM, 2:00 PM and 7:30 PM on 1, 3, 5 ... 31 Dec.
Change the messages in `index.html` (REMIND, FORGOT, LOVE lists at the top of the script).
