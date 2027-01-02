# Sequential SDK (sequential.js)

> One script tag for analytics and session replay, served from Sequential's CDN, with one key. The recommended install for a site with no analytics SDK yet.

> **At a glance**
>
> - **Works with:** A website, single-page apps too. For Google Tag Manager, see [Configure without attributes](#configure-without-attributes).
> - **Key:** The Sequential ingest key (`sq_sequential_…`), in `data-key`. Copy it from Settings › Setup. Only `data-key` and `data-api` are required.
> - **Know this:** Call `sequential.identify(userId)` on load for signed-in users, and `reset()` on sign-out. `capture()` throws on names starting with `$`.
> - **Know this:** For consent, add `data-opt-out` and call `sequential.optIn()` from your consent banner. `optOut()` stops analytics and session replay.

> **Before you switch**
>
> Do not run the Sequential SDK and a vendor SDK, such as PostHog, side by side on a page:
>
> - If both send to Sequential, they are separate sources with separate keys. So page views can count twice, under two identities.
> - If the vendor SDK still sends to the vendor, this does not work with Sequential’s session replay: the recording of a visit is then not in the same session as its events. We tested this with PostHog, not with the SDKs of other vendors.
>
> Use one SDK at a time. Keep the vendor SDK and point it at Sequential ([Install Sequential](/docs/install) has a page for each), or remove it and the recorder on its own (`/rec/recorder.js/…`): see [Replacing a vendor SDK or the recorder on its own](#replacing-a-vendor-sdk-or-the-recorder-on-its-own).
>
> If both are on a page, a visitor’s refusal counts only for the SDK that you tell. So tell both.

## Install

Variants (tabs on the page; each is written out below): New install · Already using Sequential

### New install

Paste it once into your site's `<head>`. In a single-page app, add it once, to the HTML shell (`index.html`, `app.html`, the root layout).

`data-key` is the Sequential ingest key. `data-api` is the API URL.

```html
<!-- Sequential · analytics and session replay -->
<script>
(function(w){if(w.sequential)return;var q=[],s=w.sequential={_q:q},
x=w.__sq_err={e:[]},h=x.h=function(v){if(x.e.length<20&&!o())x.e.push([Date.now(),v])},
o=function(){try{var c=w.localStorage.getItem('__sq_opt');if(c=='1'||c=='2')return 1}catch(e){}if(w.__lxReplayOptedOut)return 1;try{if(w.document.querySelector('script[data-opt-out]'))return 1}catch(e){}for(var i=q.length;i--;){if(q[i][0]=='optIn')return 0;if(q[i][0]=='optOut')return 1}return 0},
m=['capture','identify','account','register','unregister','reset','optOut','optIn','captureException'];
for(var i=0;i<m.length;i++)(function(n){s[n]=function(){q.push([n,arguments])}})(m[i]);
if(w.addEventListener){w.addEventListener('error',h);w.addEventListener('unhandledrejection',h)}
s.flush=function(){q.push(['flush',arguments]);return typeof Promise=='function'?Promise.resolve():{then:function(f){if(f)f()}}}})(window);
</script>
<!-- Optional: add data-release="<your app version>" to the tag below to put the build on every event. -->
<script async src="https://cdn.usesequential.com/sdk/sequential/v1/sequential.min.js"
        data-key="YOUR_SEQUENTIAL_INGEST_KEY"
        data-api="https://api.usesequential.com"></script>
```

One tag for analytics and session replay, served from Sequential's CDN — no third-party origin in your page, and no second key to find. Nothing else to change. For Google Tag Manager, see [A Custom HTML tag in Google Tag Manager](#a-custom-html-tag-in-google-tag-manager).

### Already using Sequential

Only two values ever change: the Sequential ingest key and the API URL. Both are attributes on the script tag — there is no init call to edit, and no second tag for replay.

```html
data-key="YOUR_SEQUENTIAL_INGEST_KEY"
data-api="https://api.usesequential.com"
```

Keep both parts: the small inline script and the tag. The inline script defines `window.sequential` straight away and queues calls until the SDK arrives. So `sequential.capture(…)` in a click handler or route effect works on a cold page, and does not throw if an ad blocker stops the SDK loading.

Then [check that it works](#check-it-works) in a normal browser.

### All script tag attributes

| Attribute | Required | What it does |
|---|---|---|
| `data-key` | Yes | The Sequential ingest key. |
| `data-api` | Yes | Sequential’s API URL. It is not worked out from the script’s own address, because the script comes from the CDN. |
| `data-opt-out` | No | Starts every person opted out, for sites that wait for consent. See [Consent](#consent). |
| `data-autocapture="false"` | No | Turns off automatic page views, clicks, form submits, rage clicks and dead clicks. Calls you make still work. |
| `data-release` | No | Names your app’s build, for example `data-release="2.14.1"` or a commit SHA. Sequential puts it on every event as the release, and [release verification](/docs/findings) uses it to tell sessions before a fix from sessions after it. |
| `data-context-cookie-domain` | No | Sets the domain of the context cookie, for a backend on a different subdomain. For example, with pages on `www.shop.com` and an API on `api.shop.com`, write `data-context-cookie-domain="shop.com"`. |
| `data-identity-text="off"` | No | Turns off the default for account UI and the signed-in person. See [What leaves the page](#what-leaves-the-page). |

`data-release` must be 1 to 64 printable ASCII characters. The SDK also refuses the placeholder words that an empty build variable can give. For any other value, the SDK sends events without a release and writes one error to the browser console. `sequential.register({ $release: '2.14.1' })` also works, and it wins over the attribute.

The value of `data-context-cookie-domain` can have only letters, digits, `.` and `-`. For any other value, the SDK keeps the cookie on the page’s host and writes one error to the browser console. See [When does the SDK write the context cookie?](#when-does-the-sdk-write-the-context-cookie).

### For coding agents

If the person has no Sequential key yet, create a trial for them. Do not leave a placeholder key in the code. Send one call: `POST https://api.usesequential.com/api/agent/provision` with the JSON body `{"owner_email": "<the person's email>", "platform": "web"}`. Ask the person for their email if you do not have it. The answer has the key and the snippet. Until the person claims the trial, it accepts events only from `localhost` and other local addresses, and keeps up to 100 sessions. Sequential sends the person an email with a claim link. Tell the person to claim the trial within 72 hours. If nobody claims it, Sequential erases it. See [Let your agent set up a trial](/docs/agent-trial).

## Check it works

1. (Web) Load a page of the site in a normal browser.

2. Open the network panel.

3. Look for requests to the API URL (`data-api`) that answer 2xx.

Done when: In Sequential, step 3 of the project setup says "It works" once what your source sent shows in Sequential. Then your source's line on Settings › Setup says "receiving". The first event can take up to about a minute to appear.

### If it does not work

| Symptom | Cause | Fix |
|---|---|---|
| A request answers 401 | The key is wrong, or belongs to another source. Every key works with one SDK only. | Copy the key again from Settings › Setup. |
| A request answers 403 | The request looked like a bot. Headless and automated browsers are rejected as bots. | Load the page in a normal browser, not a headless or automated one. |
| A request answers 403 `origin_not_allowed` | Your project has a list of allowed origins, and the website is not on it. | See [Troubleshooting: No events arrive](/docs/troubleshooting#no-events-arrive). |

More checks: [Check that your install works](/docs/verify).

## Content-Security-Policy

Only if the site sets a Content-Security-Policy. Add these origins to the directives it already has; do not replace them.

```text
script-src https://api.usesequential.com https://cdn.usesequential.com
connect-src https://api.usesequential.com
```

## Configure without attributes

Google Tag Manager has two paths. If your page must call the SDK before it loads, use the install snippet or the Custom HTML tag.

| Path | Calls before the SDK loads |
|---|---|
| Custom HTML tag | The inline script queues calls until the SDK loads, as in the install snippet. So on this path, `sequential.capture(…)` works on a cold page. |
| Tag template | No queue: `window.sequential` exists only after the SDK has loaded. Guard each call, for example `if (window.sequential) window.sequential.capture('signup_started')`. |

A loader that cannot set `data-*` attributes, such as a Google Tag Manager tag template, can give the SDK its settings in `window.sequentialConfig`. This path has no `data-opt-out`, so load the SDK only after consent. Use the install snippet or a loader, not both on one page.

Variants (tabs on the page; each is written out below): A Custom HTML tag in Google Tag Manager · Tag template for Google Tag Manager

### A Custom HTML tag in Google Tag Manager

> **The install snippet does not work in a Custom HTML tag**
>
> Google Tag Manager’s Custom HTML tag passes the script on without its `data-*` attributes (with Support document.write off, the default). The SDK then writes `[sequential] the script tag has no data-key — no events will be sent.` So do not put the install snippet in a Custom HTML tag as it is.

Paste this code into the tag. It sets `window.sequentialConfig` with your key and API URL, then runs the inline script of the install snippet, then loads the SDK with a tag that has no `data-*` attributes.

```html
<script>
window.sequentialConfig = { key: 'YOUR_SEQUENTIAL_INGEST_KEY', api: 'https://api.usesequential.com' };
(function(w){if(w.sequential)return;var q=[],s=w.sequential={_q:q},
x=w.__sq_err={e:[]},h=x.h=function(v){if(x.e.length<20&&!o())x.e.push([Date.now(),v])},
o=function(){try{var c=w.localStorage.getItem('__sq_opt');if(c=='1'||c=='2')return 1}catch(e){}if(w.__lxReplayOptedOut)return 1;try{if(w.document.querySelector('script[data-opt-out]'))return 1}catch(e){}for(var i=q.length;i--;){if(q[i][0]=='optIn')return 0;if(q[i][0]=='optOut')return 1}return 0},
m=['capture','identify','account','register','unregister','reset','optOut','optIn','captureException'];
for(var i=0;i<m.length;i++)(function(n){s[n]=function(){q.push([n,arguments])}})(m[i]);
if(w.addEventListener){w.addEventListener('error',h);w.addEventListener('unhandledrejection',h)}
s.flush=function(){q.push(['flush',arguments]);return typeof Promise=='function'?Promise.resolve():{then:function(f){if(f)f()}}}})(window);
</script>
<script async src="https://cdn.usesequential.com/sdk/sequential/v1/sequential.min.js"></script>
```

Fire the tag once per page, on every page. A Custom HTML tag gives the SDK its settings in `window.sequentialConfig`, and that has no `data-opt-out`. So the SDK cannot wait for consent by itself: enforce consent in Google Tag Manager, and fire the tag only after the visitor agrees. See [Fire the tag only after consent](https://github.com/usesequential/examples/tree/main/google-tag-manager#fire-the-tag-only-after-consent).

### Tag template for Google Tag Manager

Sequential’s template is in Google’s Community Template Gallery as "Sequential - analytics and session replay". To add it, in Google Tag Manager click **Templates**, then **Search Gallery** in the **Tag Templates** section, and search for Sequential. Click the template, then **Add to workspace**, and **Add** after you review its permissions. You can also import it by hand from [usesequential/gtm-template](https://github.com/usesequential/gtm-template). Its README lists the fields, the import steps and consent.

The template:

- checks the key and the API URL. If one is wrong, it does not load the SDK.
- loads the SDK only when `analytics_storage` consent is granted, if your site uses Google consent mode. A consent type that your site never sets counts as granted.
- does not load the SDK again when the SDK is already on the page. Set the tag to fire once per page.

#### Messages from the tag template

In the preview and debug mode of Google Tag Manager, the template writes one of these lines when it does not load the SDK:

| Message | Where | What it means | What to do |
|---|---|---|---|
| "Sequential: the project key must be sq_sequential_ followed by 1 to 64 letters or digits. The SDK is not loaded." | Google Tag Manager preview and debug mode | The key is wrong. The template does not load the SDK. | Copy the key from Settings › Setup. |
| "Sequential: the API host must be an https:// origin with no path, such as https://api.usesequential.com. The SDK is not loaded." | Google Tag Manager preview and debug mode | The API URL is wrong. The template does not load the SDK. | — |
| "Sequential: analytics_storage consent is not granted. The SDK is not loaded." | Google Tag Manager preview and debug mode | Your site uses Google consent mode, and `analytics_storage` consent is not granted. | — |
| "Sequential: the SDK is already on this page. The tag does not load it again." | Google Tag Manager preview and debug mode | The SDK is already on the page. | Set the tag to fire once per page. |

For the console lines of the SDK itself, see [Troubleshooting](/docs/troubleshooting#console-lines-about-the-sdk-settings).

### Rules for window.sequentialConfig

Set it before the SDK loads:

```js
window.sequentialConfig = { key: 'sq_sequential_…', api: 'https://api.usesequential.com', release: '2.14.1' };
```

- The SDK reads it once, when it loads, and only when its own script tag has no `data-key`. A tag with `data-key` always wins.
- It must be an own property of `window` that holds a plain object. Google Tag Manager’s `setInWindow` gives one.
- The SDK reads only `key`, `api` and `release`. For any other name, it writes a warning to the console. `data-opt-out`, `data-autocapture` and `data-context-cookie-domain` have no config property yet.
- `key` must be `sq_sequential_` and 1 to 64 letters or digits. If the key is missing or has another form, the SDK does not use the config. It then looks for a script tag with `data-key` on the page.
- `api` is required. It must be an `https://` origin, such as `https://api.usesequential.com`. A port is allowed, and the SDK drops slashes at the end. A path, a query, a fragment, user information or `http:` is refused, and then the SDK sends nothing.
- `release` works like `data-release`. To add a release, add `release` to `window.sequentialConfig`.
- Without the install snippet's inline script, as with the tag template, there is no queue: `window.sequential` exists only after the SDK has loaded.
- For consent, decide in the loader when the SDK loads. In Google Tag Manager, use the tag’s trigger or its consent settings. This path has no `data-opt-out`, so load the SDK only after consent. A stored opt-out (`__sq_opt`), `sequential.optOut()` and `sequential.optIn()` work the same as with the tag.
- If the HTML of your site also has the install snippet, remove one of the two.

## Replacing a vendor SDK or the recorder on its own

This tag replaces both. When moving an app over:

1. Remove the vendor SDK (its loader or package and its init call) and the recorder on its own (any `/rec/recorder.js/…` tag).

   Result: The Sequential SDK starts the recorder itself.

2. Change the vendor calls the app makes to the Sequential equivalents in [Calling it from your code](#calling-it-from-your-code). The method names are close on purpose: `posthog.capture` becomes `sequential.capture`.

3. Call `sequential.identify(userId)` on load for signed-in users. The SDK starts with a new anonymous id, so without it every known person shows up as new.

## Calling it from your code

| Method | What it does |
|---|---|
| `sequential.capture(name, props)` | Records an event. Names starting with `$` are reserved for Sequential’s own events, and `capture()` throws on them, so pick a plain name (`checkout_started`, not `$checkout`). |
| `sequential.identify(userId, props)` | Call it on load for signed-in users. It marks the person as identified. The previous anonymous id travels with it as `$anon_distinct_id`. Sequential does not change the events stored before `identify`, but People, funnels, flows, retention and the user counts on Events count them under the identified person. See [Identify your users](/docs/identify-users#what-happens-to-events-from-before-identify). |
| `sequential.register(props)`, `sequential.unregister(name)` | Add or remove properties that ride on every later event. To put your app’s release on every event, add `data-release` to the tag, or call `sequential.register({ $release: '2.14.1' })` on each page load. [Release verification](/docs/findings) uses it. |
| `sequential.account(id, traits)` | Sets the account, such as a company or a workspace, that the person acts for. After the call, every event carries the account id. Accounts lists the account. FAQ: [ids and traits](#what-ids-and-traits-does-sequential-account-accept), [calls before the script loads](#why-does-sequential-account-fail-before-the-script-loads). |
| `sequential.reset()` | Starts a new anonymous id and forgets the account. It also removes the properties that you added with `register()`, so call `register()` again after it. Call `reset()` on sign-out. |
| `sequential.captureException(error, props)` | Records an error. Uncaught errors are not captured automatically, so call it where your app handles errors. |
| `sequential.flush()` | Tries to send what is queued now, and returns a promise. The promise resolves also when the events did not arrive, so it does not prove that Sequential has them. |
| `sequential.optOut()`, `sequential.optIn()` | See [Consent](#consent). |

For an app with a build step, the same SDK is also an npm package with types: see [Install the browser SDK with npm](/docs/browser-npm). With the script tag, in a TypeScript app, read it through `window` with a narrow local type rather than adding a global declaration file.

## Page views

The SDK records a `$pageview` when the page loads. In a single-page app, it records one more each time the page changes: after `history.pushState`, after `history.replaceState`, and after the browser’s back and forward buttons (`popstate`).

The page is the path and the query string. One exception, from 22 October 2026: a `replaceState` that changes only the query string, and keeps the path and the hash route, is not a page view. See [Why did page-view counts go down in October 2026?](#why-did-page-view-counts-go-down-in-october-2026)

### How the SDK records page views in detail

- A different query, for example `?plan=team`, is a different page. A player that writes `?t=` every few seconds, or a list that writes `?sort=` in place, stays on one page. A `pushState` that changes only the query is still a page view.
- The fragment is part of the page only for a hash route, one that starts with `#/` or `#!/`. So `#/a` to `#/b` is a new page. Any other fragment, for example `#features`, is a place on the same page, and it records no page view.
- The SDK compares the page only with the last page that it recorded. If the page did not change, for example when a router calls `replaceState` for its own state, the SDK records no page view. A return to an earlier page records a page view again.
- When the browser shows a page again from its back/forward cache, the SDK records no page view.
- From 9 October 2026, `$current_url` keeps a hash route, up to its first `?`, `&` or a second `#`. The SDK redacts it with the rest of the address, and drops a route of more than 512 characters. It drops every other fragment. Before that date, `$current_url` had no fragment, so the page views of two hash routes had the same URL.

Each `$pageview` has `$nav`, which tells how the page was reached:

| `$nav` | How the page was reached |
|---|---|
| `load` | The first page view of a page load. |
| `push` | `history.pushState`, in every browser. With the Navigation API, also a link to a hash route or a change to `location.hash`. |
| `replace` | `history.replaceState`, in every browser, for example a redirect in your router. With the Navigation API, also a navigation of the replace type. |
| `pop` | With the Navigation API, the Back or Forward button, `history.go`, or a move back or forward across hash routes. |
| `unknown` | Every page view from `popstate` in a browser without the Navigation API. The SDK does not guess. |

The `load` page view also has `$load_type`: `navigate`, `reload`, `back_forward`, `prerender` or `unknown`.

From 16 December 2026, in the snippet from the CDN, and from version 1.2.1 of `@usesequential/browser`, the page view that a move back or forward through the browser's history makes also has `$nav_dir` in Chromium-based browsers, which Sequential recognises by two features, not by the user agent: `back` or `forward`, or empty when the browser does not say which. With a direction, it also has `$nav_user`: `true` when the person used the browser's Back or Forward, and `false` when the page's own script moved through the history, for example `history.back()`. This page view is `pop`, also when your router answers the move with `replaceState`; when the router answers it with `pushState`, it is `push`, with the same `$nav_dir` and `$nav_user`. Every other page view, and every page view in Safari, in any browser on iOS or in Firefox, has neither. Version 1.2.0 of the snippet, served from 14 December 2026, 20:48 UTC, until 1.2.1 replaced it on 16 December 2026 at about 10:00 UTC, also sent them in other browsers that have the Navigation API, among them Safari and the browsers on iOS, where they could be wrong. 1.2.1 was also served for about 30 minutes on 15 December 2026, from about 20:55 to 21:25 UTC. Pages that had already loaded a version kept sending what it sends until they were reloaded. Each event's `$lib_version` says which version sent it.

## Rage clicks and dead clicks

The SDK also finds clicks that get no response, and sends them as `$rageclick` and `$deadclick` events. Sequential stores them as rage clicks and dead clicks, the same as these events from other SDKs, and [Cases](/docs/findings) use them. `data-autocapture="false"` turns off both.

### Exact rules for rage clicks and dead clicks

| Event | What it is |
|---|---|
| Rage click (`$rageclick`) | A burst is a rage click when 3 of its clicks come within 1 second. A burst is a series of clicks near the first click (30 pixels or less), each less than 1 second after the click before it. To exclude an element and everything in it, add `data-sq-no-rage` to it. |
| Dead click (`$deadclick`) | A click after which nothing happens for 2.5 seconds: no change to the page, no new URL, no scroll, no text selection, and no focus that moves to a different element. Only a click on a link, a button, a submit input, an element with `role="button"` or an element with `data-sq` counts. |

Rage clicks:

- The SDK sends one event for each burst, 1 second after its last click. The event has the number of clicks (`$click_count`) and the time of the first click.
- If the page responds during the burst, the SDK sends no event. A response is a change to the page, a new URL, a scroll, a text selection, or focus that moves to a different element. A change to the attributes of the clicked element is a response only when it changes a state attribute: `aria-checked`, `aria-pressed`, `aria-expanded`, `aria-selected`, `open`, `checked` or `value`. So a triple click that selects text is not a rage click, and a switch that changes its state when it is clicked is not a rage click. A switch that does not change is.
- If the person leaves the page during a burst, the SDK sends the burst immediately.
- These clicks are not counted: clicks in inputs that are not buttons (for example text, number, range and checkbox inputs), in `select` and `textarea` elements, and in editable areas.
- Clicks on a disabled button count.

Dead clicks:

- The event has the wait (`$wait_ms`, 2500) and the time of the click.
- From 5 November 2026, in the snippet from the CDN, and from version 1.0.3 of `@usesequential/browser` (18 November 2026), a dead click on an element that was already selected when it was clicked also has `$el_state: "selected"`. Already selected means: `aria-pressed`, `aria-checked` or `aria-selected` is `true`, `aria-current` is set and is not `false`, or a class word ends in `active`, `selected`, `checked`, `current` or `on`, for example `is-active` but not `not-active`. The SDK sends only the word `selected`, never the class. It never sends it for an element in `data-sq-private`. Rage clicks and other clicks do not change.
- These clicks are not counted: links with `download`, links that open a new tab (`target="_blank"`), `mailto:`, `tel:` and `sms:` links, clicks on or in a `label`, inputs that are not buttons, and clicks while the tab is hidden.
- A new click stops the wait for the click before it, and that click sends no event. If the person leaves the page during the wait, the SDK sends no dead click.
- A click on a disabled button counts.

From 31 December 2026, in the snippet from the CDN, and from version 1.2.8 of `@usesequential/browser` (31 December 2026), a change of person or account counts as a response to the clicks before it. So when your site calls `identify()` with another person's id, `reset()`, or `account()` with another id, the SDK sends no rage click or dead click for the clicks that it is still watching. It still sends the clicks themselves (`$click`).

For both: the SDK counts only clicks with the main mouse button and no modifier key (Ctrl, Cmd, Shift or Alt). Both need `MutationObserver` in the browser. Without it, the SDK sends neither.

Clicks that a script makes (`el.click()` or `dispatchEvent`): from 23 November 2026, in the snippet from the CDN, and from version 1.0.6 of `@usesequential/browser` (24 November 2026), the SDK records such a click only when it forwards the person's own tap, pointer release or key press: on the element that the person touched or on an element that contains it, within 1 second, and once for each press. The SDK notes the press before the handlers on the page's elements run. So a key or tap handler that clicks an element with `role="button"` at once is recorded. When the person's own click comes first, it uses the press, and a script's click after it is not recorded. A tap that a library such as FastClick forwards from a `<label>` to its form control sends no click. A script that clicks on a timer, or in a loop while the person scrolls, is not recorded: no `$click` and no dead click. Before, from 18 November 2026 (versions 1.0.4 and 1.0.5), the SDK recorded any click that a script made while the page had user activation or for 1 second after the person's last tap, so a loop on the page could send many clicks while the person scrolled. The SDK also sends at most 5 `$click` events for one element in one second. Sequential knows the element by its selector. This limit does not apply to rage clicks and dead clicks.

The Rage clicks signal of the default [rubric](/docs/rubric) also works with this SDK: the judge reads repeated clicks in the session’s events. The replay player also marks the rage clicks and dead clicks that it finds in the recording.

## Consent

For a site that waits for consent, add `data-opt-out` to the tag: every person starts opted out, until your consent banner calls `sequential.optIn()`. The attribute is a default, not a stored choice. Because of the inline script, both calls work before the SDK has loaded.

```js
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

With the SDK, you do not need the recorder tag (`/rec/recorder.js/…`): the SDK loads the recorder itself when Record sessions is on and the project has a live replay key, and with `data-opt-out` only after `sequential.optIn()`. If a page has both tags and uses `data-opt-out`, put the SDK tag first, and add `data-opt-out` to the recorder tag too. Then the recorder waits for `sequential.optIn()`, whatever the order of the tags and however late the SDK tag loads. Without the SDK, `(window.sequentialReplay = window.sequentialReplay || []).push('optIn')` releases the recorder tag’s `data-opt-out`: see [With PostHog, Mixpanel, Amplitude or Pendo](/docs/privacy-overview#with-posthog-mixpanel-amplitude-or-pendo).

`sequential.optOut()` stops analytics and session replay. Before opt-in, and while a person is opted out, the SDK stores no id and no session value: no anonymous id, no session id and no cookie.

Load the SDK only once per page. When a page loads it twice, for example with the script tag and the npm package, `optOut()` on one copy may not stop the other: it can go on sending until the next page load.

For the context cookie (`__sq_ctx`), see [When does the SDK write the context cookie?](#when-does-the-sdk-write-the-context-cookie).

When you need consent, the keys that the SDK stores, and an example for a consent platform: see [Privacy overview](/docs/privacy-overview#consent).

### What the SDK stores before and after consent

`sequential.optOut()` deletes the ids that the SDK stored in the browser, and keeps one key, `__sq_opt` in `localStorage`, so that the opt-out stays in force across reloads. This key stores only the person’s choice: no id and no time. `sequential.optIn()` deletes it.

Before opt-in, and while a person is opted out, the SDK keeps its ids in memory, and stores them when `optIn()` is called. With `data-opt-out`, the SDK stores nothing at all, because your page states the choice on each load. After `optOut()`, `__sq_opt` is the only key.

If the recorder has started, `optOut()` stops it for the rest of that page load, and `optIn()` does not start it again. Recording can start again on the next page load.

## What leaves the page

| What | What the SDK does |
|---|---|
| Page URLs, in the browser | Before sending, the SDK drops the `#fragment` and any `user:pass@` credentials, redacts values that look like JWTs, `Bearer` / `Basic` credentials, emails or card numbers, and caps the URL at 512 characters. Other query values, such as an opaque `token=abc123`, are sent as they are. |
| Page URLs, at Sequential | Before anything is stored, Sequential replaces an email address, a JWT, a credential or a card number with `[redacted]`, and a secret with `[token]`. From 18 November 2026, other query values are kept, unless the project turns on **Remove query values**: then every query value is replaced with `[redacted]` unless it is a marketing-attribution parameter (`utm_*`, `gclid`, `fbclid` and similar). The same rule applies to every source; see [What Sequential keeps from page URLs](/docs/url-policy). So do not treat URLs as a place where secrets are safe from Sequential: some reach its servers, and are only discarded there. |
| Clicks and form submits | Autocapture records clicks on interactive elements and form submits, never what anyone types. Click text is redacted with the same rules as replay DevTools, which catch JWTs, `Bearer` / `Basic` credentials, emails in their usual form and card numbers. A JWT written straight after a letter, digit, `_` or `-` can slip through. |
| SDK name and version | From 14 December 2026, in the snippet from the CDN, and from version 1.1.1 of `@usesequential/browser`, each request that sends events carries the SDK's name and version, such as `sequential-js` and `1.1.1`. Sequential stores them on each of those events as `$lib` and `$lib_version`, the keys PostHog's SDKs use, so that it can tell which versions are in use. They depend only on the version of the SDK, never on the visitor. An older copy sends neither. If page code sets `$lib` or `$lib_version` on an event, Sequential drops it. |
| Element ids | From 19 November 2026, in the snippet from the CDN, and from version 1.0.4 of `@usesequential/browser`, the SDK sends an element id only when it has only letters, digits, `_` and `-`, and at most 128 characters. This applies to `$el_id`, to the `form` of a form submit, and to the ids in each selector. The SDK does not send other ids, for example an id with a space, a dot or a `:`, such as the `:r1:` ids that React makes. The selector then continues past that element. An id such as `order-48213` or `jane-doe` has only the allowed characters, so the SDK sends it. Do not put names or other personal data in ids, or mark the element `data-sq-private`. From 18 November 2026, Sequential also applies this rule to clicks from older copies of the SDK: it replaces such an id at the start of a selector with `#…`, and removes it from `$el_id` and `form`. Because the selector of such an element changes, a rage-click or dead-click case on it can start again once, as a new case. |
| On-screen messages | Off for a project until Sequential turns it on for that project. From 19 November 2026, in the snippet from the CDN, and from version 1.0.4 of `@usesequential/browser`, when the page shows an alert, a status message or an error next to a field, the SDK sends a `$ui_message` event. From 25 December 2026, in the snippet from the CDN, and from version 1.2.5 of `@usesequential/browser`, it also sends one for a refused input: when a person presses the submit button or Enter and the browser stops the form because of a field, and when, in the 3 seconds after a click, Enter or a form submit, the page marks a field as invalid without a message or a short refusal appears near a field. A field that the page marks later, for example while the person is still typing, gives no event. The SDK does not look at a masked field. Several fields that are refused at once give one event, and a new attempt can give a new one. Do not read the number as an exact count of refusals. The SDK matches the text in the browser against a fixed list of kinds, such as `already_exists` or `payment`, and sends only the kind (`$msg_class`), the type of message (`$msg_kind`), the tone, the length (`short`, `medium` or `long`), what came just before it (`click`, `submit`, `load` or `route`) and a selector of the place near it. It never sends the text. At most 10 for each page view and 30 a minute. |
| Marked elements | Anything inside an element marked `data-sq-mask` contributes no text. `data-sq-private` on an element or an ancestor goes further: the click is still recorded, but with no text, no `data-*` values and no element id, and its selector has no ids. |
| Account UI and the signed-in person | From 10 October 2026, the SDK also leaves out a click's text and `data-*` values by default when the element or one of its 3 nearest ancestors is account UI, or when the text names the signed-in person. To turn this off, add `data-identity-text="off"` to the script tag. See [Which elements count as account UI?](#which-elements-count-as-account-ui) |
| Before the settings load | Autocapture waits until the project’s settings have loaded and stays off if it cannot load them, so nothing is captured before the redaction rules arrive. |
| Blocked storage | Where the browser blocks both storage and cookies, for example in some private windows, the SDK cannot keep its ids across page loads. Each page load then counts as a new person until your app identifies them, and those events carry `$ephemeral_id: true`. |
| The context cookie | While the SDK records, it writes the first-party cookie `__sq_ctx` on your domain. It holds the person’s id (the anonymous id, or the user id after a reload of an identified person) and the session id, so that your own backend can put its events in the same session with the [backend SDK](/docs/backend-sdk). It is an analytics cookie, so list it with your analytics cookies. See [When does the SDK write the context cookie?](#when-does-the-sdk-write-the-context-cookie) |
| The visitor cookie | The SDK keeps the visitor's anonymous id in a first-party cookie named `__sq_id_` and a code for your project, on your site's own domain, so that your subdomains share one visitor. It is an analytics cookie, so list it with your analytics cookies. See [The visitor cookie](#the-visitor-cookie). |

## What is supported

| Support | Capabilities |
|---|---|
| Yes | Custom events; Page / screen views; Autocaptured clicks & forms; Identify (user id); Groups / accounts; Session replay; DevTools: errors, console, network, performance |
| Partial | User properties; Errors; Server-side SDKs |
| No | Feature flags, surveys, experiments |

### Full support table

What Sequential does with Sequential SDK traffic:

| Capability | Support | Notes |
|---|---|---|
| Custom events | Yes | `sequential.capture(name, props)`; properties are kept. Names starting with `$` are reserved for Sequential’s own events: `capture()` throws on them. |
| Page / screen views | Yes | `$pageview` on load, and on SPA navigation (`pushState`, `replaceState`, `popstate`) only when the page changes. An in-page `#anchor` is not a new page; a `#/` or `#!/` hash route is. From 22 October 2026, a `replaceState` that changes only the query is not a new page. |
| Autocaptured clicks & forms | Yes | Clicks on interactive elements and form submits; never input values. Rage clicks and dead clicks too. Click text is redacted, not only truncated, and anything inside `data-sq-mask` contributes no text or `data-*` values. Autocapture waits for the project’s config and stays off if it cannot load it. |
| Identify (user id) | Yes | `sequential.identify(id)`. The previous anonymous id is sent as `$anon_distinct_id`, and Sequential counts the events from before `identify` under the identified user. |
| User properties | Partial | `register()` properties go on every later event, but Sequential does not store them as user properties. |
| Groups / accounts | Yes | `sequential.account(id, traits)`: the account id on every later event, and its traits in an `$account` event. |
| Errors | Partial | `sequential.captureException(err)` is stored as an error. Uncaught errors and unhandled rejections are not captured, so call `captureException` where you handle them. |
| Session replay | Yes | The same tag records sessions. The SDK starts Sequential’s recorder itself, with the replay key from the project’s config, so there is no second tag and no second key. Masking comes from the project’s recording settings. |
| DevTools: errors, console, network, performance | Yes | Captured by the recorder the SDK starts, on the same terms as every other source, subject to the project’s DevTools settings. |
| Feature flags, surveys, experiments | No | None, deliberately: flags, surveys and experiments need server-side products Sequential does not have, which is also why the SDK is a fraction of a vendor SDK’s size. |
| Server-side SDKs | Partial | With the backend SDK for Node (`@usesequential/node`) and a server key: your server’s events and errors, on the same person as browser events and in the browser session. Node only, and a server event cannot identify a person. On the browser route, server-side user agents are rejected as bots (403). |

Session replay is part of this tag. What is recorded and masked is set per project (Settings › Recording & data), and replay only runs if it is enabled there. See [Session replay](/docs/session-replay) for those settings.

## FAQ

### What ids and traits does `sequential.account()` accept?

The id is a string or a number of 1 to 200 characters. The SDK ignores any other id and writes an error to the console. The traits are flat text, number or true/false values: up to 50 names of up to 100 characters, and values of up to 1,000 characters. The SDK drops other traits. It sends the traits in an `$account` event only when the account or the traits change.

### Why does `sequential.account()` fail before the script loads?

A snippet that you copied before 9 October 2026 has no `account` in its stub. With that snippet, a call of `sequential.account()` before the script loads fails. Copy the snippet again from Setup, or call `account()` after the script loads.

### What happens when Sequential refuses events?

- If your project has a list of allowed origins and the website is not on it, Sequential refuses the events with 403 `origin_not_allowed`. The SDK then stops sending for the rest of that page load and writes one warning to the console: "[sequential] Events refused: this website is not on the project's allowed websites (origin_not_allowed). This page sends no more events." The next page load tries again.
- If the project sends more than 20,000 events a minute, Sequential refuses the batch with 429. The SDK waits for the time that Sequential gives (1 to 300 seconds), and keeps the refused batch and new events, at most 100. Then it sends them again, once. See [Limits](/docs/limits).

### What happens while a visitor has no connection?

- Events wait in the page’s memory. The SDK tries to send them 3 times within a few seconds. Then it drops them.
- The recorder keeps the 5 newest uploads that failed. That covers about 50 seconds on a calm page, and less on a busy one. After a longer time, the recording has a gap.
- What still waits when the visitor closes the page can be lost.

### Why did page-view counts go down in October 2026?

From 9 October 2026: before this date, the SDK recorded a page view after every `pushState`, `replaceState` and `popstate`, also when the page did not change. Thus many single-page apps got duplicate page views. From this date, page-view counts on those sites go down. Funnels and flows with page-view steps change too: repeated steps on the same page go away, and the conversion between page steps can go up. The judge also sees fewer repeated page views. Sequential does not change older events, so a chart that spans this date shows a step down on it.

From 22 October 2026: a `replaceState` that changes only the query string is no longer a page view. On a site that rewrites its query in place, for example a video or replay position, filters or sorting, page-view counts go down from this date. If your app moves between steps by replacing only the query (a wizard at `?step=2` written with `replaceState`), those steps are no longer page views: use `pushState`, or send your own event for each step. Older events do not change.

### Which elements count as account UI?

Account UI has one of these words in its class, id or `data-testid`: `avatar`, `account` or `user-menu` (also `usermenu` or `user_menu`), or an account-menu name with `profile`: `profile-menu`, `profile-dropdown`, `profile-button`, `profile-avatar`, `my-profile` or `user-profile`, with `-` or `_`.

- A word must stand alone, in any letter case: next to it there can be only the start or end, an underscore, or a character that is not a letter or a digit, such as `-`, a space or `/`. So `account_switcher` and `user-menu/trigger` match, and `accountsTable` and `account2` do not.
- Or its `aria-label`, in any letter case, names an account menu: it is exactly "Account", "User" or "Profile"; or it has "my account", "your account", "my profile", "your profile", "open account" or "open profile"; or it has "user", "account" or "profile" before "menu", "dropdown" or "options", with only the word "navigation" between them, such as "User menu", "Open account menu" or "User navigation menu". "Contact and social profiles" and "User guide" do not match.
- From 26 October 2026, `profile` alone, as in `profile-blog`, does not make an element account UI.

The signed-in person is an email, or a word of 3 or more letters of a name, that your app gave to `identify()`: the id, or traits such as `email`, `name` or `first_name`. The SDK keeps these words in memory only. If the selector names the person, it has no ids.

### What do `$el_label` and `$el_href` hold?

From 26 October 2026, a click also carries `$el_label`, the `aria-label` of the element, and `$el_href`, where the closest link around the click goes.

- The label follows the rules of the click text: Sequential redacts it and keeps up to 128 characters.
- For a link on the same site, `$el_href` is the address with no query, `#fragment` or user name. For a link to another site, it is only the origin of that site, such as `https://www.linkedin.com`. For a link that is not `http(s)`, such as an email or phone link, it is only the type, such as `mailto:`.
- The SDK leaves out both fields together under `data-sq-mask` or `data-sq-private`. Unless the script tag has `data-identity-text="off"`, it also leaves them out in account UI, and when the text, the label or the link names the signed-in person, as for the click text.
- When Sequential stores `$el_href`, from 18 November 2026, it keeps the full path of a link on the same site, under every masking preset. An email address, a JWT or a card number in the path becomes `[redacted]`, and a secret becomes `[token]`. Before 18 November 2026, a project with Strict masking kept only the origin of each link, and other projects masked id-like parts.

### When does the SDK write the context cookie?

The SDK writes the context cookie (`__sq_ctx`) only after the project’s settings have loaded, and never while the person is opted out. `optOut()` clears it. `reset()` clears it and writes the new anonymous id and session. `optIn()` writes it again. It lasts 30 minutes, and the SDK writes it again while the session continues. It has `Path=/`, `SameSite=Lax` and, on https, `Secure`. It does not have `HttpOnly`. Without `data-context-cookie-domain`, only the page’s host gets it.

## The visitor cookie

From 11 December 2026, the Sequential SDK keeps the visitor's anonymous id in a first-party cookie on your site's own domain, such as `shop.com` for pages on `www.shop.com` and `app.shop.com`. A visitor who moves between your subdomains then keeps one id and counts as one person, before your app identifies them. Websites on different domains, such as `shop.com` and `shop.de`, still have separate ids: a person who visits both counts as two unless your app identifies them on each.

- Its name is `__sq_id_` followed by an 8-character code for your project. Each project has its own cookie, so two projects on one domain never share an id. To see your project's name, open your site, then your browser's developer tools › Application (Storage in Firefox) › Cookies.
- It holds only the anonymous id, never the value that you pass to `identify()`. The identified value stays in `localStorage` on each host, as before. Once your app identifies the person on one subdomain, their visits on your other subdomains belong to that person too.
- The anonymous visitor id is replaced 13 months after it was created, in the cookie and in `localStorage`. A later visit does not extend it. After that, the visitor gets a new anonymous id and counts as a new person until your app identifies them. Safari keeps a cookie that a script writes for up to 7 days.
- It has `Path=/`, `SameSite=Lax` and, on https, `Secure`. It does not have `HttpOnly`, because the SDK reads it in the browser.
- Every subdomain of that domain receives the cookie with each request to it, also a subdomain that another company hosts for you, such as a help center, and scripts on those subdomains can read it.
- The SDK sets it on the shortest part of the host name that the browser accepts. Browsers refuse a shared suffix, such as `vercel.app` or `github.io`, so on `myapp.vercel.app` the cookie stays on `myapp.vercel.app`. On an IP address, `localhost` or a host name with no dot, the SDK sets no cookie, and the id stays on that host.
- To choose the domain yourself, add `data-cookie-domain="shop.com"` to the script tag. If the value is not a domain, the SDK writes `[sequential] data-cookie-domain is not a domain; it is not used.` to the browser console and chooses the domain itself. To keep the id on each host only, add `data-cookie="off"`. With Google Tag Manager, set `cookie: false` (or `cookieDomain`) in `window.sequentialConfig`, before the tag that loads the SDK.
- If a host's own anonymous id and the cookie's differ, the SDK keeps the newer of the two, on that host and in the cookie, and links the older one to it. From 14 December 2026, the visits under both ids then count as one person. An older id that already belongs to a person that your app identified stays with that person. A host where your app already identified the person keeps the identified value.
- A new ingest key gives the cookie a new name. Visitors keep their ids, unless their first page after the change is on a subdomain that they had not visited before.

## Next steps

- [Identify your users](/docs/identify-users): tell Sequential who each person is.
- [Send custom events](/docs/custom-events): name the actions that matter in your app.
- [Add session replay to a website](/docs/session-replay): choose what is recorded and masked.
