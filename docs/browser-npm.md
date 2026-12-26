# Install the browser SDK with npm

> Install @usesequential/browser, the Sequential SDK as an npm package, in an app with a build step. One init() call gives you analytics and session replay.

> **At a glance**
>
> - **Works with:** Apps with a build step, for example Vite, webpack, Next.js or SvelteKit, and a build tool that installs npm packages.
> - **You get:** An import instead of a script tag. Same code as the tag; all limits of the [Sequential SDK](/docs/sequential) apply.
> - **Key:** The project's Sequential ingest key (`sq_sequential_…`) and the API URL, from Settings › Setup.
> - **Know this:** On one page, use the package or the script tag, not both.
> - **Know this:** The package gets a fix only in a new version, so keep the package up to date.

## Install

1. Copy the Sequential ingest key (`sq_sequential_…`) and the API URL from the install snippet on **Settings › Setup**.

2. Install the package `@usesequential/browser`.

3. Call `init()` one time, as early as possible, in code that runs in the browser (see [Call init() in a server-rendered app](#call-init-in-a-server-rendered-app)).

   **If the script tag is also on the page**

   If both are on the page, this happens:

   - If the tag already loaded the SDK, `init()` returns that SDK, does not read its options and writes a warning.
   - If the install snippet of the tag ran first, `init()` sends the calls that the snippet kept.

Step 2:

```bash
npm install @usesequential/browser
```

Step 3:

```ts
import { init } from '@usesequential/browser';

const sequential = init({
  key: 'sq_sequential_…',
  api: 'https://api.usesequential.com',
  release: 'web@2.14.1', // optional: your app's build, on every event
});

sequential.identify(user.id, { email: user.email });
sequential.capture('checkout_started', { plan: 'pro' });
```

## Call init() in a server-rendered app

Importing the package does nothing, so it is safe in apps that render on a server. Without a window, `init()` returns an object whose methods do nothing. Call it in code that runs in the browser: in SvelteKit in `onMount`, in Next.js in `useEffect` of a client component.

`init()` returns the SDK. It also sets `window.sequential` to the same object, so code that you wrote for the script tag works.

## Check it works

To check your install, see [Check that your install works](/docs/verify).

If you see a `[sequential]` message, find it in this table:

| Message | Where | What it means | What to do |
|---|---|---|---|
| "[sequential] init() ran before on this page; the first instance is used and these options are not read." | — | One time only. A second `init()` returns the SDK that runs, and writes this warning. | Call `init()` one time. |
| "[sequential] init() needs key (the sq_sequential_ key from Setup) and api (the ingest host); no events will be sent." | — | Key and API URL ("ingest host" in this message) are necessary. Without them, `init()` writes this line. It sends nothing. | Copy both from the install snippet on Settings › Setup. |

For the script tag warning, see [If the script tag is also on the page](#if-the-script-tag-is-also-on-the-page).

## Options

Each option does the same for the SDK as a tag attribute of the [Sequential SDK](/docs/sequential). For a recorder tag on the same page, see [Consent](#consent).

### All options and their tag attributes

| Option | Tag attribute | What it does |
|---|---|---|
| `key` | `data-key` | Necessary. The Sequential ingest key. |
| `api` | `data-api` | Necessary. The API URL. |
| `release` | `data-release` | Your app's build on every event: 1 to 64 printable ASCII characters. |
| `optOut: true` | `data-opt-out` | Every visitor starts opted out. |
| `autocapture: false` | `data-autocapture="false"` | No automatic page views, clicks, form submits, rage clicks or dead clicks. |
| `identityText: false` | `data-identity-text="off"` | Click text that names the signed-in person is no longer withheld. Without this option, that text is withheld. |
| `contextCookieDomain` | `data-context-cookie-domain` | `Domain=` for the context cookie `__sq_ctx`. |
| `cookie` | `data-cookie` | From version 1.1.0. `false` (`"off"`) keeps the anonymous id on the page's host only, not shared with your other subdomains. |
| `cookieDomain` | `data-cookie-domain` | From version 1.1.0. The domain of the visitor cookie (`__sq_id_` and your project's code), such as `shop.com`. |

## Consent

For a site that waits for consent, start every visitor opted out, and call `optIn()` when the visitor agrees:

```js
const sequential = init({ key: 'sq_sequential_…', api: 'https://api.usesequential.com', optOut: true });

// Call this when the visitor agrees, and on each page where they have already agreed.
function startSequential(user) {
  sequential.optIn(); // always first
  if (user && user.id) { // the person who is signed in to your site: use the field that holds their id
    sequential.identify(String(user.id));
    if (user.companyId) sequential.account(user.companyId); // only if you use accounts
  }
}
```

With `data-opt-out` or `optOut: true`, `identify()`, `account()` and `capture()` do nothing before the visitor agrees, and the SDK does not send these calls later. So call `identify()` and `account()` after `optIn()`. Without that, a signed-in visitor who agrees stays anonymous. The same calls again on the next page send nothing new. Call `sequential.reset()` when a person signs out. Without it, the next visitor in that browser counts as that person until `identify()` names somebody else, and stays in that person’s account until `account()` names another one.

- Before opt-in, and while a visitor is opted out, the SDK stores no id, no session value and no cookie on the device. With the option `optOut: true`, it stores nothing.
- The method `optOut()` deletes the ids that the SDK stored. It keeps one key, `__sq_opt`, which holds only the visitor's choice, so the opt-out stays in force on the next pages. `optIn()` deletes it. Use version 1.2.6 or later: with an earlier version, an opt-out can get lost when another open tab has just called `optIn()`.

For the SDK, the option `optOut: true` does the same as the tag attribute `data-opt-out`: see [Consent in the Sequential SDK](/docs/sequential#consent). If the page also loads the recorder with its own script tag (`/rec/recorder.js/…`), remove that tag, because the SDK loads the recorder itself, or add `data-opt-out` to it. Without that, the recorder can record before your visitor agrees, and you can lose recordings of visitors who agree. From version 1.2.3, the package holds a recorder that starts after it. With that version, a recorder that was already running stops within about a second in a visible tab. In a tab that has been in the background for some minutes, it can take about a minute, or longer if the browser pauses the tab. If `optIn()` comes before the recorder has stopped, it goes on, and it also sends what it recorded before your visitor agreed. If the recorder has already stopped, it does not start again on that page.

See [Privacy overview](/docs/privacy-overview) for the full consent steps.

## Methods and types

The methods are the same as with the script tag: `capture`, `identify`, `account`, `register`, `unregister`, `reset`, `optOut`, `optIn`, `captureException` and `flush`. See [Calling it from your code](/docs/sequential).

The package has ES modules and CommonJS, each with types. It has no dependencies. To type your own code, import the types:

```ts
import type { Sequential, InitOptions } from '@usesequential/browser';
```

## FAQ

### How does the package compare with the script tag?

The package sends the same data as the [script tag](/docs/sequential): page views, clicks, form submits, rage clicks and dead clicks, custom events, `identify` and accounts. In Sequential, events from the package and events from the tag look the same. When session replay is on for the project, the package loads the recorder from your API URL, as the tag does. The script tag on the CDN gets each fix of the SDK at once. From version 1.0.3 (18 November 2026), the package also records a click that a script makes only while the person acts, and sends at most 5 `$click` events for one element in one second, as the script tag does. See [Exact rules for rage clicks and dead clicks](/docs/sequential#rage-clicks-and-dead-clicks).

## Next steps

- [Identify your users](/docs/identify-users): tell Sequential who each person is.
- [Send custom events](/docs/custom-events): name the actions that matter in your app.
