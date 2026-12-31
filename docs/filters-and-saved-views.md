# Filters, date ranges and saved views

> The filter bar and the window choose which events an Analyse view uses. Saved views let you ask them again.

> **At a glance**
>
> - **For:** Analyse › Events, Sessions, Funnels, Flows and Retention, and People › Accounts, share one filter bar. People has the same filter bar.
> - **Who can:** Everyone in the project sees its saved views. Owners, admins and members save, rename and delete them. Viewers only open them.
> - **Before you start:** A filter can match only the data that your SDK sends. See [What it needs](#what-it-needs).
> - **Default:** Each view has its own window, with its own default. Saved funnels and saved filters do not keep the dates.
> - **Know this:** Days run midnight to midnight UTC. A window of days includes today. Every view includes the whole last day of its window.
> - **Know this:** Copy link adds your project to the link. An address that you copy yourself usually does not name it.

> **In short**
>
> - Conditions apply to the same event. For "did A, then B", use Funnels.
> - On Sessions, Accounts and People, each condition can match a different event.
> - On a field, "is not" also drops events with no value. On a property, it also matches events without the property.

## Build a filter

1. In the rail, click **Analyse**.

2. Open Events, Sessions, Funnels, Flows, Retention or Accounts.

3. Click **Add a filter**, or **Add** when the filter already has conditions.

4. Choose a field. To find it, type in **Filter by …**.

5. Choose an operator, such as **is** or **contains**.

6. Click the value part of the condition.

   Result: A list shows values that your project has sent for that field.

7. Pick one, or type a value.

8. Press Enter, or click outside the condition.

Result: The view counts again with the new filter. A condition without a value changes nothing.

| Page | Where the filter bar is |
|---|---|
| Analyse › Sessions | What happened in the session |
| People › Accounts | What they did |
| Analyse › Funnels | Each step has its own bar |
| Analyse › Flows | Click a step to show its bar |
| Analyse › Retention | Start has a bar. Return has a bar after you choose A specific event |

On People, from 26 December 2026, the filter bar is always on the page, over the list. Its last line has Saved filters, Save… and Past filters. Before, the button **Filter** opened a panel with them. See [Find the people who did something](/docs/users-and-accounts#find-the-people-who-did-something).

- From 26 December 2026, the word "and" or "or" is between two conditions. Click the word to switch it. Before, a button at the start of the bar said "All of" or "Any of".
- To combine "and" with "or", use [groups](#groups).
- To remove a condition, click its ×.
- Clear removes every condition and group. It shows only when the bar has a condition or a group.

To clear a filter with two or more groups:

1. Click **Clear**.

   Result: Clear first asks "Clear every condition and group?".

2. Click **Clear all** to clear it, or **Keep**.

### The sentence under the bar

Under the bar, the filter shows as one sentence, such as "Events from Germany where event is signup_viewed." If a condition is not finished, the sentence says that it is left out until finished. In a funnel step without a finished condition, it says that the step needs one. If Sequential refuses the filter, the reason shows under the bar.

## How a filter matches

A filter is a set of conditions. Each condition is one field, an operator and a value.

- Conditions apply to the same event. Event type is `click` AND URL is your pricing page means clicks on the pricing page. For "did A, then B", use [Funnels](/docs/funnels).
- In Analyse › Sessions and People › Accounts, and on People, each condition can match a different event. But each condition still tests one event at a time.
- On a field, such as Browser or URL, the operator "is" matches one whole value.
- On a field, the operator "is not" also drops events with no value in the field it tests. On a property, it also matches events without the property. For the exceptions, see [How do negative conditions work?](#how-do-negative-conditions-work).
- Sequential ignores a condition that is not finished. A condition needs a value, except with these operators: is set, is not set, is true and is false. A property condition also needs a name. The sentence under the bar names each condition that it leaves out.

### What the filter does on each page

| Page | What the filter does |
|---|---|
| Analyse › Events | The page counts, charts and lists only the matching events |
| Analyse › Sessions | Each condition is tested on its own, also in a group. With "and", a session appears when, for each condition, at least one of its events matches that condition. Two conditions can match different events. With "or", one condition is enough. A negative condition keeps the sessions that have no event where the positive condition holds. In a group marked "in one event", one event must match the whole group, and a negative condition tests that same event. From 9 October 2026, a session's counts and times cover all of its events in the range |
| People › Accounts | From 24 December 2026, What they did works as the filter on People does: each condition can match a different event of the account in the range. A group marked "in one event" needs one event that matches the whole group. Before, one event had to match the whole filter. An Accounts link from before that day keeps its meaning: two or more conditions, or one negative condition, open as one group marked "in one event" |
| People | The conditions work as on Sessions, with the events of the person in the window. A negative condition keeps the people who have no event where the positive condition holds. A person's row counts all of their events in the window |
| Analyse › Funnels, Flows | Each step has its own filter |
| Analyse › Retention | Start and Return each have their own conditions. With no Start condition, a cohort starts with a person's first event. With Any event, any event counts as a return |

### Fields and what they match

| Field | What it matches |
|---|---|
| Event type | The event's class by its id: `pageview`, `click`, `form_submit`, `identify`, `error`, `rage_click`, `dead_click`, `custom` or `system`. See [Events](/docs/events). From 3 November 2026, the app and the API also read the names that the Sequential SDK sends, `$pageview`, `$click`, `$form_submit`, `$deadclick` and `$rageclick`, as their class. Event still matches the name as it was sent |
| Source | Where an event came from: your website or app (the Sequential SDK), your server (the backend SDK), or a tool that you connected, such as PostHog, Mixpanel, Amplitude, Pendo or Smartlook. Another source shows as it was sent. From 3 November 2026, Source is in the list of fields, after Event type. Its operators are "is", "is not", "is one of" and "is none of". The values show your website or app and your server first, then the other sources in the events of your project. A link can also set it: All N events on a person's page adds "source is your server", as a condition that you can remove |
| Event | The name the SDK sent, such as your custom event names |
| Session id | The session id stored on the event |
| Person id | The person. With the Sequential SDK, PostHog or Mixpanel, your own id also finds the events sent before your app called `identify`. See [How does a Person id condition match?](#how-does-a-person-id-condition-match) |
| Account id | Pendo data, and Sequential SDK events after `sequential.account()` |
| URL | The whole stored address. From 18 November 2026, Sequential stores query values as sent. With **Remove query values** on, and for events stored before 18 November 2026, query values are `[redacted]`, unless the parameter is a campaign or ad-click parameter, such as `utm_source` or `gclid`. From 3 December 2026, the value of an ad click id shows as `[click-id]`, and the filter compares that text. It does not keep the `#…` part, except a hash route, such as `#/orders`, from 9 October 2026. Pick the value from the list. Do not type it. Empty for Amplitude events. See [What Sequential keeps from page URLs](/docs/url-policy#click-ids-in-what-you-see) |
| Page | The path of the URL: no host, no query and no `#…` part, without a slash at the end, and numbers, UUIDs and long hex ids read `:id`. For example, `/orders/:id` matches `/orders/123?tab=2`. From 6 November 2026, for a mobile app event with no URL, it is the page of its screen, for example `/Checkout`. See [Screens are pages](/docs/mobile#screens-are-pages) |
| Referrer | The page the person came from (the referrer). From 3 December 2026, the value of an ad click id in it shows as `[click-id]`, as in URL. Empty for Amplitude events |
| Element | The clicked element, by its CSS selector. Empty for PostHog, Mixpanel and Amplitude events |
| Country, Operating system, Browser | Sequential finds these from the request: a two-letter country code such as `DE`, the operating system, the browser. From 30 December 2026, a few browsers and in-app browsers show under their own name more often, for example Brave on an iPhone, WhatsApp and ChatGPT. Before, Brave on an iPhone could show as Mobile Safari. Earlier events keep the name they had, so a filter on the new name does not find them |
| Platform | The website or the app: `web`, `ios`, `android` or `other`. Safari on an iPhone is `web`, and the iOS app is `ios`. An app view that shows a web page is also `web`. The field suggests only these four values, and Sequential refuses any other value |
| Visitor property, Account property | A property by its name, a type, an operator and a value. Account properties come from Pendo and from `sequential.account()`. Mixpanel and Smartlook send visitor properties only on their profile (identify) events. So a condition finds those events, not the person's other events. PostHog and Sequential SDK events carry none |
| Event property | One of the event's own properties: its name, a type, an operator and a value. See [Property conditions](#property-conditions) |
| Entry page, Exit page | In Analyse › Sessions only: the first or the last page of each session in the window. See Property values |

Property values:

- For "is one of" and "is none of", type the values with commas between them, or pick them one at a time. For "is between", type the low value and the high value in the two fields. Both values count as a match. For "is in the last", type a number of days.
- Number also matches a number that your SDK sent as text, such as "9.99". Date also matches text that starts with a date, such as `2026-10-09`. True or false also matches the text `true` or `false`.
- `$utm_source`, `$utm_medium`, `$utm_campaign`, `$utm_term` and `$utm_content` are the campaign tags of the page address. `$release` is the release of the event. These event properties take Text operators only. The operator "is not set" finds the events without the tag or the release. When your project has a value for them in the last 30 days that Sequential keeps, the Property name list shows these names first, and the value list suggests their values. To break down by them, see [Break down by a field or a property](/docs/events-explorer).
- If Sequential cannot read a "matches regex" pattern, it refuses the filter with "A regex pattern in the filter is not valid".
- In Analyse › Sessions only, Entry page and Exit page test one value of each session: the first or the last page in the window. Choose "is", "starts with" or "contains", and type a page path, for example `/pricing`. The path is the route, like `/invoices/:id`. Only page views count. If the window ends while a session continues, its exit page can be a page in the middle of the session.
- From 8 November 2026, these filters use the words of the project. In a project with only an app, they say "Entry screen" and "Exit screen", and the hint says "The screen’s page, like /Checkout: its name after a slash. The entry screen is the first screen they saw, the exit screen the last." In a project with a website and an app, they say "Entry page or screen" and "Exit page or screen". A website project keeps "Entry page" and "Exit page". See [Screens are pages](/docs/mobile#screens-are-pages).

## Property conditions

Event property, Visitor property and Account property conditions have a name, a type and an operator. Choose the type in the menu after the name. For value lists, campaign tags and the entry and exit page, see [Fields and what they match](#fields-and-what-they-match).

| Type | Operators |
|---|---|
| Text | is, is not, is one of, is none of, contains, does not contain, starts with, ends with, matches regex, is set, is not set |
| Number | is, is not, is more than, is at least, is less than, is at most, is between, is one of, is none of, is set, is not set |
| True or false | is true, is false, is, is not, is set, is not set |
| Date | is in the last, is after, is on or after, is before, is on or before, is between, is, is not, is set, is not set |

- Four operators also match events that do not have the property: is not, is none of, does not contain and is not set. The other operators never match an event without the property.
- For the limits on property conditions, see [Limits](#limits).

Upper and lower case:

| Condition | is | contains, starts with, ends with | Pattern operator |
|---|---|---|---|
| On a field | Matches one whole value | Respect upper and lower case, except on Operating system | matches pattern: respects upper and lower case, except on Operating system. `*` stands for any text and `?` stands for one character |
| On a Text property | Matches the exact text of the whole value | Ignore upper and lower case | matches regex |

From 12 October 2026, Operating system ignores upper and lower case: `Android` also matches `android`.

## Groups

A group holds conditions with one word between them: "and" or "or". Another "and" or "or" is between the groups. So you can ask for (Country is CZ and Browser is Chrome) or Country is DE.

From 26 December 2026, groups work the same in every filter bar. Before, you could not add the first group on Funnels, Flows, Retention and Accounts.

1. Add a first condition.

   Result: It is in the first group.

2. Click **Add group**, and choose a field.

   Result: A new group shows with that condition. Between the first two groups, the word is "or".

3. Set the operator and the value.

4. To add another condition to a group, click **Add** in that group.

5. To switch "and" and "or", click the word.

| In the bar | What it does |
|---|---|
| "and" or "or" in a group | With "and", every condition of the group must match. With "or", one is enough. One click switches every word in the group |
| "and" or "or" between the groups | With "and", every group must match. With "or", one is enough. One click switches every word between the groups |
| "in one event" | One event must match the whole group. Only on Sessions, People and Accounts, and only when it can change the result. Click it to turn it on or off. See [What the filter does on each page](#what-the-filter-does-on-each-page) |
| "not" before a group | Leaves out what matches the group. You cannot add it in the bar. Filters from before 26 December 2026 can have it, and so can the filter that [Sessions that stopped here](/docs/funnels) opens. To remove it, click it |

- With two or more groups, the sentence under the bar shows a group of two or more conditions in brackets, for example "Events where (country is Czechia and browser is Chrome) or country is Germany."
- Filters from before 26 December 2026 keep their meaning. None of reads "not (a or b)", and Not all of reads "not (a and b)". A None of group with one condition reads as its opposite, for example "is not".
- A filter from before that day, or from a link, can have groups inside a group. They stay, and you can change their conditions. You cannot add a new group inside a group.
- To move a condition or remove a group, see [How do I move a condition or remove a group?](#how-do-i-move-a-condition-or-remove-a-group).

## Past filters

In Analyse › Sessions and Events, and on People, Past filters lists your own last filters on that page, newest first.

1. Click **Past filters**.

2. Click a filter in the list.

   Result: It replaces the filter in the bar.

- The list is yours. Nobody else in the project can read it, admins included. In the app, our support can see it only during a read-only "view as" of your account. Viewers keep their own list too. The list says "Nobody else in the project sees this list."
- Sequential keeps the list on its server, for each person and project. When you switch projects, the list of that project shows. See [Privacy overview](/docs/privacy-overview).
- How a filter gets into the list: see [How does a filter get into Past filters?](#how-does-a-filter-get-into-past-filters).

## Choose the window

The window is the date range of a view. Each Analyse view has its own window of days. With no view in the address, each view opens on its default.

| View | Choices | Default |
|---|---|---|
| Events | Window: Last 24 hours, Last 7 days, Last 14 days, Last 30 days, Last 90 days, Pick days… | Last 7 days |
| Sessions, Flows, Retention | Window: 7 days, 14 days, 30 days, 90 days, Custom | Sessions 7 days, Flows 14 days, Retention 30 days |
| Funnels | Dates: 7 days, 14 days, 30 days, 90 days, Custom | 7 days |
| Accounts | 7 days, 30 days, 90 days | 7 days |
| Heatmaps | 7 days, 14 days, 30 days | 7 days |

- Days are UTC. There is no time-zone setting. Days, chart buckets and retention days run midnight to midnight UTC.
- A window of days is the last days in UTC, today included. Last 24 hours on Events is the 24 hours up to now.
- From 26 December 2026, a page that stays open past midnight UTC keeps its answer. For a window of days on Events, Flows, Funnels, Accounts and Heatmaps, it then shows the dates, for example "19 Dec to 25 Dec" instead of "last 7 days". The next answer that you ask for uses the new day.
- When you open another Analyse view, it uses its own window.
- The Matching events list in Analyse › Events and the table in Analyse › Sessions show local times. See [Why does a time on screen not match the UTC day?](#why-does-a-time-on-screen-not-match-the-utc-day).

### Window controls on each page

In Analyse › Events, the first list of the controls holds the choices. Pick days… shows two dates: First day and Last day. You cannot pick a day after today. On Sessions, Flows and Retention, Window has 7, 14, 30 and 90 days, and Custom. On Funnels, the same choices are under Dates. Custom shows two dates. There is no Apply button. A valid window applies at once.

The window includes the whole last day. Analyse › Events (a window of days), Sessions, Funnels, Flows, Retention and Heatmaps include the last day up to midnight UTC.

| Page | When the dates are not valid |
|---|---|
| Events | The page says "Pick both days.", "The first day comes before the last." or "Pick at most two years.", and nothing changes |
| Sessions, Funnels, Flows, Retention | The page says "Write both days as a date." or "The first day must not be after the last day.", and nothing changes. A window has 1 to 3,650 days |

On Events, the buttons Hour, Day and Week set the chart's buckets. Hour works for a window of 14 days or less. A week starts on Monday, in UTC.

- The address holds the window. When you change the window, Sequential writes it into the address with the rest of the view. So a reload or a copied link keeps it. A window such as the last 7 days stays the last 7 days on a later day.
- A new window counts again. The view runs again a short time after you change the window or the filter.

## Save and open views

Owners, admins and members can save, rename and delete any saved view, also one that someone else saved.

Analyse › Events, Sessions, Funnels, Flows and Retention, and [People](/docs/users-and-accounts), each have a card of saved views. On People, Saved filters is a menu in the filter bar. Events, Sessions and People share one list of saved filters.

> **Everyone in the project sees saved items**
>
> - Everyone in the project sees the same saved items, in every browser and on every device.
> - A saved view can hold values such as person ids, email addresses or property values. Everyone in the project can see them.
> - If you delete the project, Sequential deletes its saved items too.

### Save a view

1. Set the view on the page.

2. Find the card of saved views, such as Saved filters.

3. In the card, type a name.

4. Click the button of the card: Save this filter, Save this flow or Save this retention view. On Funnels, click Save, or click Save as a view at the top of the page.

Result: The page says `Saved “Checkout” for everyone on this project.`

A name has at most 200 characters. With no name, Sequential names the view in words: the filter as a sentence, the steps, or the retention question.

### Cards and names of saved views

The cards are Saved filters, Saved funnels, Saved flows and Saved retention views. Each card says "Shared with everyone on this project". It lists the project's saved views of that kind, in the order of their names. Each project has its own saved items. A saved funnel runs on its own project. On an Analyse page, hold the pointer on the name of a saved view. It shows who saved it last, and when.

- Each name must be unique within its kind in the project. Capital letters do not make a name different: "Checkout" and "checkout" are the same name.
- From 3 November 2026, a funnel with no name gets its first and last step and the number of steps, such as "signup_viewed → checkout_started · 2 steps", in at most 48 characters. A page step is the last part of its path.
- If you type a name that the project has already, Sequential refuses it. The card says, for example, "A saved filter with that name is already in this project. Pick another name."
- If the name that Sequential makes is taken, Sequential adds a number: "(2)". This is so on every page, Funnels too. The message names the name that Sequential saved.
- A saved filter needs at least one condition. A saved flow needs a step. A saved funnel needs finished steps. If a part is missing, the card says what to do, for example "Finish the steps first, then save."

### What each saved item keeps

| To save | Click | What it keeps |
|---|---|---|
| A filter in Analyse › Events | Save this filter under Saved filters (needs a condition) | The filter and Break down by, not Then by or the window |
| A filter in Analyse › Sessions | Save this filter under Saved filters (needs a condition) | What happened in the session only |
| A filter on People | Save… in the bar, then Save this filter in the Saved filters menu (needs a condition) | What they did only. The menu says "A saved filter keeps what they did. Opening one leaves the window, the order and the team as they are." |
| A flow | Save this flow under Saved flows in Analyse › Flows (needs a step) | The steps, the columns, the paths and the window, not the followed step |
| A retention view | Save this retention view under Saved retention views in Analyse › Retention | The start and return events, the days, the cohort, the grouping and the window |
| A funnel | Save as a view or Save in Analyse › Funnels (needs finished steps) | The steps and their filters, the conversion window, the breakdown and Your team, not the dates |
| A sessions search | Save in Analyse › Sessions | The search and its window |
| A funnel or retention answer from Ask | Save under the answer | The answer. See [Ask](/docs/ask) |

Saved funnels and saved filters use the dates on the page. While the page is on 7 days, a saved funnel opens on 30 days.

### Open, rename or delete a saved view

To open a saved view, click its name in the card. The page says `Opened “Checkout”.` The card marks the view that is open.

To rename a saved view:

1. Click the ⋯ button beside its name, then **Rename**.

2. Type the new name.

3. Click **Save name**, or press Enter.

   Result: The page says `Renamed to “Checkout”.`

To stop, click Cancel or press Escape.

To delete a saved view:

1. Click the ⋯ button beside its name, then **Delete for everyone**.

   Result: The view leaves your list at once. The page says `Deleted “Checkout”.` with Undo. When the message closes, Sequential deletes the view for everyone in the project.

2. To keep the view, click **Undo**.

   Result: The same view is back, with its links and its pins. The message stays for about 20 seconds, and longer while you point at it. When the message closes, you cannot undo the delete any more. It closes earlier if you click ×, if newer messages take its place, if you save a view under the same name, if you open another project or the demo, or if you sign out or close the page.

### What opens on each page, and how to change or pin a saved funnel

What opens on each page:

- On Events, the filter and Break down by open. If the view has no group-by, the page keeps its own. If Analyse cannot group by the field of the view, the filter opens without a group-by, and the card says so.
- On Sessions, the filter opens in What happened in the session. Each condition can then match a different event of the session, except in a group marked "in one event". The other filters of the page are cleared. The window, the order and Hide our team stay. The card says "A saved filter keeps what happened in the session. Opening one clears the other filters (country, person, problems and the rest)."
- On Funnels, the steps, the conversion window, the breakdown and Your team open. The dates stay as they are on the page.
- On Flows, the steps open. The columns, the paths and the window open too when the view keeps them.
- On Retention, the start and return events, the days, the cohort and the grouping open. The window opens too when the view keeps it.

A view that the page cannot read stays in the list. Its name does not open, and the card says why, for example "Cannot open here: This view uses a filter Analyse cannot read yet." A saved retention view that keeps only some people (a segment) opens with that filter. If Analyse cannot read it, it says "The segment of this view uses a filter Analyse cannot read yet." You can rename or delete such a view.

Change a saved funnel: open it and change it. The button at the top then says Save changes. Click it to save the changes for everyone. The page says `Saved the changes to “Checkout”.` If you type another name, the funnel saves as a new item. If the page then shows another funnel, for example from a link, no saved funnel is open. The button says Save as a view, and a save makes a new item. It never changes the funnel that you opened before. On the other pages, a save always makes a new item.

On Funnels, one save runs at a time. A save that runs while you go to another funnel, open another saved funnel or delete the open one still completes. The card lists the new item, but the page does not open it. A save that runs while you change project still completes in the first project. The page then shows no message about it.

Pin: on Saved funnels, owners, admins and members can also pin one funnel to Brief, for everyone in the project. Click the ⋯ button beside its name, then Pin to Brief for everyone. The page says "Pinned: Brief shows this funnel to everyone." Everyone sees On Brief for everyone with the pinned funnel. A pin unpins the funnel that was pinned before. It does not change the saved funnel. A pinned funnel has a tick in the menu. Choose the same item again to unpin it. See [Pins](/docs/what-is-sequential#pins).

Viewers see the cards and open the views. They cannot save, rename, delete or pin a view for everyone. The card says, for example, "Viewers can open the project’s saved filters but not save, rename or delete them." On Funnels, viewers have no Save as a view button and no `s` key. These buttons show only after Sequential has read your role.

## Analyse › Saved

Analyse › Saved shows the project's saved funnels, retention answers and sessions searches. It asks each one again when you open it. Saved filters and saved flows do not show in Analyse › Saved. Open them on their Analyse page.

To save a sessions search to Analyse › Saved:

1. In Analyse › Sessions, set the search.

2. Click **Save**.

Result: The page says, for example, `Saved to Analyse › Saved as “Sessions in the last 7 days where they had an event (event is checkout_started)”. Everyone on the project sees it there.` The name is the search in words. If the project has that name already, Sequential adds a number: "(2)".

To rename or delete a saved sessions search, open Analyse › Saved. When you delete an item that the project keeps, Sequential deletes it for everyone in the project.

### How Analyse › Saved shows saved items

- Analyse › Saved shows the numbers of a saved funnel only when each step is one event or one page. The other saved funnels, retention views and searches have a card with only their name. Its button, for example Open in Funnels, opens the item on its own page. If that page cannot open it, the card says why. To rename or delete a funnel or a retention view of this kind, use the list on its own page.
- A search card shows how many sessions match and the first 3 sessions. Open in Sessions opens the search in Analyse › Sessions. Run again runs it again.
- Open in Funnels and Open in Retention open the answer on its own page, over the same days as the numbers on the card. If Hide our team was on for the funnel card, it is on there too. Open in Ask opens it in Ask. Ask again counts it again.
- If the project keeps the item, its card shows who changed it last, and the day. Else the card says This browser. Hover over it to see the whole line, for example "Saved 26 Oct by Ana, with the project."
- The ⋯ button of a card with an answer has Rename, Move up, Move down, and Delete for everyone or Remove from Saved. If the project keeps the item, Rename and Delete for everyone change it for everyone on the project. Remove from Saved is for an answer that only this browser keeps. Viewers cannot rename or delete the project's items.
- The order of the cards is yours. Sequential keeps it for you, in this browser. You can also drag a card.
- Analyse › Saved reads the project's saved views when you first open it. To see the latest changes of your teammates, reload the page.
- If the list does not load, Analyse › Saved says why. Click Try again.
- When you delete an item that the project keeps, the message `Deleted “Checkout”.` shows with Undo. Click Undo to keep the same item, with its links. When the message closes, Sequential deletes the item for everyone in the project. The message stays for about 20 seconds, and longer while you point at it. It closes earlier if you click ×, or if newer messages take its place.
- If you open another project before you click Undo, the message closes and Sequential deletes the item.

## Share a view by link

To show someone a view without saving it, send its link. Events, Sessions, Funnels, Retention and Flows have Copy link. On other pages, copy the page address (URL). Every Analyse view takes its whole view from its link.

- The address holds the whole view. The filter, the window and the other settings are in the `q=` part of the address. Copy link copies it.
- Copy link adds the project. An address that you copy yourself usually does not name it: add `project=` and the project id, or ask the reader to select the same project first. The reader must be able to open that project. See [Links that open a project](/docs/sessions-and-replay#links-that-open-a-project).
- People › Accounts and Analyse › Heatmaps cannot save a view. To keep one, bookmark its address.
- The address of People does not keep the filter. Save it under Saved filters to keep it.

### What each address can carry

To share a filter, flow, funnel, retention view or sessions search with everyone in the project, save it. To share a view with someone outside the project, send its steps or the sentence under the bar. They can then build it again.

| Page | What the address can carry |
|---|---|
| Analyse › Events | The filter, the window, the interval, the count, Break down by, Then by, the compare, a changed Leave out your team, and a compared point while its reasons are open |
| Analyse › Sessions | The whole search, with its window and its order |
| Analyse › Funnels | The steps, the dates, the conversion window, the breakdown and Your team |
| Analyse › Flows | The steps, the columns, the paths, the followed step and the window |
| Analyse › Retention | The start and return events, the days, the cohort and the window |
| People › Accounts | The range, the plan, the health, the search and What they did |
| Analyse › Heatmaps | The page, the device, the window and the element |
| People | The window (`?days=`) and an account (`?account_id=`), not the filter, the order or the segment |

- Each Analyse view keeps these in the `q=` part of its address. In Analyse › Events, a compared point is in `point=` and `why=1`, outside `q=`. See [Compare a point with the usual day](/docs/events-explorer#compare-a-point-with-the-usual-day).
- In Analyse › Events, Funnels, Flows and Retention, a view can be too long for the address: more than 12,000 characters, for example a filter with many values. The page then says that the view "is too long for the address (more than 12,000 characters), so the address does not hold it": a reload, a link, or leaving the page and coming back opens a different view. Save it to keep it. On Events, saving keeps only the filter and its breakdown, and the page says so: the measure, the second breakdown, the dates, the interval, the comparison and the team switch are not saved with it. A viewer is told to ask someone who can save views. Copy link then copies nothing and says, for example, "This funnel is too long to share as a link. Save it, then share the saved view." A link with more than 16,000 characters in its view does not open: the page says that the link is too long and shows its usual view.
- An older address, for example `/events` or `/funnels`, opens the matching Analyse view. Its dates become the window.
- The link opens in the project that the reader has selected, unless the address has `project=`. The reader must belong to the organisation that owns the project. See [Organisations, projects and keys](/docs/organisations-and-projects).

## What it needs

- To filter your own events by Event, send them as custom events. See [Send custom events](/docs/custom-events).
- For Person id to hold your own ids, call `identify`. See [Identify your users](/docs/identify-users).
- Element, Account id and the properties depend on your SDK. Some fields are empty for some SDKs. See [What each SDK supports](/docs/support-matrix).
- A typed URL with query values matches only events that kept their query values: from 18 November 2026, with **Remove query values** off. A `#…` part matches only when it is a hash route, such as `#/orders`. From 3 December 2026, a typed URL with the real value of an ad click id matches nothing. The list shows that value as `[click-id]`. Pick the URL from the list.
- For Mixpanel and Smartlook, a Visitor property condition finds only identify events. PostHog and Sequential SDK events have no visitor properties.

### For agents

Agents can use the same property conditions in the filters of the analytics tools, except the entry and exit page of a session. Agents also have one condition that the app does not have: the first touch of a person. See [Measure a campaign](/docs/measure-a-campaign#agents). They cannot use an identity property, such as `email`. On an element-text property, such as `$el_text`, they can use only "is set" and "is not set".

Agents read a saved filter as Analyse › Events does: one event must match the whole filter.

## FAQ

### What questions can a filter answer?

Use the window and the filter bar for questions like these:

- Which errors happened on the checkout page last week, outside Safari?
- Which sessions this month included a `plan_changed` event?
- What did people from Germany on iOS do on Monday?

Event type is `click` AND URL is your pricing page does not mean people who clicked something and also viewed pricing.

### How do I move a condition or remove a group?

- Drag the dots at the start of a condition to another group, or to "Drop here for a new group". You can also drag it to another place in its group.
- Or click the dots, and choose Move up, Move down or Move to a new group. Move up and Move down put the condition at the end of the group above or below.
- The dots show only when the condition has another place to go.
- A group goes away when you remove or move its last condition. No button removes a whole group at once.

### How does a filter get into Past filters?

- The list holds up to 10 different filters for each page and project. Sequential removes older entries.
- A filter goes into the list when you build it and it stays the same for 4 seconds. A filter that opens from a link is not added.
- Each filter in the list shows as its sentence. Press Escape to close the list.
- With no entry yet, the list says "No past filters yet: a filter you keep for a few seconds is added here." If Sequential cannot read the list, it says "Your past filters could not be read."

### How do negative conditions work?

- There are four negative operators: is not, is none of, does not contain and is not set.
- On a field, three of them also leave out events with no value in the field they test: "is not", "is none of" and "does not contain". For example, Browser "is not" Safari drops events with no browser recorded.
- To leave out either of two values, use one "is none of" condition with both values.
- Account id "is not" … drops every event without an account id. Only Pendo and `sequential.account()` set one.
- Event type, Session id, Person id and property conditions do not have this behaviour.
- In Analyse › Sessions, a negative condition leaves out sessions, not events. It lists the sessions that have no event where the positive condition holds. On People and Accounts, it lists the people or accounts that have no such event in the window. In a group marked "in one event", a negative condition tests the same event as the rest of the group.

### How does a Person id condition match?

With the Sequential SDK, PostHog or Mixpanel, identify sends a link from the anonymous id to the value that your app passes. A Person id condition uses that link.

- In Analyse › Events and Sessions, and in funnel, flow and retention steps, the condition finds the whole person. The identified value finds the events from before identify too. A linked anonymous id finds the same person.
- A new link can take up to about 6 minutes to apply, from when Sequential accepts the identify.
- The link is one step. See [User ids and identity](/docs/users-and-identity).
- With Amplitude, Pendo or Smartlook, nothing sends the link. The condition matches the stored id.

For Person id, the operators work like this:

- "is" and "is one of" find each person.
- "contains", "starts with", "ends with" and "matches pattern" match the stored id or the identified value.
- "is set" and "is not set" match the stored id.
- In the `user_id` field of a request to the events API, an empty list matches no event. In a filter condition, an empty list has no effect.

### Which values does the value list show?

- The value list shows up to 50 values that your project has sent for that field, most frequent first.
- From 3 December 2026, the list shows the value of an ad click id as `[click-id]`. Values that differ only in a click id are one value in the list.
- If no list opens, the project has sent no value for that field.
- The list covers all time, not only your window. As you type, it shows the values that start with your text first, then the values that contain it.
- For Event, the list shows the custom events of the last 30 days that Sequential keeps, each with its number of people.
- Property name and the property value suggest up to 100 values each. Values are suggested only for a Text property.

### Why does a time on screen not match the UTC day?

Times on screen are not always UTC.

- The Matching events list in Analyse › Events and the table in Analyse › Sessions show your local time. For example, a session starts at 23:30 UTC on 3 September. It belongs to that day's window. Two hours east of UTC, its time shows as 01:30 on 4 September.
- Dates and times use the language and the 12-hour or 24-hour clock of your browser, without seconds. For example, "14 Oct 2026, 21:51" or "Oct 14, 2026, 9:51 PM". In the Matching events list, each day is a label over its rows, such as "Wed 14 Oct", and a row shows only its time, such as "21:51".

### What happens when two people change the same item?

- Sequential refuses Save changes on a funnel if someone else changed it after you opened it. The message says "Someone changed this view since you opened it. Open it again, then save."
- Sequential refuses a rename on an Analyse page if someone else changed the view after the list loaded. The card loads the list again and says, for example, "Someone changed this filter since the list loaded. The list now shows the latest; try again."
- Sequential refuses a rename in Analyse › Saved if someone else changed the item after Analyse › Saved loaded. The message says "Someone changed this saved view since Analyse › Saved loaded. Analyse › Saved now shows their version; rename it again if you still want to."
- If someone deleted the item, the message says "That view is no longer in this project." when you save changes on Funnels, "This filter is no longer in the project." in a card of saved views, or "It is no longer in this project. Analyse › Saved is loaded again." in Analyse › Saved.
- Sequential refuses a name that the project already has for that kind: "A saved funnel with that name is already in this project. Pick another name."
- A delete does not check for changes. It deletes the item, also when someone renamed it after you loaded the page.
- Undo keeps the same item, and the person who changed it last stays the same.

## Limits

- A filter can have at most 25 property conditions. Only one of them can use the operator "matches regex", with a pattern of at most 256 bytes. On Retention, "Start event" and "Only people who match a filter" together have these two limits.
- The operator "is one of" takes at most 1,000 values. A property name has at most 128 bytes. The operator "is in the last" takes 1 to 3,650 days. Sequential refuses a filter over a limit and runs nothing.
- In Analyse › Sessions, Sequential checks at most 5 conditions on what happened, the entry or exit page, the ad click and rage at an element together. On People, Sequential checks at most 5 conditions on what people did together. From 24 December 2026, the same limit applies to What they did on Accounts. Over 5, the list waits until the filter fits. See [People and accounts](/docs/users-and-accounts#find-the-people-who-did-something).
- On Sessions, People and Accounts, a group marked "in one event" counts as one. In other groups, each condition counts as one. But conditions with "or" between them in the same group that are not negative count as one together.
- A filter has at most 100 conditions and 20 groups, up to 4 levels deep. A group with two or more conditions can count as two groups. If a change passes one of these limits, the bar says "That change would make the filter too large. Nothing was changed."

For the limits of a saved item, see [Limits › Saved views](/docs/limits#saved-views).

## Next steps

- [Analyse › Events](/docs/events-explorer): count events, break them down and compare days.
- [Funnels](/docs/funnels): see where people leave a series of steps.
- [Flows](/docs/flows): see the paths people take between events.
- [Retention](/docs/retention): see if people come back.
- [Find and replay sessions](/docs/sessions-and-replay): find a session and watch its recording.
- [People and accounts](/docs/users-and-accounts): find the people who did something.
- [Events](/docs/events): the event classes that Event type matches.
