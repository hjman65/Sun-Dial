# Sun-Dial

A calendar drawn as a solar system. Earth's place on its orbit around the Sun is the date: the ring is split into months and days, and the Moon orbits Earth at its real phase.

Open `index.html` in a browser, or run `node serve.js` and go to http://localhost:8080.

## Connecting Google Calendar

There are two ways to bring in your events.

**Live sync (read-only).** This needs the page served over http(s), so run `node serve.js`, and you need a Google OAuth client ID:

1. In the [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Calendar API**.
2. Set up the OAuth consent screen (External) and add your Google account as a test user.
3. Create an OAuth client ID of type **Web application**. Add the origin you open the page from (for example `http://localhost:8080`) as an authorised JavaScript origin. The page shows the exact origin in its setup box.
4. In Sun-Dial, open "One-time setup for live sync", paste the client ID and press **Connect Google Calendar**.

The sign-in token lives only in the browser tab and expires after about an hour; press Reconnect to continue. Only the client ID and your calendar on/off choices are saved, in localStorage.

**.ics import (no setup).** In Google Calendar go to Settings › Import & export › Export, unzip the download and press **Import .ics file**. Imported events are saved in this browser. Repeating events are supported for daily, weekly, monthly and yearly rules. Times with a named time zone are read as your local time.
