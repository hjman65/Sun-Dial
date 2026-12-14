# Sun-Dial

A calendar drawn as a solar system. Earth's place on its orbit around the Sun is the date: the ring is split into months and days, and the Moon orbits Earth at its real phase.

The scene is 3D, rendered with three.js loaded from a CDN. Drag empty space to rotate the view and scroll to zoom. Drag along the orbit, or drag Earth, to change the date. **Top down**, **Tilted** and **Follow Earth** switch between views. Earth keeps its 23.4° axial tilt and is lit by the Sun, so the seasons and the Moon's phases show up in the lighting.

Open `index.html` in a browser (it needs an internet connection the first time, to load three.js), or run `node serve.js` and go to http://localhost:8080.

## Connecting Google Calendar

**For visitors:** press **Sign in with Google**, pick your account and allow read-only access. Your events appear on the orbit as coloured dots, and you can turn individual calendars on or off. Nothing else to set up.

Sun-Dial can only read your events, never change them. The sign-in lasts about an hour inside that browser tab; after that, press **Sign in again with Google** (it remembers which account you used).

**Without signing in:** in Google Calendar go to Settings › Import & export › Export, unzip the download and press **Import .ics file**. Imported events are saved in this browser. Repeating events are supported for daily, weekly, monthly and yearly rules. Times with a named time zone are read as your local time.

### Switching on Google sign-in (site owner, once)

Google only lets registered apps ask for calendar access, so whoever hosts Sun-Dial registers it once. After that, visitors never see any of this.

1. Host the page at a fixed https address, for example GitHub Pages (`https://<user>.github.io/Sun-Dial/`). For local testing, run `node serve.js` and use `http://localhost:8080`.
2. In the [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Calendar API**.
3. Set up the OAuth consent screen (External) with the scope `https://www.googleapis.com/auth/calendar.readonly`.
4. Create an OAuth client ID of type **Web application** and add your site's origin (such as `https://<user>.github.io`) as an authorised JavaScript origin.
5. Put the client ID into `GOOGLE_CLIENT_ID` near the top of the script in `index.html` and publish. A browser client ID is public by design; there is no secret to protect.

While the app's consent screen is in **Testing** mode, only the Google accounts you list as test users (up to 100) can sign in. To let anyone sign in, press **Publish app** on the consent screen. Calendar read access is a "sensitive" scope, so until Google verifies the app (a free review of your privacy policy and how the app uses the data), people see an "unverified app" warning they have to click through, and at most 100 people in total can sign in.
