[README.md](https://github.com/user-attachments/files/36240044/README.md)
# Ferry Commute Rain

A one-page web app for biking to work on the Kitsap Transit Kingston–Seattle fast ferry. Open it in the morning and it tells you how much rain gear to pack for both rides: to work and home again.

## What it shows

- **Pack rating (1–3)**: the worse of your morning and evening rides, so you leave the house with the right gear for the trip home too.
- **Leave home / home by**: when to leave the house for your morning boat, and roughly when you'll get home on your evening boat, counting the drive on park & ride days.
- **Morning and evening cards**: each splits the trip into ride to the dock, crossing, and ride after landing. Every part shows its time, rain amount, chance of rain, temperature and wind. Each ride gets its own 1–3 rating.
- **Hourly rain strip (4am–8pm)**: the heavier of Kingston or Seattle each hour, with your riding times highlighted.
- **Ride notes**: wet roads from earlier rain, cold enough for gloves, and gusts strong enough to make a rough crossing.
- **Today / Tomorrow**: switches to tomorrow on its own once your evening boat has left.
- **Alert banner**: shows Kitsap Transit text alerts passed in by an iPhone Shortcut (see below).

## Rain gear scale

| Level | Meaning | Trigger while riding |
|---|---|---|
| 1 | Little to no rain gear | Under 0.01 in/hr and under 40% chance |
| 2 | Rain jacket at least | 0.01–0.05 in/hr, or 40%+ chance |
| 3 | Full rain kit | 0.05+ in/hr, or 70%+ chance with 0.02+ in/hr |

Each direction is rated by the worse of its bike rides. Crossings and drives are shown but don't count toward the rating. On drive days, the ride between the park & ride and the dock still counts.

## Ferry schedule

Weekday schedule effective Sept 28, 2026. Crossings take about 39 minutes.

| Leave Kingston | Arrive Pier 50 | | Leave Pier 50 | Arrive Kingston |
|---|---|---|---|---|
| 5:25a | 6:04a | | 3:20p | 3:59p |
| 7:05a | 7:44a | | 5:00p | 5:39p |
| 8:45a | 9:24a | | 6:45p | 7:24p |

There's no weekend service in winter, and holidays aren't built in. Check [Kitsap Transit rider alerts](https://www.kitsaptransit.com/service/fast-ferry/kingston-fast-ferry) for those.

**When the schedule changes**, edit these two lines near the top of the script in `index.html`. Times are minutes after midnight (7:05a = 7×60+5 = 425):

```js
const AM=[[325,"5:25a"],[425,"7:05a"],[525,"8:45a"]];   // depart Kingston
const PM=[[920,"3:20p"],[1020,"5:00p"],[1125,"6:45p"]]; // depart Pier 50
```

## Hosting on GitHub Pages

From a desktop browser:

1. **Prepare the files.** Put `index.html` (the app) and `README.md` in one folder on your computer.
2. **Create the repository.** At github.com, click **+** (top right) → **New repository**.
   - Name: `ferry`
   - Visibility: **Public** (free Pages needs a public repo)
   - Leave **Add a README** unchecked, since you're uploading your own
   - Click **Create repository**
3. **Upload the files.** On the new repo's page, click the **uploading an existing file** link (or **Add file → Upload files**). Drag `index.html` and `README.md` into the browser window, then click **Commit changes**.
4. **Turn on Pages.** Go to the repo's **Settings** tab → **Pages** (left sidebar). Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/(root)**, then click **Save**.
5. **Get the address.** After a minute or two, refresh the Pages settings. A banner shows **Your site is live at `https://USERNAME.github.io/ferry/`**. Open it to check the forecast loads, then send the link to your phone.

To update the app, go to **Add file → Upload files**, drag in the new `index.html`, and click **Commit changes**. It replaces the old file, and the site updates within a couple of minutes. The **Actions** tab shows a green check when it's done.

## First-time setup on your phone

1. Open the app address in **Safari** and check that the forecast loads.
2. Under **Your boats and rides**, pick your morning and evening boats. For each direction, choose **Bike from home** or **Drive + bike from park & ride**, then set:
   - Ride time between home and the Kingston dock
   - Drive time between home and the park & ride (default 20 min)
   - Ride time between the park & ride and the Kingston dock (default 10 min)
   - Ride time between Pier 50 and the office
   - How early you want to reach the dock (default 10 min)

   The app saves these on your phone.
3. **Home-screen icon:** in the **Shortcuts** app, make a shortcut with one action, **Open URLs** → the app address. Then use **Share → Add to Home Screen**. Don't use Safari's own Add to Home Screen. Home-screen web apps store data separately from Safari, and the alert banner relies on Safari's storage.

## Kitsap alerts banner (iPhone)

Kitsap Transit alert texts can be passed to the app automatically:

1. **Shortcuts → Automation → New Automation → Message**
2. Set **Sender** to the Kitsap Transit alerts contact. Choose **Run Immediately** and turn off **Notify When Run**.
3. Add these actions in order:
   1. **Text**, set to *Shortcut Input*
   2. **URL Encode**, using that Text
   3. **Text**: `https://USERNAME.github.io/ferry/?alert=` followed by the *URL Encoded Text* variable
   4. **Open URLs**

Alerts show for the rest of the day, newest first, and clear at midnight. Tap × to dismiss one sooner. A banner turns red when it mentions a cancellation or delay, or names one of your selected boats ("Your boat is affected").

**To test it,** temporarily set the sender to your own number and text yourself "7:05 a.m. sailing cancelled".

If an alert arrives while the phone is locked, the page may not open until you unlock it. The text itself still arrives as normal.

## Data and privacy

- **Weather:** [Open-Meteo](https://open-meteo.com/). It's free, needs no API key, and gives 15-minute rain forecasts where available, otherwise hourly. The app checks two points: the Kingston ferry dock and downtown Seattle near Pier 50.
- **Your data:** settings and alerts stay in your phone's browser storage. Nothing is sent to the website or anywhere else.
- The page is a single self-contained HTML file, with no build step and no server code.

## Limitations

- The weather forecast comes from a model, so a 2 on a showery day can still get you wet.
- It doesn't track live ferry status. Use the alert texts and Kitsap Transit's Ferry Tracker.
- Holiday schedules aren't built in.
