GOLD MICRO HUNTER — Personal Edition v0.1

CONTENTS
- index.html: mobile dashboard and public Deriv tick feed
- manifest.webmanifest: installable PWA metadata
- sw.js: basic offline shell cache

IMPORTANT
This is a UI + public market-data prototype only.
It does NOT authenticate an account, request proposals, buy contracts,
sell contracts, or manage live positions. Trading controls are intentionally
disabled. Do not use it for real-money trading.

TO TEST
1. Host these files on an HTTPS static host (for example, a private GitHub
   Pages site or another HTTPS static host).
2. Open the hosted page in Chrome on Android.
3. Register your own Deriv application and enter its numeric App ID.
4. Tap Connect feed and confirm that live ticks arrive.
5. Use Chrome menu > Add to Home screen / Install app.

The prototype uses Deriv's documented WebSocket v3 public ticks stream:
wss://ws.derivws.com/websockets/v3?app_id=YOUR_APP_ID

No API token is requested or stored. Settings are saved in local browser storage.

NEXT DEVELOPMENT TASK
Validate supported 1HZ75V contract types and quote/proposal parameters against
the current Deriv API schema, then implement authenticated DEMO-only trading
with strict limits and tested exit handling.
