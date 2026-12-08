[README.md](https://github.com/user-attachments/files/36016653/README.md)
# Ferry Commute Rain

A one-page web app for biking to work on the Kitsap Transit Kingston–Seattle fast ferry. Open it in the morning and it tells you how much rain gear to pack for both rides: to work and home again.

## What it shows

- **Pack rating (1–3)**: the worse of your morning and evening rides, so you leave the house with the right gear for the trip home too.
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

Each direction is rated by the worse of its two rides. Crossings are shown but don't count toward the rating.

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

1. Create a public repository (for example `ferry`) with a README.
2. Upload the app as `index.html`. Use **Add file → Upload files → Commit changes**. On a phone, switch Safari to **Request Desktop Website** if the button is missing.
3. Go to **Settings → Pages** and set **Branch: main, /(root)**, then **Save**.
4. After a minute or two the app is live at `https://USERNAME.github.io/ferry/`.

To update the app, upload a new `index.html` to replace the old one.

## First-time setup on your phone

1. Open the app address in **Safari** and check that the forecast loads.
2. Under **Your boats and rides**, pick your morning and evening boats and set:
   - Ride time between home and the Kingston dock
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
