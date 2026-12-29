# What is Sequential

> Sequential records and replays sessions. After a session ends, an AI judge can say what the person came to do and where they had trouble. Judging has a daily allowance.

> **Key facts**
>
> - Sequential takes events from your analytics SDK or its own SDK. Funnels, flows and retention use the same events.
> - It replays sessions with your events on the timeline and DevTools tabs under the player.
> - Expect a judgment 30 to 35 minutes after the session ends, or later if there is a queue.
> - Problems › Judged sessions ranks the sessions that the judge read and that need a look. Ask finds sessions from a description.
> - Background judging reads a reduced text summary of your stored events, not the screen recording.

## What it needs from you

1. A project and its keys: [Organisations, projects and keys](/docs/organisations-and-projects).
2. Your SDK sending events, each with a session id: [Install Sequential](/docs/install). Problems › Judged sessions, Analyse › Sessions and Ask group events by session id. [Sessions](/docs/sessions) explains where it comes from.
3. For website replays with PostHog, Mixpanel, Amplitude or Pendo, the recorder script: [Session replay (web)](/docs/session-replay).
4. One identifier for each person, passed the same way every time: [Identify your users](/docs/identify-users). Pick one, such as a user id, an email or an account key. Sequential uses the value exactly as you send it. It does not merge two different values for one person.
5. Events the judge can read: page views with URLs, or named screens in apps, clicks with visible text, and clearly named [custom events](/docs/custom-events). The judge also reads a few session facts and error counts.

Sequential is in preview. Anyone can create an account ([Sign-up and invitations](/docs/sign-up-and-invitations)), or let a coding agent set up a trial first ([Let your agent set up a trial](/docs/agent-trial)). Then follow [Your first hour](/docs/quickstart).

### How events and recordings arrive

- In the browser, Sequential takes events from PostHog, Mixpanel, Amplitude, Pendo or Smartlook. In mobile apps, it takes events from PostHog's SDKs.
- A website with no analytics SDK can use the [Sequential SDK](/docs/sequential): one tag for analytics and replay.
- You point your SDK at Sequential with your project's key. For Pendo, you register your own Pendo API key with the project instead.
- You do not fork your SDK or add a second analytics SDK.
- Sequential sorts each event on arrival into one of ten classes, such as page view, click, error or custom. It does this for every SDK.
- On the web, the [Sequential SDK](/docs/sequential) and Sequential's Smartlook script ([Moving from Smartlook](/docs/smartlook)) start the recorder themselves.
- On the web, PostHog, Mixpanel, Amplitude and Pendo record no replay on their own. Add the recorder script, or use the Sequential SDK, which records both.
- With PostHog, Mixpanel, Amplitude or Pendo, you add Sequential's recorder script next to the SDK. The recorder picks up your SDK's session id. This is how your events appear on the replay timeline at the moment they happened.
- In mobile apps, Sequential plays back the PostHog SDK's own recording.
- On the web, the DevTools tabs also show JavaScript errors (Errors) and page performance (Performance).
- By default, Sequential keeps each console call's level, how often it happened and where. It does not keep the logged text. Each project can opt in to keeping message text.
- Mobile apps report less in DevTools.
- Account-level views show data from Pendo and from the Sequential SDK's `sequential.account()`. Events from other SDKs arrive without an account id.

## Who it is for

Sequential is for teams who need to know what people do in their web or mobile product. This includes product managers, founders and designers. It also includes the engineers and support staff who investigate reports that something did not work.

You do not have to watch recordings at random or guess which filter finds the problem sessions. Sequential reads sessions for you, within a daily allowance, and asks the same questions every time: What did this person come to do? Did they get there? Where did they have trouble?

## Example questions and where to look

| You want to know (examples from a SaaS product) | Where you look |
|---|---|
| Which of yesterday's sessions need a look, such as a trial user stuck setting up a first project? | [Problems › Judged sessions](/docs/watch): ranks judged sessions by how much they need a look |
| Who tried to change their billing address and gave up? | [Ask](/docs/ask): finds sessions from a description |
| A customer says export did nothing. What did they see, and did a request fail? | [People](/docs/users-and-accounts) (who used the product) → the customer → their session's replay and its DevTools tabs |
| Of the people who started checkout this week, how many paid, and who dropped out at the card step? | [Analyse › Funnels](/docs/funnels) (Analyse holds the analytics views) |
| Of the people who signed up this month, what share came back to create an invoice 1, 7 and 30 days later? | [Analyse › Retention](/docs/retention) |
| Which recorded sessions hit a JavaScript error or a failed request? | [Analyse › Sessions](/docs/devtools) → “The recording measured an error” or “The recording measured a failed request” |

### What Sequential does

| Part | What it does |
|---|---|
| Records events | Takes the events from the analytics SDK you already use, in the browser or in mobile apps. |
| Replays sessions | Shows your events on the timeline at the moment they happened. The DevTools tabs under the player show console calls and network requests ([DevTools in replays](/docs/devtools)). |
| Judges sessions | The judge answers your project's questions, such as Intent, Outcome and Friction ([Customise the questions](/docs/rubric)). What the judge gets is in What the judge receives and returns. |
| Problems › Judged sessions | Ranks the sessions that the judge read by how much they need a look. Each card has a line that says why. |
| Ask | Answers a question in one line about sessions, funnels, retention or people. For example, "tried to change their billing address and gave up" finds those sessions. |
| Product analytics | The views of Analyse use the same events: Events, Funnels, Retention, Flows, Heatmaps and Sessions. People › Accounts uses them too. People has its own page in the rail. |

The analytics pages:

- Events: count events and people over time, filtered and broken down by any field or property.
- Funnels: see how many people go through each step in order, and who dropped out where.
- Retention: see how many people come back after their first visit, day by day or week by week.
- Flows: follow the paths people take before and after an event or a page.
- Heatmaps: see where people click and how far they scroll on one page.
- Accounts: every account's health, people and activity. The accounts come from Pendo data and from `sequential.account()`.
- Sessions: find the sessions where something happened, by page, place, problems or what the judge read, and watch them. “The recording measured an error” and “The recording measured a failed request” read counts taken from the recording. So they return only recorded sessions that Sequential checked.
- People, in the rail: who used the product, with their sessions.

### Problems › Judged sessions and Ask in detail

Problems › Judged sessions:

- Where it can, Problems › Judged sessions links to the key moment in the replay.
- Watch ↵ opens the session in the peek, at the key moment, such as where they struggled or gave up.
- Right and Wrong on each reading, on the page of the session, record whether the reading was right. They never re-judge. See [Problems › Judged sessions](/docs/watch).

Ask:

- Each search judges up to 200 of the newest 2,000 sessions of the last 7 days. The sessions that Problems › Judged sessions ranks highest go first.
- A matching session opens at the moment that matched, when Sequential can pick one.
- Ask leaves out weaker matches.
- A sessions answer finds sessions. It does not count them.
- Ask in the app has its own daily allowance. It does not use the allowance of background judging.

## When to expect a judgment

Sequential picks up a session no sooner than 30 minutes after its last event. It checks every 5 minutes.

Sequential does not judge every session. A session is eligible only if:

- it is from the past 7 days.
- it has at least three meaningful events.

Sequential judges an eligible session only once. It pauses when the project's daily allowance for background judging runs out.

Background judging is on by default for each project. An owner or admin turns it off with the switch “Judge new sessions automatically” under Settings › Recording & data › Judging.

### When a session is judged

- A session counts as from the past 7 days when its last event is within the past 7 days.
- When judging is turned on, it covers sessions from the past 7 days, not older history.
- Judging starts again after the daily allowance resets at midnight UTC.
- Changes to your questions apply to sessions judged afterwards. So a change to your questions does not re-judge older sessions. On the page of a session, an older reading says "The questions changed since; this reading is from the earlier version."
- Sequential judges sessions without a recording too. It does not judge a recording with no analytics events behind it.
- The Sequential server must also allow background judging. If judging is off, Settings › Recording & data › What applies says why.

## What the judge receives and returns

When no new events arrive for a session, Sequential sends a reduced text summary of its events to a third-party AI model. Background judging reads your stored events, not the screen recording.

The summary leaves out the user id field. Page addresses lose their host and query string. Page paths and short labels, such as visible click text, stay in the summary. So an id inside a path (`/users/123`) or on a button can still reach the model. See [AI and third parties](/docs/ai-and-third-parties).

### The questions the judge answers

The default questions cover:

- Intent: what they came to do.
- Outcome: did they get there.
- Friction: how much it hurt.
- Signals such as Hit an error, Product bug and Worth watching.
- Moments such as Where they struggled and Where they gave up. Each moment points at one event.

Sequential keeps each answer as a probability. The model writes no prose. Sequential assembles the sentences you read from those numbers.

Owners and admins can change the questions. To change them, open Settings › Judge › Questions.

The judge's summary keeps page paths and short labels, such as visible click text. So an id in a path, such as `/users/123`, or on a button can reach the AI model. For what the summary keeps and leaves out, see [AI and third parties](/docs/ai-and-third-parties).

## Limits

- Sequential accepts browser SDKs and PostHog's mobile SDKs ([What each SDK supports](/docs/support-matrix)), and its own [backend SDK for Node](/docs/backend-sdk) for events from your server. It rejects other server-side senders, such as posthog-node or curl.
- Ask shows only likely matches. So an empty or short list does not mean that nothing like it happened.

## Find your way around the app

The Brief is the first page of a project. The left rail shows, from the top: the project switcher, Ask or jump, Brief, Problems, People, Analyse, Changes and Settings. If the Journal timeline is on for your organisation, Journal shows too, above Settings ([The Journal timeline](/docs/journal#the-journal-timeline)). [Cases and fixes](/docs/findings) explains Problems › Cases.

### The Brief

From 26 November 2026, the Brief starts with For you: what you can do at your own pace, in one place. It holds an invitation to join another organisation, Add your name, the setup checklist and, until the project has its first case, one Tune-up step. From 14 December 2026, once the project has a case, open or fixed, the step is one line under Needs you instead. From 25 December 2026, while the project has an open case, the setup checklist is one line under Needs you, and the Tune-up step waits until setup is done or hidden. The heading For you shows only when one of them is there.

Under For you, Ask about this week asks the judge about the sessions of this week: today and the 6 days before. See [Ask](/docs/ask).

From 14 December 2026, Needs you has two parts, and each shows only when something is in it:
- Decide today: an agent's request to hand off a case, proposed questions and proposed changes, fixes that did not hold, and agent reviews. Two or more agent reviews show as one row, for example "3 agent reviews waiting", with Review, which opens Problems with Agent says… on. Where Sequential knows when a request came, the row says how long it has waited, for example "waiting 3 h".
- New problems: the cases that are new and still happening, the most harmful first: the people that each one reached, weighted by the share who gave up. Two or more new cases of one pattern show as one row, for example "4 new cases are still happening: up to 31 people so far, the last 2 min ago.", with the pattern under it, such as "People go straight back through the browser's history". Open shows them in Problems.
- Each part shows at most 3 rows. Decide today then has "Show all", and New problems a link such as "5 more in Problems".

The number next to Needs you counts the same items as the Brief in the rail: each row once, a folded row as one.

Under Needs you, three tiles show the last 7 days: Problems, People and Changes. Each tile has a link to its place: Open Problems, Open People or Open Changes.

- Problems shows the cases that are new this week and the cases that are open, for example "3 new this week · 12 cases open". The first number is the same as the New this week pill. A number with + is a minimum.
- People shows Visits, 7 days: the number of sessions in the last 7 days. It is not a count of people. When the 7 days before had sessions and Sequential keeps all of them, it also compares the two weeks, for example "+12% vs the week before". From 26 December 2026, when Sequential holds events only from your server, or only recordings, the tile shows no number. It says "No visits counted. Sequential has no events from a browser or a mobile app for this project." In the first two hours of a new project, the tile does not say this yet.
- Changes shows Recorded this week: the number of changes on the timeline in the last 7 days. When the 7 days before had changes, it also compares the two weeks.
- People and Changes each have a line with one point for each day. The days are UTC days. To read one day, put the pointer on the line. With the keyboard, focus the line and use the left and right arrow keys, Home and End.
- When Sequential cannot read a number, the tile shows its words and its link, without the number.

On the first run of a project, the setup checklist is at the top of the Brief. See [The first run on the Brief](/docs/quickstart).

### Pins

Brief › Pinned shows two kinds of pin. Each pin is a card that opens its saved view. The Brief does not run it.

- **For everyone in the project:** one saved funnel. An owner, an admin or a member pins it with Pin to Brief for everyone, on a saved funnel in Analyse › Funnels, or through the API. Every role sees it on the Brief. A new pin replaces the old one, with no question. The pinned funnel has a tick at that item in its menu. Choose it again to take the funnel off the Brief. Each change is in the [audit log](/docs/audit-log).
- **On this browser:** up to 3 saved views of this project, of any kind. Anyone can pin one with Pin to Brief on this browser, in the ⋯ menu of a saved view in its list, for example Saved funnels, or on an Ask answer. Sequential keeps these pins for you, in this browser only. Other people and your other browsers do not see them, and they are not in the audit log. With 3 pins, unpin one before you pin another.

A pin whose saved view was deleted does not show.

#### Messages on the Brief

| Message | Where | What it means | What to do |
|---|---|---|---|
| "not measured" | A day on the People tile's line | The day is before the first event. | — |
| "so far" | The last day on the People tile's line | The day still runs. | — |

### Move around the app

Under them are Invite people, Get more sessions and Help. At the bottom are your name, Send feedback to Sequential, Light or dark and Sign out. Click your name to open a menu: Profile, Security, Organisation and Audit log for owners and admins, Your feedback and Sign out.

- Brief can show a number: the items that need you, the same number as next to Needs you. From 14 December 2026, an item is one decision, one new problem, or one row that folds several: agent reviews, or new cases of one pattern. Before, the number counted the decisions only.
- Problems can show a number. Problems: the cases that opened this week and nobody has acted on. It is the same number as the New this week pill. Proposed changes to the questions wait in Brief › Needs you.
- Hold the pointer on the number to read it in words. No number shows when the count is 0 or Sequential cannot read it. Above 99, Problems shows 99+. A number with + is a minimum, because Sequential reads at most 100 open cases and 50 proposed changes. The counts are read again after 5 minutes, when you open the project or come back to the tab.
- Invite people opens the invite sheet in place. It shows how many invitations wait. See [Sign-up and invitations](/docs/sign-up-and-invitations).
- Get more sessions opens a panel over the page. See [Usage and session limits](/docs/usage-and-limits).
- Send feedback to Sequential opens the feedback panel. See [Send feedback to the Sequential team](/docs/send-feedback).
- Settings › Judge › Questions holds the questions that the judge asks about each session it judges. See [Customise the questions](/docs/rubric).
- Analyse holds the analytics views (the list is in What Sequential does).
- On a phone, the same items are in the menu. Ask or jump is at the top.

| Key | What it does |
|---|---|
| G, then the key of the page | Goes to the page fast. The rail shows each key, for example G then R for Problems. |
| ⌘K on a Mac, Ctrl K on other computers | Asks a question, or opens a case, a person or a page. You can also click Ask or jump at the top of the rail ([Ask or jump (⌘K)](/docs/search-or-jump-to)). |
| Shift H, or click Help | Opens Help. It searches these docs, lists the pages for the screen you are on, shows the keys that you can use on the page now, and has Send feedback to Sequential. Pages from Help open in a new tab. |
| ? | Shows the keys. |

## Next steps

1. [Your first hour](/docs/quickstart): from a new project to your first sessions.
2. [How Sequential works](/docs/how-it-works): the path from your SDK to a judgment.
3. [Install Sequential](/docs/install): pick the SDK you already use.
4. [Judgments](/docs/judgments): what the judge stores.
5. [Glossary](/docs/glossary): the words these docs use.
