# Check that your install works

> When events arrive, your source’s line on Settings › Setup says "receiving". The page shows what each failure looks like, for every SDK that Sequential accepts.

## Check that events arrive

1. After you install the SDK, use your site or app so that it sends events. On a website, use a normal browser.
2. In Sequential, go to **Settings › Setup**.
3. Under Sources, find the line for your source. A source of another tool gets a line after its first event.

Done when: the line says "receiving" and how long ago. Events are written in batches, so allow up to about a minute.

For a mobile app, see [Mobile apps: Check it works](/docs/mobile#check-it-works).

## In the browser

1. Open the site in a normal browser, then open developer tools → **Network**.
2. Filter by the Sequential API host.

| You see | It means |
|---|---|
| 200 / 204 | Accepted. |
| 401 `unknown_ingest_key` | The key is wrong, revoked, or belongs to another source. A PostHog key only works with PostHog, a replay key only with the recorder, and so on. Or the project is archived, or it was a trial that nobody claimed in time. |
| 403 `Bot traffic not allowed` | The request looked automated: a headless browser, curl, a server-side SDK. Test in a normal browser. To send events from your own server, use the [backend SDK](/docs/backend-sdk). |
| 403 `replay disabled for tenant` | Session replay is switched off for the project. |
| 413 | The request was too large: over 1 MB for most event requests, or over the per-session replay size. |
| 429 with `Retry-After` | The project went over a rate limit: 20,000 events a minute, or the replay upload limit. The Sequential SDK and the recorder wait, then send again. See [Limits](/docs/limits). |
| Blocked, no status | An ad blocker or the page’s Content-Security-Policy stopped it. Try a browser without extensions. For the policy, see the CSP section of the SDK’s page. |

Something else: see [Troubleshooting Sequential](/docs/troubleshooting).

## In a phone app

When Sequential refuses the key, an app with a PostHog SDK often shows no error.

1. Turn on `debug` in the SDK’s settings (in React Native, on `PostHogProvider`), then run the app.
2. Look in the log for `401` or `unknown_ingest_key`. If you find one of them, check the key and the address (`host`).
3. Open the app again and do something in it. Events that were sent with a refused key do not arrive later.

On Android and in React Native, the log can show a warning about a reverse proxy. A refused key causes the same warning.

## Check session replay

A recording can take up to about 7 minutes to show.

`window.__lxReplaySessionId` in the console shows the current recording’s session id. `window.__lxReplayFlush()` sends what is buffered now instead of waiting.

## Things that look broken but are not

| You see | Why |
|---|---|
| No recording of a short visit | Nothing is recorded for a visit shorter than the project’s minimum replay duration (2 s by default; the project’s own value is under Settings › Recording & data). |
| A skipped session | A project’s sampling setting can skip a session on purpose. The default is 100 %. Staging and development projects made before 1 November 2026 started at 10 %. |
| PostHog feature flags evaluate as off | Sequential does not serve flags. |
| Automated tests (Playwright, Cypress, Puppeteer, Selenium) do not show up | Sequential rejects a browser that names itself as automated in its user agent, for example `HeadlessChrome` or `Cypress`. To see a test visit, run the test in a browser that sends a normal user agent. Sequential then counts it like a visit of a person, so use a separate project for tests. posthog-js itself also drops events when it detects automation (`navigator.webdriver`, a HeadlessChrome brand), before anything is sent. |

## Where Sequential shows the first event

Step 3 of the project setup and Settings › Setup show when events arrive.

### What does each screen say, and how often does it check again?

Step 3 of the project setup ("Install Sequential on" your project) waits for the source of the tab you chose, counted from when you opened the step: the Sequential tag on the Ask your coding agent tab. It says "Waiting for an event from" that source, or on the Replay only tab "Waiting for a recording." When requests with the key arrive but no event is stored, it says so. After two minutes with nothing, it shows a link to help and, for most sources, the usual causes. When an event is stored and shows in Sequential, it says "It works" and names the source, for example "Sequential stored an event from the Sequential tag 2 minutes ago." It checks again every 5 seconds while the tab shows, for 30 minutes. Then it says "Stopped checking after 30 minutes." and shows Check again.

On Settings › Setup, Sources has a line for each source. Settings › Project shows the same lines.

| The line says | It means |
|---|---|
| "receiving" and how long ago | The source sent an event in the last 7 days. |
| When the last event came | The source sent no event in the last 7 days. |
| "no events yet" | The source has no events. |
| "requests arrived" and how long ago, then "no events stored yet" | Requests with the key reach Sequential, but it stores no event from them. Only the Sequential line can say so. |

While a source has no events, Settings › Setup checks every 5 seconds, for 5 minutes.
