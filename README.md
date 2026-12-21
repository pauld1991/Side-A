# Side A: setup guide

Side A is a one-album-at-a-time jukebox. You pick a record, it plays start to finish in order on your Chromecast Audio, and there's no skip button.

It's a small website that lives on GitHub Pages, which is free. The tablet just opens it full-screen like an app. Spotify plays the music on the Chromecast, so the tablet does very little work.

Allow about an hour for the whole setup, done once.

---

## What you need

- **Spotify Premium.** Spotify only lets personal apps control playback for Premium accounts.
- **A free GitHub account** at github.com, to host the app.
- **A tablet.** Any Android tablet with Chrome is fine. A laptop or phone works for testing too.
- **Chromecast Audio** on the same Wi-Fi network.
- *Optional:* a smart plug that can be switched on by a web link, and a free fanart.tv key for big artist photos.

---

## Step 1: Make the "Jukebox" playlist in Spotify

1. In Spotify, create a playlist called **Jukebox**.
2. For each album you want on the jukebox, add **one track** from it (any track). Side A shows the whole album.
3. To remove an album, remove that track.

The order you add them sets the "Recent" sort in the app.

---

## Step 2: Put the app on GitHub Pages

1. Sign in at github.com, click **+** (top right), then **New repository**.
2. Name it `side-a`, set it to **Public**, tick **Add a README file**, and click **Create repository**.
3. Click **Add file**, then **Upload files**. Drag in `index.html`, `manifest.webmanifest`, `icon.svg` and `icon-512.png`, then click **Commit changes**.
4. Go to **Settings**, then **Pages** (left menu). Under *Branch* choose **main** and **/ (root)**, then **Save**.
5. Wait a minute or two, then refresh. GitHub shows your address, for example:
   `https://yourname.github.io/side-a/`

Open that address. You should see the Side A welcome screen. Tap **Look around first** to try the demo.

---

## Step 3: Create your Spotify developer app

1. Go to **developer.spotify.com/dashboard** and sign in with your Spotify account.
2. Click **Create app** and fill it in:
   - **App name:** Side A
   - **App description:** Personal album jukebox
   - **Redirect URI:** your GitHub address from Step 2, **exactly**, including the final `/`
     (e.g. `https://yourname.github.io/side-a/`), then click **Add**
   - **Which API/SDKs:** tick **Web API**
3. Agree to the terms and **Save**.
4. On the app page, copy the **Client ID**. You don't need the Client Secret.
5. Under **User Management**, add your own name and Spotify email. This avoids "user not registered" errors.

> Tip: in the app, open Settings. The exact Redirect URI to paste into Spotify is shown there, so you can copy it rather than type it.

---

## Step 4: Connect the app

1. Open your GitHub address and tap **Set up Spotify**.
2. Paste the **Client ID**.
3. Leave the playlist as **Jukebox**, or paste the playlist's share link.
4. Tap **Connect Spotify** and approve the access request.

Your albums should appear.

---

## Step 5: Choose your speakers

1. Make sure the Chromecast Audio is powered on.
2. Open the **Spotify app** on the tablet or your phone, tap the speaker icon, and pick the Chromecast once. This makes Spotify "see" it.
3. In Side A, open **Settings** and tap **Find devices**, then tap your Chromecast. Save.

Spotify sometimes forgets about Cast devices after they've been off for a while. If an album won't start ("Couldn't find your speakers"), repeat point 2. Keeping the Spotify app installed on the tablet helps.

---

## Step 6: One-button power (optional)

When you tap **Drop the needle**, Side A can call a web link to switch the smart plug on. It then waits for the Chromecast to boot (20 seconds by default) before starting the album.

Google Home itself has no simple link to call, so this depends on the plug. Common options:

| Plug | How to get a link |
|---|---|
| TP-Link Tapo / Kasa, Smart Life, Meross, many others | **IFTTT** (free tier): make an applet *"If Webhooks → Then turn on plug"*. Your link is `https://maker.ifttt.com/trigger/speakers_on/with/key/YOUR_KEY`. |
| Anything in **Home Assistant** | Create an automation with a *Webhook* trigger. Use your Nabu Casa `https://` address for the link. |
| Shelly | Use Shelly's cloud or Home Assistant. A plain local `http://` link is blocked by the browser on an `https://` page. |

Paste the link into **Settings → Speaker power link**. If the speakers are already on and playing, Side A skips the wait.

Tell Claude which plug you have and it can give you the exact steps.

---

## Step 7: Artist photos (optional)

1. Create a free account at **fanart.tv**, then go to your profile and get an **API key**.
2. Paste it into **Settings → fanart.tv API key**.

While a record plays, a wide artist photo fills the background. Without a key, Side A uses Spotify's artist photo, or a soft blur of the album cover.

---

## Step 8: Set up the tablet as a jukebox

1. Open your GitHub address in **Chrome** on the tablet.
2. Tap the ⋮ menu, then **Add to Home screen** (or **Install app**). It now opens full-screen with no browser bars.
3. In the **Spotify app** settings, turn **Autoplay off**, so Spotify doesn't carry on with similar songs after an album. Side A also pauses Spotify if it does.
4. *Optional:* Android **Settings → Display**, set screen timeout to taste. Side A keeps the screen awake while a record is playing.

---

## Using an older iPad (original iPad Air, iOS 12)

Side A works on iOS 12 and switches to a lighter mode there, with fewer blur and motion effects so it stays smooth.

1. Open your address in **Safari** (Chrome on old iPads can't add apps to the home screen).
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open Side A **from the home-screen icon** and set it up there. The icon keeps its own settings, separate from Safari.
4. Copy your settings across rather than retyping them. On the laptop, go to **Settings → Setup code → Make setup code**. Send the code to the iPad (Notes, email or AirDrop), then on the iPad paste it into **Setup code** and tap **Use code**. Then tap **Connect Spotify**.
5. If Spotify sign-in doesn't come back to the app, make a new code on the laptop with **Include my Spotify sign-in** ticked, and use that.
6. In iPad **Settings → Display & Brightness → Auto-Lock**, choose **Never**. Older iPads can't be kept awake by the app.

## How it behaves

- **Drop the needle:** speakers on (if set), shuffle and repeat switched off, then the album plays from track 1.
- **No skip button.** Pause and **Lift the needle** (stop) are the only controls. Spotify on your phone can still skip, because this is a habit, not a lock.
- **If shuffle gets switched on** elsewhere, Side A turns it back off.
- **When the album ends,** you see "That's the record". If Spotify starts something else afterwards, Side A pauses it.
- **If you start something else** on Spotify mid-album, Side A steps aside and leaves it alone.

## Troubleshooting

| Problem | Fix |
|---|---|
| "INVALID_CLIENT: Invalid redirect URI" | The Redirect URI in Spotify must match the address in Settings exactly, including the final `/`. |
| "User not registered in the developer dashboard" | Step 3, point 5: add yourself under User Management. |
| "Couldn't find a playlist called…" | Check the name in Settings, or paste the playlist's share link instead. |
| "Couldn't find your speakers" | Pick the Chromecast once in the Spotify app (Step 5), then try again. |
| "Spotify needs a Premium account" | Playback control only works with Premium. |
| "Couldn't open the crate" on one device only | Settings are per device. Copy them with **Settings → Setup code**. |
| Album appears but won't play on tablet browser | Spotify plays on the Chromecast, not the tablet. Check the device name in Settings. |

---

## Coming next: albums that aren't on Spotify

Phase two adds a Dropbox (or Google Drive) folder of albums, one folder per album:

```
Side A/
  Artist - Album/
    01 First track.mp3
    02 Second track.mp3
    cover.jpg
```

These will appear in the crate alongside your Spotify records and cast straight to the Chromecast.
