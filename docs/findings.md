# Cases and fixes

> A case is a problem that Sequential counts across sessions. Hand it off, link the fix and mark the release. Then Sequential measures the rate again.

> **At a glance**
>
> - **For:** Problems that Sequential counts across sessions: an error, a failed request, a dead click, a rage click or a dead end.
> - **Who can:** Owners, admins and members confirm, dismiss, mute and link fixes. Viewers read cases and copy the brief.
> - **Default:** Sequential looks for new cases every 15 minutes.
> - **Know this:** Only a release marker starts a measurement. A link or a pull request alone does not.
> - **Know this:** Sequential switches detection on per project. The app has no setting for it. While detection is off, it is paused.

> **When a case opens**
>
> - An error in your own code, a 5xx or a network failure: from its first session.
> - An error from your server: from its first occurrence, also when it is in no browser session.
> - Other problems: at least 3 sessions, of at least 2 people, in the last 7 days. For a dead end, the sessions that came back through the browser’s history, not in a loop, count only toward a higher bar. From 25 November 2026, repeated taps on something that is not a link, a button or an input, such as a picture, need at least 10 people and at least 0.1 % of the sessions that visited the page.

## Take a case to a measured fix

Use Problems › Cases to follow a problem from the first time Sequential counts it to the release that is meant to fix it.

1. Open the case from **Problems › Cases**.

2. Give the fix brief to a developer or an agent: in the Case file, click **What the agent receives** or press B, then click **Copy brief**.

   Result: At the stage New, on a project with no agent webhook, owners and admins also have Copy brief in the decision box. See [Copy the brief](#copy-the-brief).

3. In the decision box, click **Link a fix**. At stages other than Handed off, it is under **More ▾**.

4. Paste the address of the pull request, commit or issue for the fix.

5. Click **Link**.

6. Record a release marker for each release. Name the case in it, for example `"finding_ids": ["F-12"]`, or with a `Sequential-Finding: F-12` trailer that `sequential-release` reads. From 11 November 2026, an owner or an admin can also click **The fix is live** on the case page. See [Record that the fix is live](#record-that-the-fix-is-live).

Result: About once an hour, Sequential compares the sessions before the release with the sessions after it. After the release, the Did the fix work? card on the case shows what the rate did. It never says why.

Sequential measures only markers for the project's own environment. As the version, use the same name that your browser SDK sends as its release. See [Mark a release](#mark-a-release). A release from The fix is live has a name of its own, so Sequential measures it by time, unless your browser events carry that name.

For noise, [dismiss the case](#confirm-or-dismiss-a-case) or mute cases like it. A muted case still counts. Sequential deletes nothing.

## Find a case

1. In the left rail, click **Problems**, or press G, then R. Then click the **Cases** tab.

2. Choose a tab: All, Open, Fixed, Dismissed or Muted.

   Result: Each tab shows its count. The page opens on Open. From 9 December 2026, New this week follows the tabs while a case is new this week or put off. See [The Cases list in detail](#the-cases-list-in-detail).

3. Read a row: the id and the title, then the kind, the page and when Sequential last saw it.

   Result: On the right are the counts of the last 7 days, the bars for the last 14 days (a day that Sequential no longer keeps reads "No data"), the stage dots and the stage pill. From 9 December 2026, the counts are in their own column, for example "5 people" over "12 sessions", and each bar is the occurrences of one UTC day. Point at a bar to read its day, for example "3 Dec: 5 occurrences · 2 people". A case whose occurrences all came from your server reads "your server" in place of the page. From 10 December 2026, any other case with no page, for example an app error with no screen name, reads "page or screen unknown". Before, it read "your server" too. Before 9 December 2026, the counts read like "5 people, 12 sessions" after the page, and each bar was the sessions of one day.

4. Click a row to open the case.

| Tab | What it lists |
|---|---|
| Open | The open cases that are not at the stage Fixed and that no mute rule mutes. A case that is Quiet since the fix is not confirmed, so it stays on Open. If a Fixed case comes back within its 30-day watch, in the time that Sequential reads, it goes back to Open. |
| Fixed | The open cases at the stage Fixed: Sequential measured and confirmed the fix. |
| Dismissed | The dismissed cases. Each has Reopen. |
| Muted | The open cases that a mute rule mutes. The tab is there only while a mute rule mutes a case. |

Fixed and Muted list open cases too. Reopen makes a dismissed case open again. For the stage words, see [The stages](#the-stages).

### When Problems › Cases is empty

| Message | Where | What it means | What to do |
|---|---|---|---|
| "No case here." | A tab with no case | The tab has no case. | — |
| "A case opens when the same problem reaches several sessions. An error in your own code, or a request that fails with a 5xx or a network failure, opens one at once." | A tab with no case, while detection is on | The page adds this line while detection is on. | — |
| "No case matches." | Filter cases | The filter matches no case. | — |

On the Open tab, an empty list also shows Ask your agent to look for problems. While detection is paused, every empty tab shows it. It is not there while Filter cases has text. It is also not there when no event and no recording has reached the project yet. When Sequential cannot read this, the button shows.

The button opens the menu of [Ask your agent](/docs/sessions-and-replay#ask-your-agent). Its prompt is fixed text, with no data of your project: "Use Sequential's tools for this project to look through the sessions of the last 7 days for problems that are not findings yet: errors or failed requests in only a few sessions, rage clicks, dead clicks and pages where people give up. For each one, say what happened, on which page, how many sessions, and give one session id I can open."

On a project where detection is paused, the line under the title says so. See [How Sequential joins and counts cases](#how-sequential-joins-and-counts-cases).

### The Cases list in detail

- From 4 November 2026, there is also Muted, while a mute rule mutes a case.
- From 1 November 2026, the id of a case, such as F-12, is a button in the list, on the board and on the case page. Click it to copy the id. It does not open the case. The button then reads "Copied" for 2 seconds. If the browser refuses the copy, it says "Could not copy. Select F-12 and copy it." In the list and on the board, a hint shows when you point to the id or move the keyboard focus to it: "Name F-12 in the release that ships the fix. Your release step, your agent, or an owner or admin on the case page can record it. Then Sequential measures the fix." Press Esc to hide it. On the case page, this line is the last line of NOW, under the stage question. From 12 November 2026, it does not show on a dismissed case. From 22 November 2026, it shows only while a fix can still go live: not at Shipped, Measuring, Fixed or Quiet since the fix. See [Mark a release](#mark-a-release).
- Until 14 December 2026, a line under the title counted the open cases, for example "12 open, 3 of them new. 1 has gone quiet." From 14 December 2026, that line is gone: the tabs, and New this week while it shows, give the counts. Under the list, one line says how the list is sorted, then the rule, for example: "Sorted by impact: people reached, weighted by the share who gave up. An error in your own code, or a request that fails with a 5xx or a network failure, opens a case at once. Most other problems open one at 3 sessions from 2 people in 7 days." While detection is paused, the line gives only the order. On the board, it gives only the rule.
- Cases that happen now come first. Quiet cases come after them. Fixed and dismissed cases come last. Inside each group, Sort sets the order: Impact (the default: the people reached, weighted by the share who gave up), People (the most people first), Sessions (the most sessions first, also sessions with no person id) or Newest (the newest case first). A tie goes to the case seen latest. From 14 December 2026, Impact multiplies the people that a case reached by the share of them who gave up, the same order as New problems on the Brief. A case with no judged session counts as if half of them gave up, so it can rank lower than before. From 24 December 2026, a new case stands on top for 48 hours when it is an error in your own code, an error on your server, or a request that failed with a 5xx status or got no answer. One person is enough. An error that Sequential labels as likely noise does not count. The 48 hours start when Sequential opens the case, and a dismissed case that comes back does not get them again. They end earlier when someone mutes or dismisses the case, when it is already being handled, or when its fix is confirmed. At most 3 cases stand there at the same time. Such a case has a label beside its stage, and the line under the list adds "Up to 3 new errors come first for 48 hours." The orders People, Sessions and Newest, and the view New this week, do not change. Before 9 December 2026, with People or Sessions, each row showed that number darker. The order is in the address, for example `?sort=people`, so you can share it. From 3 November 2026, this browser remembers the order that you chose, for each project, and Problems › Cases opens in it the next time. A link with `?sort=` opens in its own order. With nothing remembered, or in a browser that keeps no site data, such as a private window, Problems › Cases opens at Impact. To go back to Impact, choose it in Sort. Your teammates and your other browsers keep their own order. When you come back to Problems › Cases in the same tab within 10 minutes, the last cases show at once, and "Updating…" shows next to the tabs while Sequential reads the list again. From 9 December 2026, the tab, the filter and the scroll come back only when you return with Back or Forward, or reload the page. From the rail or a link, the list opens on Open, with no filter, at the top. The board always uses Impact.
- From 3 November 2026, cases of one pattern show as one row in the list when 2 or more of them have the same standing: live, quiet, fixed or dismissed. Click the row to see its cases. A group only shows the cases together: each case keeps its number, its stage, its fix and its measuring. The patterns are:
  - dead ends where most people came straight back through their browser’s history: "People go straight back through the browser's history";
  - dead ends where most returns were not recorded as Back: "People come straight back";
  - dead clicks on one control on several pages: "Clicks on "Continue" do nothing", or the selector of the control when Sequential cannot show its text. From 21 December 2026, rage clicks on the same control are in this group too, on one page or on several, and the group then reads "Dead or rage clicks on "Continue"";
  - failed requests with one method to one host, such as "POST requests to api.example.com fail";
  - errors with the label Other sites’ code, by the host of their script, such as "Errors in scripts from cdn.example.com".

  Other errors are not in a group. A rage click case that needed the higher bar, because its clicks were on something that is not a control, is not in a group either. A group takes its place among the single cases by its total in the chosen order. The address keeps the open groups (`?open=`).
- To filter, enter at least 2 characters in Filter cases. The filter reads the title, the page and the id.
- List and Board change the view. Board puts each case in a column by its step: New, Handed off, Fix linked, Shipped and Measured. On every tab but Open, the dismissed cases are below the columns. From 9 December 2026, a column, and the dismissed cases, show at most 50 cases. Under them, for example, **1,950 more, see the List** opens the List. While the page has read fewer cases than the project has, the board says so, for example "The board shows the first 100 of 1,200 cases by impact.", with **Load more** when another page can be read. Then each count reads, for example, "12+", the line under a column says "at least 1,950 more, see the List", and a column with no case says "None in the first 100 cases." After 10,000 cases, the board shows only the note that the List shows, for example "Showing the first 10,000 of 12,400 cases by impact."
- Press J and K to select a case, and Enter to open it. Press V to change the view. From 9 December 2026, press / to go to Filter cases, N for New this week and A for Agent says…, while each one shows.
- From 9 December 2026, the page reads 100 cases at a time, most impact first. Click **Load more** under the list for the next 100. After 10,000 cases, the list says, for example, "Showing the first 10,000 of 12,400 cases by impact." Filter cases and Sort work on the cases that the page has read. Before 9 December 2026, the page read at most 100 cases.
- From 9 December 2026, New this week follows the tabs, with its count, while a case is new this week or you have put one off. It lists the open cases at the stage New that opened in the last 7 days, that no mute rule mutes, that nobody has handed off, and that no person has confirmed, reopened or kept in Open. Each row has **Later**. Later puts the case off in this browser until next Monday (UTC), and says "Put off until Monday." with Undo. Your teammates and your other browsers do not see it. While you have put cases off, **Put off · 2** shows under the tabs. Click it to list them. Each has **Bring back**. When no new case waits, New this week says "Nothing new waiting. Well done." Before 9 December 2026, New this week was a pill that opened a panel with the same Later, Put off and Bring back.
- An open case with no occurrence in the last 7 days is quiet. Its counts read "quiet now". While no fix is linked, the row adds "Not seen since" the day, then "Check that it still happens."
- A case of errors from your server in no browser session, but with people, is not quiet. Its counts name only the people, for example "3 people (server only)". From 8 December 2026, a case of errors from your server where no person was identified gives its occurrences, for example "7 occurrences (server only)", or "seen this week (server only)" when Sequential has no count. Before, it read "no occurrence this week".
- From 25 October 2026, Sequential counts a dismissed case again at each check, as it counts an open one. The case stays dismissed. When it had no occurrence in the last 7 days, its counts read "no occurrence this week".

## A case's page

From 23 November 2026, a case's page reads from the top: the header, the stage question, NOW, then the Case file. From 8 December 2026, How often comes between the stage question and NOW, across the whole page. On a page wider than 900 px, NOW has the answer on the left and the decision box on the right. On a narrower page there is one column, and the decision box comes first, under the question.

| Part | What it holds |
|---|---|
| Header | The id, the kind and the page · the title · the stage rail |
| Stage question | One question for the stage, for example "Is it real, and who fixes it?" |
| How often | The count of the case, once: its occurrences and people in the last 30 or 7 days, and a chart of each UTC day |
| NOW, on the left. This is the name in this help: the page has no such heading | What answers the question now: the summary, and the facts that the stage needs |
| Decision box, on the right | The stage pill, what the case needs, the buttons for your role, More ▾ and Preview the brief |
| Case file | One line for each part: The problem · Evidence · Who it reaches · Fix timeline · What the agent receives. Click a line to open it. |

### Every part of a case page

From 23 November 2026, the page has the stage question, NOW, the decision box and the Case file. Before, it had a main column and a side panel with the cards Fix, Releases that name this case, Changes and What happened to this case. What those cards held is now in the decision box, in NOW and in the Fix timeline.

On a page wider than 900 px, NOW and the decision box are side by side. The decision box stays in view while you scroll. When it is taller than the screen, it scrolls by itself. On a narrower page there is one column: the question, How often, the decision box, NOW, then the Case file.

At the top, the page shows:

- The id, the kind and the page, for example "F-12 · Failed request · /checkout". A case whose occurrences all came from your server reads "your server" in place of the page. From 10 December 2026, any other case with no page, for example an app error with no screen name, reads "page or screen unknown". Before, it read "your server" too. A likely-noise case adds Likely noise.
- The title. From 20 October 2026 it is the short title when Sequential has one: the sentence of the kind without its long part. Else it is the full title. When the short title is only a type, such as "HTTP 501", the page uses the full title. In the short title:
  - An exception keeps its type and its message, without its page, for example "TypeError: price.toFixed is not a function" (from 25 October 2026). An exception with no message keeps its type and its page.
  - A failed request is without its host.
- The stage rail. See [The stages](#the-stages).

Under the header, one question for the stage:

| Stage | Question |
|---|---|
| New | Is it real, and who fixes it? |
| Handed off | Is a fix on its way? |
| Fix linked | Is the fix in a release? |
| Shipped, Measuring, Not measured | Did the fix work? |
| Fixed, Improved, Quiet since the fix | What the fix did |
| No change, Worse, Regressed | The fix did not hold. What next? |
| Dismissed | Why it was dismissed |

While an agent asks to take a case at New or Handed off, the question is "An agent asked to take it. Approve?"

NOW shows, from the top, the parts that the stage needs:

- From 23 November 2026, at New and when a fix did not hold, on a case with a sample session that is not from your server: a still of one sample session at the moment of the case, then the Steps of that session. Before 8 December 2026, the headline of the summary came first. The still is one paused frame of the recording, at most 380 px high. ‹ and › show the other samples. When a fix did not hold, Sequential shows first a sample that belongs to the measured fix check, when there is one: this changes only the order. A sample that Sequential cannot place against that check has the tag "not known". Before 15 December 2026, the tag also said after or before. Replay at and a time plays the whole recording in the peek. When the still cannot be drawn, for example from an app recording, it says "The still could not be drawn. Replay at" the time "opens the recording." The rest of the summary follows.
- A likely-noise note, for example "The browser dropped a page-data request before an answer came back."
- On a dismissed case: who dismissed it, when and why. An agent's reason has the label "In the agent's words".
- The summary. From 8 December 2026, it has no headline and no bars: How often, above NOW, says the count once. From 8 November 2026 to 8 December 2026, its headline said how often it happened in the last 7 days, for example "12 sessions from 9 people in the last 7 days.", or, once a fix release was measured, the result, for example "After 2.4.0: 3% of sessions hit it, down from 15%.", with bars of the sessions before and after. For a case from the browser, a row of counts follows, for example Gave up "about 4 of 9 judged (±2)". Before 8 December 2026, the row also had Last 7 days, for example "12 sessions, 9 people". For a dead end, the scope line also gives the sessions that visited the page, for example "1 of 73 sessions that visited the page (1%, 95% range 0–7%)". If Sequential could not count the sessions that visited the page in its latest check, the scope line leaves this part out until a later check counts them. It never shows 0 for this. The brief leaves the count out too. A fix that came back shows a red line, for example "It was fixed in 2.4.0, then it came back." The sentence that the page showed before is under How counted ▾. From 8 December 2026, where How often shows its chart, the sentence is under the How counted ▾ of How often.
- At Handed off: the hand-off, for example who copied the brief and when, or the issue that was opened.
- At New: What happens and Steps before it happened. Where NOW shows the still, What happens is in The problem.
- At Handed off and Fix linked: the fix links. See [Link the fix](#link-the-fix).
- From Measuring: the result of the measurement. See [Read the result](#read-the-result). At Shipped, the summary says that a release claims the fix.
- From Fix linked: the releases that name the case. See [Mark a release](#mark-a-release).
- When a fix did not hold: Steps before it happened.

The Case file has one line for each part. Click a line to open it, and click it again to close it:

- The problem: What happens, Steps before it happened, Since when and Done when. NOW shows What happens at New, and Steps at New and when a fix did not hold. From 23 November 2026, where NOW shows the still, What happens is the first part of The problem, and its line starts with the first fact, for example "Download receipt · First seen …". A new case with no sample session, and a case from your server, keep What happens in NOW.
- Evidence: the sample sessions. At New and when a fix did not hold, it is open when NOW shows no still of a sample session. From 23 November 2026, when 2 or more samples read alike, its line says so, for example "3 sessions read alike: “…”". Where NOW shows no still, ▷ plays the first sample of the largest group that has a recording that plays. From Shipped, when some of the sessions of the last 7 days came before the release, its line says so, for example "Last 7 days, mostly before 2.4.0: …" or "Last 7 days, partly before 2.4.0: …".
- Who it reaches. A case from your server does not have this line.
- Fix timeline: what happened to the case. See below.
- What the agent receives: it opens the brief in a drawer. A dismissed case does not have this line.

The parts:

- What happens: the facts of the problem. An error has Error and Where in the code. A failed request has Request and Answer. A request that never completed reads "No answer (the request did not finish)", because it has no HTTP status. A dead end has Element, Selector, Sends people to, How they came back and Why it opened. Why it opened says why the case opened and, when Sequential has counted it, whether it would open today. A dead end that opened before 20:55 UTC on 14 October 2026 has Today in its place, which says only whether it would open today, and has neither row when Sequential has not counted that. A click has Element and Selector.
- How often, under the stage question. From 8 December 2026, it says the count of the case once, for example "57 occurrences · 12 people" and "in the last 30 days · each person counted once". 7 days · 30 days sets the window. It opens on 30 days. It opens on 7 days when the first occurrence of the last 30 days is in the last 7, or when Sequential holds no data for a day of the last 30. The chart has a bar of the occurrences of each UTC day and a line of the people that day, on one scale. Point at a day, or move along the chart with ← and →, to read it, for example "3 Dec: 5 occurrences · 2 people". A day that Sequential holds no data for reads "No data", never 0. A count that is only a lower bound reads "at least", for example "3 Dec: at least 5 occurrences · 2 people". With no fix release on the chart, it names the busiest day, for example "Busiest: Wed 2 Dec · 9 occurrences · 4 people". A fix release is on the chart, for example "Fix 2.4.0 · 19 Nov". A long commit hash in the version is cut to its first 8 characters, for example "Fix backend@4686ed93 · 8 Dec". Point at the flag to see the whole version. While Sequential measures the fix, the days so far are shaded: Measuring. For a fix measured in sessions, Before 2.4.0 and After follow under the chart, each with its count of sessions, for example "12 of 300 sessions". A sentence can say it in words, for example "Since 2.4.0 on 19 Nov: no occurrence in 6 days." Under the chart are the legend, when Sequential counted, for example "Counted 6 minutes ago", Days as a table, which shows the same days as a table, and How counted ▾. Then why the case opened, and for a quiet case, "Not seen since" the day. A case from your server where no person was identified shows only its occurrences, with no people. Before 8 December 2026, How often was a line of the Case file, with bars for each UTC day of the last 30 days.
- Steps before it happened: the steps from the fix brief. Times count from the session's first event. Replay at and a time opens the session at the moment. From 22 November 2026, the page shows the steps of the first session. When the brief has one more session, a line follows: "1 more session took the same path · Show" when its steps are the same, else "1 more session · Show". Show opens its steps. From 23 November 2026, where NOW shows the still of a sample session, the Steps are the steps of that session, with no such line.
- Since when and Done when: from the fix brief. Since when also lists the changes that Sequential recorded in the 3 days before the case was first seen, at most 3, the nearest first. Each change shows its kind and when it started, for example "3 h before", or "running" if it had not ended. The line ends with "Nearness is not cause." If no change was recorded, there is no line. If Sequential cannot read the changes, it says "The changes before it could not be read just now."
- Who it reaches: the top 5 Browsers and Systems of the sessions of the last 7 days. From 8 December 2026, a note under its name says so: "Sessions of the last 7 days". From 22 November 2026, it has no Releases column. A case from your server has no Who it reaches: Evidence says "None from a server error."
- What the agent receives: click the line or press B. The brief opens in a drawer on the right. The drawer has Copy brief, the brief, and GitHub repository with Write a GitHub issue yourself. While the brief is held back, the line and the drawer say so. To close the drawer, press Esc, click × or click outside it.

The decision box, from the top:

- The stage pill. If a mute rule mutes the case, the box says so under it.
- What the case needs now, and the main button for your role. From 23 November 2026, on a likely-noise case at New, Dismiss… is the main button for owners, admins and members, and the hand-off is a plain button. At Handed off, Link a fix is the main button, unless the box offers the hand-off again. A viewer has no Dismiss…. At New, and when a fix did not hold (No change, Worse or Regressed), a viewer sees "A viewer reads cases. An owner, admin or member can dismiss them." It does not show while an agent's request waits.
- The other buttons for the stage. When an agent suggests a verdict, the box shows the suggestion first, then "or decide it yourself".
- More ▾, with the other actions in three groups: Hand off (Send to webhook, Open an issue for your agent, Hand back to an agent, Write a GitHub issue yourself), Record the fix (Link a fix, The fix is live, Name a release, Link a change) and Decide (Confirm problem, Dismiss…, Mute cases like this, Exempt from mute rules, Let mute rules apply). It shows only what your role can do at the stage.
- Preview the brief, at New and Handed off, and while an agent asks. Press B.

A case at Fixed says "Fixed. When Sequential measured it, the problem had not come back after" the release, "with enough traffic to tell." For a case from your server, it says "with enough days of server traffic to tell."

A form opens in the decision box, for example Link a fix, Name a release or the reason to dismiss. One form is open at a time. On a likely-noise case, Dismiss all like this…. From 22 November 2026, it is inside the Dismiss form, and from 23 November 2026 the list of the cases opens in NOW, with the number of cases after it, for example "Dismiss all like this… (5)". See [Likely noise and other labels](#likely-noise-and-other-labels).

The Fix timeline lists what happened to the case, the oldest first: the hand-off, the fix links, the pull requests, the changes, the releases that name the case, the results, the verdicts and the mute rules. Each entry says who and when. Its line gives the milestones, for example "Handed off 5 days ago → pull request 4 days ago → release 3 days ago", then the number of entries. It leaves out a milestone that NOW or the stage pill already shows. When no milestone is left and no pull request, commit or issue is linked to the case, it says "Nothing linked yet", for example "Nothing linked yet · 2 entries". From 10 December 2026, when a link is there, for example at Fix linked, where NOW shows the link, the line gives only the number of entries, for example "2 entries". Before, it said "Nothing linked yet" there too.

On a case, Evidence lists up to 5 sample sessions, for example "5 examples from the last 7 days". A sample shows the person, how long ago the session was, the judge's reading and the moment, for example "Error at 1:24". From 23 November 2026, samples that the judge read the same way show together: one line, for example "3 sessions read alike: “…”" with the pills of the reading, then up to 3 rows of people, then "2 more like this · Show". A row shows the person, how long ago the session was and the moment, without the reading. Show adds the other sessions of the group. A sample that reads like no other shows on its own, as before. Until the readings arrive, each sample shows on its own. A session that NOW already shows, in the still or in the Steps, is not repeated in the rows. It still counts. Your own sessions read "You". Click a sample to open the session beside the case, at that moment. In place of the moment, a sample can show No recording, Recording not ready yet, Recording expired or No playable recording.

When the last 7 days hold more sessions than the samples, a button such as "Show all 12 sessions of the last 7 days" lists them. It lists at most the newest 100.

With no sample, Evidence says why. For a quiet case, it says "No sample session: they come from the last 7 days, and it last happened on" the day. For a case from your server, it says "None from a server error." For any other case, it says "No sample session from the last 7 days."

## Confirm or dismiss a case

In the decision box, owners, admins and members get two buttons: Dismiss… and Confirm problem.

| If the case is | Do this |
|---|---|
| A real problem | Click Confirm problem. A mute rule never mutes a case that a person confirmed in their latest verdict. |
| Not a problem, or a problem that you will not fix | Dismiss it, with the steps in this section. |
| A kind of case that you do not want in Open | [Mute cases like it](#mute-cases). |

To dismiss a case:

1. In the decision box, click **Dismiss…**. At stages other than New and the stages where a fix did not hold, it is under **More ▾**.

   Result: It opens Not a problem and Won’t fix, with a box for an optional reason: "Why is it not a problem? (optional, kept with the case)".

2. Optional: enter a reason, or click a chip such as **Our own test traffic**.

   Result: The chip fills the box.

3. Click **Not a problem** or **Won’t fix**.

Result: A dismissed case says who dismissed it and when, and has Reopen.

A case at Fixed has neither Dismiss… nor Confirm problem. These buttons come back when the case becomes Regressed.

Some cases carry a label:

| Label | What it means | What to do |
|---|---|---|
| Likely noise | A label, not a verdict. The case shows a sentence that says why. A case with the label still opens. | To dismiss many cases like it, see [Likely noise and other labels](#likely-noise-and-other-labels). |
| Other sites’ code | An error never seen in the own scripts of your site. It is not likely noise. | — |
| Details hidden by the browser | An error in a script from another origin that was loaded without CORS, so the browser hid its message and stack. It is not likely noise. | To see the real error, add `crossorigin="anonymous"` to that script tag and send an `Access-Control-Allow-Origin` header from that host. |

### Likely noise and other labels

On a likely-noise case, Dismiss all like this… dismisses the open cases of the same kind of noise. Each case is dismissed on its own, with the same reason. If you open another project while it runs, it stops before the next case, for example "2 of 5 cases dismissed. Stopped: You opened another project." The cases that it dismissed stay dismissed. It does not try the other cases. To undo one, click Reopen on the case.

- From 25 October 2026, `list_findings` and `get_finding` also give `noise`. It is a label, not a verdict:
  - `page_data`: a request for the data of a SvelteKit page (a path that ends in `/__data.json`) that the browser dropped before any answer. This is most often a page change or a cancelled preload.
  - `resize_observer`: the ResizeObserver loop notice of the browser. It is usually harmless.
  - `browser_injected`: an error only in code that the browser puts into the page. Such an error opens no case from 1 November 2026, so only a case that opened before that date has this label.
  - `third_party`: from 3 November 2026, an error never seen in the own scripts of your site. See From the first session in [How a case opens in detail](#how-a-case-opens-in-detail). From 24 November 2026, it is also an error that only says that an analytics or ad tool is missing (see [What never opens a case](#what-never-opens-a-case)). Such an error opens no new case, so only a case that opened before that date has this label for it.
  - `cors_masked`: from 3 November 2026, the "Script error." of the browser: an error in a script from another origin that was loaded without CORS, so the browser hid its message and stack. It can be your own script on another host, such as your CDN. To see the real error, add `crossorigin="anonymous"` to that script tag and send an `Access-Control-Allow-Origin` header from that host. From 19 December 2026, when only browsers sent the error, the title of such a case reads "An error in a script from another origin (the browser hides its details) on <page>". An older case can keep its earlier title.
  - `null`: any other case.

  A case with a `noise` label still opens. The app shows the `noise` label as "Likely noise". From 3 November 2026, a case with `third_party` shows "Other sites’ code" in its place, with the sentence "An error only in scripts from other sites, a browser extension, or with no script named, or an error because an analytics or ad tool did not load. It is usually harmless, but it matters when your page needs that script, such as a payment or sign-in widget." From 24 November 2026, the sentence names a tool that did not load. Before, it ended "never in your site’s own code." Such a case is not likely noise: the agent prompt and the counts on the Brief keep it. A case with `cors_masked` shows "Details hidden by the browser", with the sentence "The browser hid this error’s message and stack, because the script came from another origin without CORS. It can be your own script on another host, such as your CDN. Add crossorigin="anonymous" to its script tag, with a CORS header on that host, to see the real error." It is not likely noise either.

## Mute cases

You can mute kinds of cases that you do not want in Open. A muted case stays open and still counts. It leaves Open, the Brief and the count of open cases, and shows on the tab Muted. Sequential deletes nothing.

See [Product context](/docs/product-context).

1. On a case, click **More ▾**, then **Mute cases like this**.

2. Choose the cases that the rule covers.

   Result: The kind is always the kind of this case. The dialog counts the cases now, for example "3 open cases move to Muted now. New ones like them will open there, and they still count."

3. Click **Mute 3 cases**.

| Choice | Options |
|---|---|
| Page | Any page, only the page of this case, or every page under the page one level up. A page with a language part, such as `/:lang/plan`, covers every language. A rule with a page never covers a case from your server, which has no page. |
| How people came back, for a dead end only | Any way, Most came back through their browser’s history, or Most came back through the app or a page load. When most returns of this case are not known, there is also Most returns are not known. Most means more than half of the returns. |

### How mute rules work

- From 4 November 2026, you can mute kinds of cases that you do not want in Open.
- With no open case that matches, the button is Save rule. When the project has this rule already, the dialog says "You have this rule already", and the button is Edit the rule.
- Under the list, a line counts them, for example "3 muted by your rules · See the rules". With rules and no muted case, it says, for example, "1 rule · nothing muted now".
- A rule never mutes a case that someone acted on: a case that was handed off, that has a fix link or a measurement, that a person confirmed or reopened in their latest verdict, or that someone exempted from mute rules. From 5 November 2026, a confirm from an agent does not keep a case out of a rule. The dialog names each of these cases and why, for example "F-12 stays in Open: a person confirmed it" or "F-14 stays in Open: a release names it as its fix". Before 10 December 2026, it read "its fix is being checked". When someone acts on a muted case, it goes back to Open at once.
- Each time Sequential looks for problems, it checks the rules again. A new case that matches a rule opens in Muted. A case that no longer matches, for example a dead end where most people now come back in a different way, goes back to Open.
- In the list, a muted case has the pill Muted and a line such as "Muted by “Dead ends on /:lang/plan (every language) where most people came back through the browser’s history” · since 3 Nov". For 7 days, a case that went back to Open says why, for example "Back in Open: the rule was removed" or "Back in Open: someone acted on it".
- On a muted case, Exempt from mute rules (under More ▾) takes it back to Open, and no rule mutes it after that. Let mute rules apply undoes this. Before 23 November 2026, these were Keep in Open and Let rules apply. Unmute: edit the rule opens Settings › Case rules.
- Settings › Case rules lists the rules, how many cases each one mutes, and the case that it was made from. Edit changes a rule. Remove asks first. When you remove a rule, its cases go back to Open, unless another rule mutes them.
- Owners, admins and members can make, change and remove rules, and use Exempt from mute rules. From 20 November 2026, an agent connection can make and remove rules too: see [For agents and the API](#for-agents-and-the-api). From 23 November 2026, a viewer does not see these buttons, and no line about them.
- A project has at most 50 rules. Sequential refuses a second rule for the same cases: "A rule like this exists already. Edit it in Settings › Case rules."
- The [audit log](/docs/audit-log) records each change, with who made it.

## Hand off a case

Everyone on the project can copy the brief, viewers too. To read or copy the brief, click What the agent receives in the Case file, or press B. From 23 November 2026, the brief opens in a drawer on the right, with Copy brief.

From 13 November 2026, a dismissed case hands nothing to an agent. Its page does not show What the agent receives or Write a GitHub issue yourself. If you dismiss a case after a hand-off in the same visit, the prompt to paste to your agent goes too. Reopen brings the brief back. A new hand-off shows a new prompt.

### Copy the brief

From 23 November 2026, Copy brief is in the brief's drawer: click Preview the brief or press B. At the stage New, on a project with no agent webhook, owners and admins also have Copy brief in the decision box. Copy brief records the hand-off and puts the brief on the clipboard.

1. Open the case.

   Result: The decision box is beside NOW. On a narrow page, it is under the stage question.

2. Click **Copy brief**.

### Write a GitHub issue yourself

1. In the Case file, click **What the agent receives**.

2. Under **GitHub repository**, enter the repository as `owner/name`.

3. Click **Write a GitHub issue yourself**.

   Result: The issue opens in a new tab. Its title is "Fix Sequential finding F-12", and its body is the brief.

### Messages when you hand off a case

| Message | Where | What it means | What to do |
|---|---|---|---|
| "The brief is held back until its people check passes. It cannot be copied yet." | The case page | Sequential cannot check the brief for known people. Until then, Copy brief and Write a GitHub issue yourself do not work. The case and its evidence still show. | — |
| "The fix brief is not shown, because this project has more names than Sequential can check at present. Trying again does not help. For help, write to support@usesequential.com." | The case page | Sequential checks a brief for known people before it shows it. Names here are people, accounts and property names. This project has more of them than the check can take at present, so Copy brief and Write a GitHub issue yourself do not work. The case and its evidence still show. | — |
| "The clipboard is not available here." | When a copy fails | The copy failed. | — |
| "Remembered in this browser only" | GitHub repository | Sequential remembers the repository for you, in this browser only, for each project. | — |
| "Type the repository as owner/name to open an issue." | The hint under GitHub repository | Write a GitHub issue yourself is off. The hint under the field says why. | — |
| "The brief was copied: paste it as the issue body." | Write a GitHub issue yourself | The brief is too long for the link, so Sequential copied it. | — |
| "The brief was too long for the link. Copy it from the brief and paste it as the issue body." | Write a GitHub issue yourself | The brief is too long for the link, and the copy failed. | — |

To hand cases to a coding agent:

- [Hand to an agent](#hand-to-an-agent): owners and admins hand a case to their own coding agent from the decision box.
- [Let your agent resolve cases](#let-your-agent-resolve-cases): copy a prompt for your coding agent from the bar in Problems › Cases.
- [Set up the agent webhook](#set-up-the-agent-webhook): Send to webhook posts the fix brief to whatever starts your coding agent.

### What the brief holds

- From 11 October 2026, the brief in the app is the copy that an agent gets. Element text is withheld, except a click label made only of common interface words, such as "Add to cart" (from 2 November 2026), and the names, emails and phone numbers of known people are removed. See [Privacy at a glance](/docs/privacy-overview#names-emails-and-phone-numbers).
- From 15 October 2026, when an open case had no occurrence in the last 7 days, the brief says "Not seen since" the last time, "(more than 7 days). Check that it still happens before you change code." Its definition of done then says that zero occurrences after a change do not show a fix. For an agent, `list_findings` and `get_finding` give `quiet_since`: the last occurrence of such a case. For any other case, `quiet_since` is `null`.
- From 9 October 2026, the brief has a Steps before it happened section. It shows the last steps before the case in up to 2 sample sessions, sessions with a recording first, and up to 6 steps for each: the pages that the person opened, as route templates, the clicks and the form submits, the names of custom events and the errors. In the copy that a token, an agent, a webhook or a hand-off gets, a click or a form step reads "(element text withheld)", and a click case says "Element text: withheld" and masks the selector. From 2 November 2026, a click step and a click case quote the label when it is made only of common interface words, and the selector keeps its class names and ids that are made only of such words, such as `.add-to-cart`. From 11 October 2026, the brief that you copy in the app is the same copy. The text of each step is in its own quoted block, up to 60 characters, redacted and screened like every quote. The section quotes at most 1,200 bytes in all. It never shows the properties of custom events. When a session has a recording, the section links to the replay at that moment. The link contains the session id, only when the id has 8 to 64 letters, digits and hyphens.
- The brief tells an agent to call `link_fix` only when the agent's token can call it.
- From 9 November 2026, the brief ends with a Report section, the one instruction for the end of a fix. It tells the agent to name the case: "Fixes F-12" in the pull request description, and the trailer `Sequential-Finding: F-12` on the fix commit. Then it says who records the release that ships the fix. When a token recorded a release of the project's environment in the last 30 days, it says "Your release step records releases: do not call record_release." Else it tells the agent that Sequential measures the fix only after a release that names the case is recorded, and to tell you that a release step (CI or the Sequential CLI) can record it. From 10 November 2026, it also names an agent connected with the permission "record releases". From 11 November 2026 (brief@17), it also names an owner or an admin with "The fix is live" on the case's page. An agent that can record releases is told how to record it. From 14 December 2026 (brief@23), it also tells the agent to put `Sequential-Finding: F-12` in the commit message and "Fixes F-12" in the pull request, so that the release step names the case. When the release step named no case in the last 30 days, it says so, and when Sequential cannot check the release step, it says that too.
- The first lines of the brief give its screening state. If they say "screen paused, N quoted passages withheld", each quoted passage reads `[instruction-like text removed]`. Sequential could not check its allowance. Open the case again later and copy the brief again.
- From 3 December 2026 (brief@19), the brief of a case at a measured stage with a recorded fix release has one more line near the top: "A release that names F-<n> as its fix has released_at <YYYY-MM-DD HH:MM> UTC. Before you change code, check what Sequential measured since that release, with get_verification (scope findings:verify) or on the case page: the fix may already be live."

### Hand to an agent

Owners and admins hand a case to their own coding agent from the decision box. The agent opens the pull request, and you, or your agent, review it.

- When the project has no agent webhook, the button is Copy brief. Before 23 November 2026, it was Copy brief for an agent. It records the hand-off and puts the brief on the clipboard: "Brief copied. Paste it into your coding agent." If the browser refuses the copy, the box shows the prompt and the brief to copy.
- When the webhook is ready, the button is Hand to an agent. It records the hand-off, then shows a prompt to copy. From 1 November 2026, it starts with a line that names the project by its slug, for example "Use the Sequential tools on the project "shop": pass project "shop" to every call that takes a project argument." Then: "Fix Sequential finding F-12. Read its brief with get_fix_brief (number 12) and follow it, including its Report section." Copy prompt and Copy brief copy them.
- Your agent needs Sequential connected, with a token that has `findings:read`. See [Agent tools](/docs/agent-tools).
- Send to webhook is under More ▾. It appears only when the project has a webhook that is turned on, and the server can sign webhooks. From 26 October 2026, Sequential's hosted service signs webhooks.
- Sequential records the hand-off before it shows the prompt. If it cannot check all the quoted text in the brief, it sends nothing and says so. Try again in a minute.
- The server refuses another hand-off of the same case for 7 days after the last one that succeeded. Until then, the box says "You can hand it to an agent again on" a date. From 23 December 2026, on that day itself it says "today, after" a time. From 23 December 2026, a refused hand-off names the day or the time too, when the app can read it. When another request or hand-off of the case came first, it says "There is already a request or a hand-off for this case." When the app finds neither, it says "This case could not be handed to an agent just now. Try again later."
- After that date, the box offers the hand-off again. On a case with a result such as No change, the button is Hand back to an agent.
- A dismissed case, or one with a fix link, cannot be handed over. With a link, the box says "A fix is linked. Unlink it to hand the case back to an agent."
- An agent can also ask for a draft, with the tool `request_fix_draft` and a token that has `findings:draft`. The card then shows "An agent asked to take this case" with the time, and the pill Waiting on you. Owners and admins see "Approve to send it the brief." and choose Approve hand-off or Decline. Approve hand-off gives you the prompt and the brief to paste. The agent never receives the brief from this request. To record the request, Sequential prepares the brief and checks its quoted text. If Sequential cannot prepare the brief now, it refuses the request with `screen_incomplete`: "The finding's brief could not be rendered right now. Try again later." From 13 November 2026, dismissing the case ends a request that still waits, so the page shows the dismissal and no request to approve. A hand-off that an owner or admin already approved does not change. Reopen does not bring the request back: the agent asks again. An agent cannot ask on a dismissed case, also when the dismissal comes while Sequential prepares the brief: it gets 409 `dismissed`, "This finding was dismissed; a person must reopen it first." Two rare answers changed on the same day. A case that is deleted while the request is made answers 404 `not_found`, "No such finding." And when another change to the same case keeps it busy for too long, the request gets 503 `dispatch_unavailable` with a wait of 5 seconds: "The request could not be recorded right now. Try again in a few seconds." Sequential records nothing then, and the agent can ask again. A person's hand-off gets the same 503, with `Retry-After: 5`.
- `request_fix_draft` writes, so it is not on `/mcp/readonly`. claude.ai never gets `findings:draft`: it cannot be granted through OAuth.
- Members and viewers do not see Hand to an agent, the Copy brief of the decision box or Approve hand-off. They can use Copy brief in the brief's drawer. Others see "An owner or admin can approve it."
- On the case page, E hands off or approves, X declines or dismisses, and B opens the brief's drawer. A dismissed case has no B.

### Let your agent resolve cases

From 2 November 2026, a bar in Problems › Cases gives you a prompt for your coding agent, such as Claude Code or Cursor, with the Sequential connector, in the repository of your app. From 14 December 2026, the bar is under the list of cases, or under the board or the empty state. Before, it was under the header. It says, for example, "Let your agent resolve the 6 open cases · likely noise left out". From 25 December 2026, it takes only the cases that need work when you choose nothing, and it says how many it leaves out and why, for example "Let your agent resolve the 1 case that needs work · left out: 2 with a shipped fix, 3 likely noise". A case needs work when it is open, with no request waiting for approval and no hand-off in the last 7 days. The first time that you copy its brief, or that your agent gets it with `findings:link`, is a hand-off too. A case with a linked or shipped fix is left out, unless the fix did not help or could not be measured. From 9 December 2026, while New this week shows, it names the cases in that list as new, for example "Let your agent resolve the 4 new cases", or from 25 December 2026, when you choose nothing, "the 4 new cases that need work".

- Copy prompt copies the prompt at once: the cases that need work, without the likely noise. Before 25 December 2026, it was all open cases, without the likely noise. The button says "Copied" for a moment.
- Customize opens the choices: Needs work, New, All open or Selected. From 9 December 2026, when one of your own agent connections in this project is live and can read cases, the panel starts with "You're all good: your agent is connected." Otherwise it says what the agent does with the prompt. With Selected, select the cases in the list. Leave out likely noise and Leave out quiet cases each show how many cases they leave out. A quiet case is open, with no occurrence in the last 7 days. The panel shows the count and the prompt, which you can read but not edit. Its Copy prompt is under the prompt.
- The prompt names the project and the cases by number only, newest first, at most 20. It never holds a case title. With more, it says "The newest 20 of 34 cases are in the prompt."
- For each case, the prompt tells the agent to call `get_fix_brief`, find the cause in your code, fix it with a test, and do what the brief's Report section says. With `findings:link`, getting a fix brief marks the case as handed off. From 9 November 2026, the prompt is the same for every role. At the end, it asks the agent to list each case with what it did and its pull request URL, or why it left it.
- From 9 December 2026, the rows and the groups in the list have no Copy prompt of their own. To give the agent one case, choose Selected and select it. Before, each open row had its own Copy prompt for that one case.
- If you have no connection yet, the panel says "No agent connected yet? Connect your agent in Settings › Connected agents."
- If the copy fails, the panel opens so that you can select the prompt and copy it.

The pull request alone does not measure the fix. Sequential measures a release that names the case. See [Releases from GitHub: changes and case ids](#releases-from-github-changes-and-case-ids). An owner or an admin can also record the release on the case page. See [Record that the fix is live](#record-that-the-fix-is-live).

### What counts as a handoff

- Copy brief and Write a GitHub issue yourself in the app.
- Hand to an agent, Send to webhook and Approve hand-off, once Sequential has recorded the hand-off. A webhook send that fails does not count. The audit log records it as `finding.dispatched`, not `finding.handed_off`.
- A token that holds `findings:link` and gets the fix brief with the `get_fix_brief` tool, over MCP or POST `/api/agent/get_fix_brief`. From 7 December 2026, GET `/api/findings/:n` and GET `/api/findings/:n/brief` give the same brief but do not hand the case off.

These do not count: opening the case in the app, the cases list, and the `get_finding` tool. A token request that Sequential refuses, because it could not screen the brief, does not count either.

The `get_fix_brief` tool tells MCP clients that it changes data. Its `readOnlyHint` is false, its `destructiveHint` is false and its `idempotentHint` is true. Its description says that the call writes. With `findings:link`, if the case has no hand-off time yet, the call sets it to now and records `finding.handed_off` in the audit log. Only a case at the stage `new` then shows `handed_off`. Each call also records a delivery of the brief. If a write fails, the agent still gets the brief. A client can then ask you before it calls the tool. A token with `findings:read` can still call it.

Sequential keeps the time of the first handoff. The audit log records only that first handoff, as `finding.handed_off`. See [Audit log](/docs/audit-log).

### Set up the agent webhook

Owners and admins set up the webhook under Settings › Project › Where hand-offs go. Send to webhook on a case posts the fix brief there. Point it at whatever starts your coding agent.

- Only owners and admins see the section. It shows the address with its query values hidden.
- Type a Webhook address that starts with `https://`. Then click Save address. A new webhook is on. Turn off and Turn on change that.
- The line under the field reads "An https:// address on the standard port, with no user name, password, #part or IP address." For an address that Sequential refuses, it says why, for example "Use an https:// address on the standard port (443), with no user name, password or #part."
- Send a test posts a test body with no case in it, and tells you whether your webhook answered.
- New signing secret… makes a new secret after you click Make a new secret, and shows it once. The old secret stops working at once. Sequential cannot show a secret again.
- Each delivery is a POST with a JSON body of five fields: `finding`, `revision`, `template_version`, `finding_url` and `brief_markdown`, the screened fix brief. It holds no recordings, and Sequential never adds a user id or an email to it. An error message or a page path that the brief quotes can still contain one. `finding_url` is the address of the case page with its project, for example `<app address>/findings/28?project=<project id>`. Its Steps before it happened section can hold a replay link with a session id.
- Each delivery is signed. The header `X-Sequential-Signature` is `t=<unix seconds>,v1=<hex>`, where `v1` is the HMAC-SHA256 of `<t>.<raw body>` with your secret. With a new secret, the section says how your receiver checks it.
- Sequential sends once per click and waits up to 5 seconds. It does not follow redirects, and it refuses an address in a private network. A test counts too: a project can send up to 20 a day.
- If a send fails, the case says why, for example "The hand-off to your webhook failed: it did not answer in time."
- From 26 October 2026, Sequential's hosted service signs webhooks. Each project's secret comes from the server's signing key. A server without a signing key says "This server has no signing key, so it cannot post hand-offs, test the webhook or make a signing secret yet." There, cases offer only the copy.
- From 8 November 2026, beside the address, the section shows On or Off and when it was set, for example "Set 3 hours ago". Under it, one line says what the state means, and rows follow. While the webhook is on, the line is "When a case is handed to an agent by webhook, Sequential posts its brief to this address." "Posts" says "The case’s brief, its number and its link, signed with your signing secret". "Tries" says "Once. Only a 2xx answer counts as delivered; there is no retry." "Limit" says "20 posts a day (UTC) for this project, tests included".
- From 8 November 2026, while the webhook is off, the line is "The webhook is off, so a hand-off is copied as a prompt or opened as an issue instead." One row, "Posts", says "Only a test, when you send one". With no webhook, the line is "No webhook is set, so a hand-off copies the case’s brief for you to paste into a coding agent." and there are no rows.
- From 8 November 2026, on a server without a signing key, a webhook that is on shows the no-signing-key sentence as its line, with no rows. Off or with no webhook, one row, "Signing", says "Not on this server: it posts no hand-off, sends no test and makes no signing secret". In every state, the old text is behind "Read the full text ▾".

## Link the fix

1. On the case, click **Link a fix** in the decision box.

   Result: At Handed off, Link a fix is a button in the box, and the main button while the agent has not linked a fix. At other stages, it is under More ▾ › Record the fix. From 23 November 2026, the form opens in the box when you click it. Before, the form was in the Fix card of the side panel.

2. Paste the address of the pull request, commit or issue.

3. Keep the list next to it at **Auto**, or choose the kind: Pull request, Commit or Issue.

4. Click **Link**.

   Result: The link shows with a PR, Commit or Issue pill.

   **If Link stays off or cannot tell the kind**

   Link stays off until the address starts with `https://`. With Auto, Sequential tells the kind from the path of the address. If it cannot tell, choose the kind and click Link again. See [Links in detail](#links-in-detail).

To remove a link, click × next to it: in NOW at Handed off and Fix linked, else on the link's entry in the Fix timeline. From 22 November 2026, Sequential asks "Remove this link?". Click Remove, or Keep it. Before, it acted at once.

| Who | Add a link | Remove a link |
|---|---|---|
| Owner, admin, member | ✓ | ✓ |
| Viewer | — (sees the links only) | — |
| A token with `findings:link` | ✓ | — |

The form shows only on an open case.

### Links in detail

- The address must start with `https://`. It can have at most 500 characters and no control characters.
- With Auto, Sequential tells the kind from the path of the address. It ignores the query (after `?`) and the fragment (after `#`).
- A pull request is `/pull/<n>`, `/merge_requests/<n>` or `/pull-requests/<n>`. More parts can follow, for example `/pull/42/files`.
- A commit is `/commit/<sha>` or `/commits/<sha>`, with 7 to 40 lowercase hex characters. More parts can follow.
- An issue is a path that ends with `/issues/<n>` or `/-/issues/<n>`. Only a `/` can follow.
- For any other address, choose the kind in the list next to the address. Through the API, send `kind` (`pr`, `commit` or `issue`) to POST `/api/findings/:n/links` or the `link_fix` tool.
- Sequential always uses a kind that you choose. It does not compare it with the address.
- Adding the same address again changes nothing. The first link stays, with its first author.
- Sequential stores and shows a link. The server never opens the address. In the app, you can click the link to open it in a new tab.

## Record that the fix is live

From 11 November 2026, an owner or an admin can say on the case page when a fix went live. Sequential then records a release that names the case, and measures the case as for any release. You need no CI job, no token and no agent.

1. Open the case. In the decision box, click **The fix is live**. At some stages, it is under **More ▾**.

   Result: The button shows at New, Handed off and Fix linked. After Improved, No change, Worse, Regressed or Not measured, it says **A new fix is live**.

2. In **Live since (your local time)**, give the date and time when the fix went live for your users. The form starts with the current minute.

3. Optional: click **Change the name**, then type a **Release name**: "1 to 64 letters, digits or signs, no spaces." Without a name, the release gets a name from the time, for example `fix-2026-11-11-1432`. The form shows it after "Recorded as release".

4. Click **Record**.

   Result: For example: "Recorded. Release fix-2026-11-11-1432 names this case. Sequential measures it from 2 hours after that time."

- The form says: "Sequential compares the sessions in the 14 days before this time with the sessions that start 2 hours or more after it, for up to 28 days, as long as Sequential keeps the case." For a case from your server, it says: "Sequential compares how often your server reported it in the 14 days before this time with the days from 2 hours after it. It needs at least 7 days, and your server must keep sending events."
- When no browser event carries that name, Sequential measures by time. Then the box says: "Counting the sessions that started 2 hours or more after the fix went live. Nothing to do until it has enough traffic." See [Release basis and time basis](#release-basis-and-time-basis).
- At Fix linked, an owner or an admin reads: "A fix is linked. When it is live for your users, say so, and Sequential measures it." A member or a viewer reads: "An owner or admin can record that the fix is live." They have no button.
- The button does not show in the demo, for staff who view as a customer, on a case that is not open, or while an agent asks to take the case.
- The form never changes a release that is recorded. To name the case in a recorded release, use Name a release on the case page. See [Mark a release](#mark-a-release).
- If you record the same name at the same minute for a second case, the form names that case in the same release.

### Messages of The fix is live

| Message | Where | What it means | What to do |
|---|---|---|---|
| "Give the date and time the fix went live." | The fix is live | Live since is empty, or not a date and time. | — |
| "That time does not exist on that day." | The fix is live | The clock skips that time on that day, for example when summer time starts. Give another time. | — |
| "The time is later than now." | The fix is live | Give a time that is not in the future. | — |
| "This time is before the case was first seen, so it cannot be the fix." | The fix is live | Give a time no earlier than the day and time the case was first seen. The Case file shows the day: First seen. | — |
| "Release 2.4.0 (…) already names this case and is not earlier. Sequential measures against the latest release." | The fix is live | A release at this time or later names the case. Give a later time. | — |
| "A release name is 1 to 64 letters, digits or signs, with no spaces." | The fix is live | Change the name. | — |
| "Release 2.4.0 exists already, recorded for …. Name this case in it under “Name a release”, or change the name." | The fix is live | A release with this name is recorded at another time. The form does not change it. | — |
| "Release 2.4.0 was retracted. Record it again on its page, or change the name." | The fix is live | A person retracted a release with this name. “its page” links to the release page. | — |
| "Sequential reads this time as in the future. Check the clock of this computer." | The fix is live | Sequential refused the time. The clock of your computer is likely wrong. | — |
| "The releases could not be read." | The fix is live | Sequential could not read the releases that name the case, so the form sends nothing. Click Try again. | — |
| "Release 2.4.0 is recorded. This case is not named in it yet." | The fix is live | The release is recorded, but naming the case failed. Click **Name this case in it**. Close keeps the release. | — |
| "It last happened on …, more than 14 days before this time. Sequential compares the 14 days before the time, so it would probably have nothing to compare. Give the time the fix went live." | The fix is live | A warning: the result would likely be Not measured. The button then says **Record anyway**. | — |
| "It happened again after this time (last on …). Sequential counts that against the fix." | The fix is live | A note. Record still works. | — |
| "The 28 days after this time are over. Sequential gives its answer at once and counts no later session." | The fix is live | A note. Record still works. | — |

## Mark a release

A release marker tells Sequential that you shipped a version, and which cases it is for. From 11 November 2026, an owner or an admin can also record one on the case page, with no token. See [Record that the fix is live](#record-that-the-fix-is-live).

Record the marker with POST `/api/releases`. Name the cases in `finding_ids`, for example `["F-12"]`. The token needs the `releases:write` scope, for example a project access token (`sq_pat_…`) with that scope. An agent can use the `record_release` tool. From 10 November 2026, an agent connected through claude.ai or ChatGPT can use it too, when an owner, an admin or a member chose Full access or ticked "Record releases" for it. See [Connect claude.ai](/docs/connect-claude-ai#the-consent-page).

Sequential checks each release that an agent records, from an agent connection or from an access token marked for an agent. A CI token gets none of these checks. One call names at most 5 cases. Each case must be an open case of this project. It must have opened at or before the release time. It must not have come back after its last fix. An agent cannot name a case again that a person removed from this release. One case that fails refuses the whole call, for example with "F-12 is not a case in this project." Sequential screens the title, the notes and the change list. It drops a text that fails the screen, and the answer lists it under `adjusted`. Daily limits apply to each agent and to each project. See [Limits](/docs/limits).

In CI, install the package `@usesequential/release-cli` (Node.js 18 or later). Its command is `sequential-release`, for example:

```text
npx @usesequential/release-cli --version <v>
```

In GitHub Actions, you can use `usesequential/release-action@v0` instead. It runs the same command with no npx. See [Without npx: the GitHub Action](/docs/cli#without-npx-the-github-action).

`SEQUENTIAL_RELEASES_TOKEN` is required. It is a project access token (`sq_pat_…`) of one project, with the `releases:write` scope. Always pass it from a secret store. See [The sequential-release command](#the-sequential-release-command).

Use a build id as the version, such as the commit sha or the number of the CI build. Do not use a branch name or the title of a pull request. Use the same name that your browser SDK sends as its release.

With the Sequential SDK, add `data-release` to the tag, for example `data-release="2.14.1"`, or call `sequential.register({ $release: '2.14.1' })` on each page load, so that every event carries the release name. See [Sequential SDK](/docs/sequential).

Sequential shows the version of a recorded marker to your team as the name of the release, and to agents when a person or your CI recorded it, for example in "It came back on fe@3 in 4 sessions.". So do not put text there that a person outside your team can set.

When a marker names no environment, it gets the project's environment.

On Vercel, run the GitHub Action on `deployment_status`, with the setup in [Releases from GitHub: changes and case ids](#releases-from-github-changes-and-case-ids).

The `sequential-release` command and its GitHub Action read the cases from trailer lines in your commit messages, and name them in the marker. A trailer alone does not name a case: when you send POST `/api/releases` yourself, name the cases in `finding_ids`.

A trailer looks like this:

```text
fix: debounce the retry loop

Sequential-Finding: F-12
```

One commit can name several cases, for example F-12, F-14 and F-19:

```text
Sequential-Finding: F-12, F-14 F-19
```

For one repository with several projects, write the project key before the number, for example `Sequential-Finding: web#F-12`.

> **Recording a version again**
>
> If you record a version again for the same environment, the new marker replaces the old marker: its time, its texts and, if you send one, its commit. Before 16 December 2026, a call without a commit removed the stored commit. From 16 December 2026, a call with another commit starts the checks of the cases that the release names again from nothing, and a time that is not later than the old marker's becomes the time of the call. Sequential tells sessions apart by version and time, not by commit. If you reuse a version, sessions of the older build can still count after the new time. To keep builds apart, give each build its own version. From 6 November 2026, it keeps the cases that the old marker names and adds the new ones after them. Together they can be at most 50: Sequential refuses a call with more, and cuts nothing. Only a person removes a case from a release, in the app. From 10 November 2026, a token or an agent connection cannot record a version that a person retracted: Sequential refuses with "A person retracted this release." From 10 November 2026, an agent that a member connected cannot replace a version that your release pipeline or a person recorded. Sequential refuses, for example with "Version 2.4.0 was recorded by your release pipeline or by a person. An agent that a member connected cannot change it. Ask an owner or an admin." An agent that an owner or an admin connected can replace it. See [Changes](/docs/changes). Without `released_at`, the new marker gets the time of the call, so the marker moves.

### Name a case in a release on its page

From 9 November 2026, the case page lists the releases of the project's environment that name the case, the newest first. From 23 November 2026, they are lines in NOW from Fix linked. At Fix linked with no such release, NOW says "No release in production names this case yet." The name of your project's environment replaces production. At New and Handed off, and on a dismissed case, each release that names the case is an entry of the Fix timeline. From 16 December 2026, a release that went live before the case was first seen is listed too, with "It went live before this case was first seen, so it cannot hold the fix: Sequential does not measure this case against it." When every release in NOW is such a release, an owner or an admin also reads the sentence about The fix is live. Before, the list was the card Releases that name this case, under Fix. From 12 November 2026, a dismissed case does not ask for a release. It has no Name a release, and an owner or an admin can still click Remove from this release. With no such release, the measurement is not shown either. From 22 November 2026, the measurement shows on a case only when it has something to say: a result, a release that names the case, a fix link that counts, or that Sequential could not check the releases. It no longer says "No release names F-12 yet." Reopen brings them back. From 11 November 2026, an owner or an admin also reads, for example: "When the fix is live, use “The fix is live” on this page."

Only an owner or an admin can change the list. A member or a viewer sees the list without buttons. The demo, and staff who view as a customer, see no buttons either. A token cannot use these buttons: an agent or your CI names cases when it records the release.

- To name the case in a release: click Name a release in the decision box. At stages other than Fix linked, it is under More ▾. Choose the release in Release to name, then click Name. The list offers only releases of the project's environment that went live since the case was first seen and do not name the case yet. The form says "Sequential measures this case against the release you name."
- To remove the case from a release: click Remove from this release, on the release's line in NOW from Shipped, else on its entry in the Fix timeline. Sequential asks "Remove this case from release 2.4.0?" Click Remove, or Keep it to change nothing. "Sequential stops measuring this case against it."

After a change, Sequential usually measures the case again at once. In a project with a lot of traffic, it does so in an hourly check, so it can take an hour or more. The page then says, for example, "Release 2.4.0 names this case now. Sequential measures it again." or "Release 2.4.0 no longer names this case."

From 10 November 2026, the page lists every release of the environment that names the case, also an older one. A retracted release is not listed. The choices under Name a release come from the newest 100 releases. When there are 100 or more, the form says "The choices come from the newest 100 releases."

Sequential refuses a change, with these words:

- "This release came before the case opened, so it cannot hold the fix."
- "Only a release in production can name this case, because Sequential measures fixes only there." The name of your project's environment replaces production.
- "This release already names 50 cases, the most it can."

### Release marker fields

From 1 November 2026, a marker can also say what shipped, in words for a person. All three are optional:

| Field | What it holds | Limit |
|---|---|---|
| `title` | One line, for example "Clearer checkout errors" | 120 characters |
| `notes` | The release notes, as plain text or Markdown | 4,000 characters |
| `changes` | The pull requests or commits that the release ships. Each has a `title` (one line, 200 characters), a `url` (https only) and a `number` | 50 items |

- Sequential never refuses a release because of these texts. It removes control characters, masks text that looks like a secret, such as a token, an email address or a card number, and cuts a text that is too long at its limit. The text stays masked when it is stored.
- It drops a link that is not https or that holds a user name or a password, and a change without a title. Sequential does not open the links.
- From 11 November 2026, a person who is signed in to the app can send `only_new: true` to POST `/api/releases`. Sequential then refuses a version that is stored, also a retracted one: 409 `release_exists`, with the stored `released_at` and `retracted`. Sequential does not read `only_new` from a token.
- The answer of POST `/api/releases` has the stored marker. When Sequential changed a text, `adjusted` lists each field and what it did: `cut`, `masked`, `dropped` or `cleaned`.
- From 12 November 2026, when an agent records a release and Sequential replaces a person's name with `[person]`, `adjusted` lists that field with `what: "masked"` and `reason: "person"`: `/title`, `/notes` (one entry for all the notes) or the title of a change, such as `/changes/0/title`. A link with a name in it is not stored: `adjusted` lists it as `dropped`. It names the field, never the text. The answer of `record_release` has `adjusted` too.
- The answer of `record_release` has the ids and counts only (`has_title`, `has_notes`, `changes_total`), not the texts.
- Each marker has a `group_key`. Markers with the same environment, the same commit and the same day (UTC) have the same key. Without a commit, the key is the version. The API never merges or hides a marker.

### The sequential-release command

Run the command with npx, for example `npx @usesequential/release-cli --version <v>`. In GitHub Actions, use `usesequential/release-action@v0`, which is on the [GitHub Marketplace](https://github.com/marketplace/actions/sequential-release). You can also send the marker yourself with POST `/api/releases`.

There are two ways to record a release from CI. On GitHub, for example on the deployment events of Vercel, use this command or its Action: they read the merged pull requests and "Fixes F-12" from GitHub. In any other CI, use either. `sequential releases record` takes the cases that you name with `--finding F-12`.

From 7 November 2026, the [Sequential CLI](/docs/cli) (`npx @usesequential/cli`) does both. Its `releases record` takes the options of this command: `--github-changes` reads the merged pull requests and "Fixes F-12" from GitHub, and `--range` reads the trailer lines from git.

`sequential-release --version <v> [--environment <e>] [--commit-sha <sha>] [--released-at <iso>] [--title <t>] [--range <prev..HEAD> | --github-changes [--base auto|<sha>]] [--project-key <key>] [--findings all|qualified] [--host <url>]`

- The command never reads `SEQUENTIAL_TOKEN`.
- Without `--host` or `SEQUENTIAL_API_URL`, the command sends to `https://api.usesequential.com`. Set one only for a server that you run yourself. The address must use `https://`. Only `localhost` and `127.0.0.1` can use `http://`.
- `--version` is required. Use the same name that your browser SDK sends as its release. See [Release basis and time basis](#release-basis-and-time-basis).
- Without `--environment`, the marker gets the project's environment. Without `--released-at`, the release time is now.
- `--range` is a git range, for example `v1.2.0..HEAD`. A base of all zeros, as on a first push, reads only the head commit.
- `--commit-sha` is the deployed commit. `--sha` is the same option.
- `--github-changes` reads the release from the GitHub API, with no checkout. It needs `--commit-sha`, and `GITHUB_TOKEN` and `GITHUB_REPOSITORY`. Use `--range` or `--github-changes`, not both.
- On success, it prints for example "Recorded release v1.3.0 (2 cases: F-12, F-14)" or "Recorded release v1.3.0 (no cases named)". With `--github-changes`, it adds the count of changes, for example "; 3 changes since 3f2a9c1".
- On a refusal or a network error, it prints the error and exits with 1. It never follows a redirect, and it never prints the token.

The GitHub Action takes the same values as inputs: `version`, `environment`, `sha`, `released-at`, `title`, `range`, `github-changes`, `base`, `project-key`, `findings`, `github-token`, `token` and `api-url`. Only `version` and `token` are required. `github-token` is the token of the workflow by default.

### Releases from GitHub: changes and case ids

With `--github-changes` (in the Action: `github-changes: 'true'`), the command reads the GitHub API. The workflow needs the permissions `deployments: read`, `contents: read` and `pull-requests: read`.

1. The previous release. On a `deployment_status` event, it is the newest earlier deployment in the same GitHub environment whose newest status is `success`, of another commit. On a `push` event, it is the `before` commit of the push. You can give a commit with `--base <sha>`.
2. The commits from the previous release to this one. GitHub lists at most 250. With no previous release, only this commit.
3. The merged pull requests of the 100 newest commits. Each one counts once, at most 50. They go to the release as its changes, with title, link and number.
4. The case ids: `Sequential-Finding: F-12` lines in the commit messages, and "Fixes F-12" in pull request titles and texts. These words also count: fix, fixed, close, closes, closed, resolve, resolves and resolved. A list such as "Fixes F-3, F-4 and F-5" counts too. At most 50.

If a GitHub read fails, the command prints one line and records the release without changes and without case ids from GitHub, for example "GitHub: could not compare bbbbbbb...aaaaaaa (HTTP 404); the release is recorded without changes or case ids from GitHub."

On Vercel: Vercel deploys with its own GitHub App, so no workflow of yours runs the deploy. Run the Action on `deployment_status`, only when the state is `success` and the environment starts with `Production`. Set `version` and `sha` to `github.event.deployment.sha`, the full commit sha. Set the SDK's release to the same sha. See [Release basis and time basis](#release-basis-and-time-basis).

One repository, several projects. A case number belongs to one project: `F-12` can exist in each of your projects. Write the project key before the number, for example "Fixes web#F-12, app#F-3" or `Sequential-Finding: web#F-12`.
- With `--project-key web`, only `web#` ids count for this release. An id with no key does not count. To count both, set `--findings all`.
- With no `--project-key`, ids with no key count, and ids with a key do not.
- A key is letters, digits, `.`, `_` and `-`, up to 64 characters. Case does not matter.

## Read the result

The case's page shows the measurement for the newest release that names the case. From 26 December 2026, there is one exception: a case that was already Fixed or Quiet since the fix keeps the earlier result, as long as Sequential does not find that the problem happened again. See [The stages](#the-stages). It is below **How often**, in the part that this help calls NOW. The question at the top is then, for example, "Did the fix work?", "What the fix did" or "The fix did not hold. What next?".

A release’s page counts what happened to the cases it named, such as fixed (held, still watched, incomplete watch or came back), improved, no change, worse, still measuring and not measured. A result that Sequential shows but does not count, for example one measured before Sequential tracked builds, is listed apart as not counted. A fix held when no new occurrence came in the 30 days after Sequential measured it as fixed. When Sequential could not read all of the 30 days after a fix, or changed how it counts the problem during them, its watch is incomplete, and the release’s page does not call it held. Agents read the same counts in list_changes and get_change, as release.fix_outcomes.

### Before the first measurement

| Message | Where | What it means | What to do |
|---|---|---|---|
| "No release names F-12 yet. Sequential measures a fix once a release names it." | The case page, in NOW | Before 22 November 2026: no marker for the project's environment names the case. A marker for another environment does not count. From 22 November 2026, the page does not show this line: Did the fix work? stays hidden until a release since the case was first seen names the case. | Name the case in `finding_ids` of the marker. Check the `environment` that your CI job sends. An owner or an admin can also click **The fix is live** on the case page. See [Mark a release](#mark-a-release). |

After the first measurement, NOW shows:

- One sentence that says what the rate did. From 22 November 2026, it has no stage pill: the decision box shows the stage.
- When both windows were counted, two bars with the Before and After rates on one scale, each with its percent.
- From 9 November 2026, on a case counted in sessions whose summary at the top already shows the before and after bars, NOW shows the stage in words in place of its own bars, for example "The rate fell since the fix, but not to zero." From 22 November 2026, it shows neither: the bars at the top say it. From 8 December 2026, these bars are under the chart of How often: Before 2.4.0 and After, each with its count of sessions, for example "12 of 300 sessions". When How often cannot show its chart, NOW shows its own bars and its sentence.
- How many sessions it needs after the release. From 22 November 2026, only while Sequential still measures, or once enough sessions came. From 23 November 2026, a meter shows it, for example "To call it · 80 of 120 sessions".
- A line that says these are counts, not causes, and how long ago Sequential computed them.
- The release that names the case, as a link, for example "Release 2.4.0 · Nov 19 · Faster checkout →". The title is the release's own title, when it has one.

The measurement compares two groups of sessions. Other changes can move the rate too, for example another release or a change in traffic. NOW lists the ones that Sequential can see. It cannot see all of them.

### Messages about the result

| Message | Where | What it means | What to do |
|---|---|---|---|
| "A fix is linked. Sequential measures it once a release in production, released since the case was first seen, names this case: your release step, your agent, or an owner or admin in Sequential can record it." | The case page, in NOW | Before the first measurement: a pull request, commit or issue link is on the case. | Record the release with the case in `finding_ids`. From 10 November 2026, an agent connected through claude.ai or ChatGPT can record it with `record_release`, when "Record releases" was ticked. From 9 November 2026, an owner or an admin can also name the case in a recorded release, under Releases that name this case. From 11 November 2026, an owner or an admin can click **The fix is live** on the case page. See [Record that the fix is live](#record-that-the-fix-is-live). |
| "Release v1.4.0 claims to fix it. Measuring starts with the next sessions." | The case page, in NOW | A release marker names the case. Sequential has not measured that release yet. | — |
| "Sequential could not check the releases just now." | The case page, in NOW | Before the first measurement: Sequential could not read the release markers. So it does not say that no release named the case. If Sequential cannot read the markers but has a stored result, it shows that result. | Reload the page. |
| "Before fe@2: 12 of 300 (4%) sessions hit it. After: 0 of 150 (0%)." | The case page, in NOW | An example of the one sentence in NOW, after the first measurement. It says what the rate did. From 22 November 2026, no stage pill is next to it, and NOW leaves it out when the before and after bars show above it: from 8 December 2026, under the chart of How often. | — |
| "Counts, not causes: this says what changed, not why. Computed" | The case page, in NOW | The last line of the result. Then how long ago. | — |
| "Release fe@2 · Nov 19 · Faster checkout →" | The case page, in NOW | The line of the release that names the case, a link to the release. From 23 November 2026. Before, the link said "Release fe@2: the cases it named and what else changed around it". | — |
| "To call it · 80 of 120 sessions" | The case page, in NOW | The result is Measuring. The meter gives the count so far and the count needed. Before 23 November 2026, it said "80 of 120 sessions needed after the release to call it." | — |

| Result | What it needs |
|---|---|
| Measuring | Not enough sessions after the release yet. The card gives the count so far and the count needed. |
| Fixed | No session after the release had it, and enough sessions came: at least 3, and at least 6 divided by the rate before. For example, with 12 of 300 before (4 %), 150 sessions. |
| Improved | Enough sessions came. The rate after is lower than before, and the 95 % interval of the change is wholly below "no change". |
| No change | Enough sessions came. The 95 % interval of the change includes "no change". |
| Worse | Enough sessions came. The rate after is higher, and the 95 % interval is wholly above "no change". |
| Regressed | After Fixed, a session had it again within 30 days. For a case from your server, also after Quiet since the fix. |
| Not measured | Sequential could not compare the two windows. The sentence says why. |
| Quiet since the fix | Only for a case from your server. See [A case from your server](#a-case-from-your-server). |

Improved, No change and Worse are decided once, at the first run with enough sessions. Regressed and Not measured are final for that release. Fixed is final after 30 days with no session that had it. When Sequential could not read all of those 30 days, or changed how it counts the problem during them, Fixed is final too, with an incomplete watch. Quiet since the fix is not final.

Before you trust a result, read:

- [When results become final](#when-results-become-final)
- [How many sessions are needed](#how-many-sessions-are-needed)
- [The before and after windows](#the-before-and-after-windows)
- [Notes under the rates](#notes-under-the-rates)

From 25 December 2026, the Brief says under Needs you which results are new since your last visit, for example "New fix results since Friday: F-5 came back · F-1 fixed". It names up to three cases. The day or time is your last visit, not when a problem came back.

The line shows only four results: came back (Regressed), got worse, no change and fixed. It leaves out a fixed result that Sequential does not count, a muted case, and a result whose time Sequential does not know. A visit counts when the Brief was open for 5 seconds. Your browser keeps the time of your last visit, for each project. So the same result can show again in another browser, and there is no line on your first visit.

### A case from your server

From 25 October 2026, Sequential also measures a fix for a case whose occurrences all came from your server. Such a case has no sessions to count, so Sequential counts occurrences and days. A day is 24 hours from the start of the window.

- Before: from the first occurrence of the case, at most 14 days before the release, up to the release.
- After: from 2 hours after the release, for at most 28 days, as long as Sequential keeps the case. The 2 hours leave out old servers that still run during a deploy.
- Fixed: no occurrence for at least N days, and your server sent events to Sequential on at least N of those days. N is 7, or 6 × the days on which your server sent events before the release ÷ the days on which the error happened before the release, if that is more. The days on which your server sent events before the release count as at least 7. If this is not met by day 28, the result is Not measured. So a server that sends nothing never reads as fixed.
- Quiet since the fix: from 4 November 2026, when N is more than 28, no occurrence came in the 28 days after the release, and your server sent events on each of the 28 days. The error happened too rarely before the release for 28 days to prove a fix. So this is not Fixed: the case stays on Open, and the agents do not see it as `confirmed_fixed`. If your server did not send events on one of the 28 days, the result is Not measured. The card says, for example, "No occurrence in the 28 days after backend@41, and your server sent events on all 28. Before it, it happened on 1 of 6 server days: too rare to prove fixed (that needs 42 days). Still watched: if your server reports it again, this case shows it came back."
- Improved or Worse: from day 7, when the 95 % interval of the occurrences per day after the release ÷ before is wholly below or above 1.
- No change: only at day 28, when the interval still includes 1. Until then, the result stays Measuring.
- Not measured: for example, the error did not happen before the release, so there is nothing to compare.
- Regressed: an occurrence within 30 days after Fixed. After Quiet since the fix, Sequential keeps watching your server for as long as the case is open, and one occurrence from your server makes the result Regressed. The card then says, for example, "It was quiet after backend@41, then it came back."
- The days on which your server sent events count all the server events of the project, also from other processes.

The fix brief of such a case states the same rule in Definition of done. In Did the fix work?, the bars show the occurrences a day before and after the release, for example "2.9 a day", with "40 in 14 days" under them. While nothing came back, a meter counts the quiet server days toward N, for example "Quiet server days: 3 of 7." The sentence counts occurrences and days, not sessions. Agents get the numbers from `get_verification`, in `server`: `days`, `occurrences`, `people`, `error_days` and `server_days` for before and after, and `needed_days`, `min_days`, `max_days` and `rate_ratio`.

### The before and after windows

Each window counts the sessions that had an event on the case's page, and from 4 November 2026 also the sessions in which the case occurred during the window. So an error at page load, which comes after the page view, can be measured too. A session is affected if the case occurred in it during the window. For a failed request, the page is the page where the failure happens most.

| Window | Which sessions | When |
|---|---|---|
| Before | All sessions on the page | From 14 days before the release to the release. If the case was first seen later, the window starts then. |
| After, release basis | Sessions that carry the fix release. From 4 November 2026, also every other session that started 2 hours or more after the release: on a later release, on a release with no marker, or with no release name. A session that also carried an older release never counts. | Sessions on the fix release: from 1 day before the release. Other sessions: from 2 hours after it. Both to 28 days after the release. |
| After, time basis | Sessions that started 2 hours or more after the release | From 2 hours after the release to 28 days after it |

- Sequential counts the before window once, at the first measurement. After that, the count does not change, unless Sequential changes how it finds that kind of problem. Then it counts the before window again with the new rules, so that the two windows use the same rules. If the before window then starts earlier than the project keeps the data, the result is Not measured.
- On the release basis, a session that also carried an older release, for example a tab left open across a deploy, never counts. An older release is one with a marker, for the same environment, from before the fix release. A release with no marker is not an older release. Before 4 November 2026, the after window counted only the sessions that carried the fix release and no other release.
- The release basis starts 1 day before the marker. A session can carry the new release before the marker arrives.
- No window reads the last 2 minutes. Events take up to about a minute to become visible.

The sentences say what the rate did, for example "Before fe@2: 12 of 300 (4%) sessions hit it. After: 0 of 150 (0%)." They never say that the release fixed or caused anything.

### Release basis and time basis

- Sequential uses the release basis when any event carried the release name, from 1 day before the release. The name must match the marker's version exactly. For example, a short commit sha and the full commit sha are two different names.
- Only events from the browser count. The `release` option of the [backend SDK](/docs/backend-sdk) puts the build of your server on its events. Sequential does not use it to choose the basis or to count sessions.
- For how the Sequential SDK sends the release name, see [Mark a release](#mark-a-release).
- On Vercel: record the release with the full commit sha of the deployment as its version. In the SDK, set `release: process.env.NEXT_PUBLIC_VERCEL_GIT_COMMIT_SHA`. In the settings of the Vercel project, turn on Automatically expose System Environment Variables.
- Otherwise it uses the time basis.
- Once a measurement is on the release basis, it stays on it.
- Until the result is final, a measurement on the time basis moves to the release basis once your events carry the release name.
- From 11 November 2026, when the time of a release moves by 1 second or more, Sequential measures the cases that it names again from the new time, also a result that was final. This happens when a person corrects the time on the release page, and when your CI or an agent records the same version again with another time. A post without a time records the time of the request, so a CI job that records the same version again without a time moves the time too. After a correction on the release page, Sequential usually starts to measure at once. In a project with a lot of traffic, or after a post from CI or an agent, it measures in an hourly check, so it can take an hour or more. See [Changes](/docs/changes).

### How many sessions are needed

The needed count is the number of after-window sessions that Sequential needs to tell. While the result is Measuring, NOW shows it, for example "To call it · 80 of 120 sessions".

- While no session after the release had it: at least 3 sessions, and at least 6 divided by the rate before (the rule of three). For a rate before of 4 %, this is 150.
- Once a session after the release had it: the number that a two-proportion test needs to show the rate halved, at 95 % and with 80 % power.
- Improved, No change and Worse use a 95 % interval of the rate after divided by the rate before (Katz). No change means that the interval includes 1.

### Why a result is Not measured

| The card says | Why |
|---|---|
| "It did not happen before fe@2, so there is nothing to compare." | No session in the before window had it, or no session reached the page. The before window is the 14 days before the release. If the case was first seen later, the window starts then. |
| "The sessions before fe@2 are older than Sequential keeps, so there is nothing to compare." | Some of the data that the before window needs is no longer kept. |
| "The sessions after fe@2 are past what Sequential keeps, and there was no verdict before they went." | Some of the data that the after window needs is no longer kept. |
| "Four weeks after fe@2, there were too few sessions to tell whether it worked." | 28 days passed, and there were too few sessions before the release or after it. From 9 December 2026, the card says this only when it does not have all the numbers, such as the number of sessions needed. Before 2 January 2027, it said "too few sessions came", also when the sessions before the release were too few. |
| "Four weeks after fe@2: 40 of the 120 sessions needed came, and none had it. It was rare before (3 of 900), so showing that it at least halved takes 120 sessions without it." | From 9 December 2026, with the counts: 28 days passed, too few sessions came, and none of them had the problem. |
| "Four weeks after fe@2: 40 of the 120 sessions needed came. 2 had it, against 3 of 900 before: too few to tell whether it halved." | From 9 December 2026, with the counts: 28 days passed, too few sessions came, and some of them had the problem. |
| "No session has reported release fe@2 yet, so Sequential does not measure it yet. It checks every hour until 28 days after the release, as long as Sequential keeps the case." | From 10 November 2026: an agent recorded the release, and your project's sessions report releases, but no session has reported this version since one day before the release. The version is likely not the string that your app sends as its release. A release that your CI or a person recorded is still measured by time. |

- Not measured is final for that release, except for a release that no session has reported yet: Sequential checks it every hour, and measures the fix if sessions report the version within 28 days of the release. A newer marker that names the case starts a new measurement.
- When Sequential did not read a window, it never shows the window as 0.
- Sequential measures a window only while the data that it reads is still stored. It checks the data that is really stored, not the current retention setting. For exceptions and failed requests, it reads the events and the replay data, so the shorter of the two periods decides. For the other kinds, it reads only the events.
- In a project made before 29 September 2026, Sequential does not measure a window that starts before 30 September 2026. It has no record of which data those days hold. If the server sets a [retention limit](/docs/retention-and-deletion#a-server-wide-limit), a daily run deletes a case, with its verdicts, links, verification results and hand-off records, once it was last seen more than the organisation's events retention period plus 8 days ago. That period is the period in force now, under the limit. See [Retention and deletion](/docs/retention-and-deletion).

### Notes under the rates

| Note | When it shows |
|---|---|
| "Release fe@3 also shipped on 12 Oct." | Another marker for the same environment came after the fix release, inside the after window. The card reads up to 50 markers. From 3 November 2026, releases of one commit show as one entry, such as "Release ca26443 (www, next) also shipped on 30 Oct.". With 2 or more entries on one day, the note says, for example, "11 other releases also shipped on 30 Oct.", and Show them lists them. |
| "The mix of traffic moved (20% → 45%)." | The share of all sessions that reached the page changed by more than half, up or down. |
| "Traffic is low: about 30 sessions a week, 120 needed to tell." | In the before window, fewer sessions a week reached the page than the needed count. |
| "It came back on fe@3 in 4 sessions." | From 4 November 2026, on the release basis, sessions in the after window had the problem. Each of these sessions counts under the newest release that it carried. The fix release is left out. The card names a release only when it has a marker for the same environment, and at most 10 releases. "It came back in 3 sessions on releases with no marker, or no release name." counts the other sessions together. "It also came back on 2 more releases (5 sessions)." counts the marked releases after the first 10. |

A note never changes the result. Sequential does not say what moved the rate.

### When results become final

- Improved, No change and Worse are decided once, at the first run with enough sessions. They are then final for that release.
- Fixed starts a regression watch of 30 days. Every run, Sequential looks at the sessions on the page since the confirmation.
  - On the release basis, every session counts, except a session that carries an older release. An older release is one with a marker, for the same environment, from before the fix release. Examples are a stale tab or an app that was not updated. A release with no marker counts.
  - On the time basis, every session counts.
  - If one of these sessions had it, the result becomes Regressed. The history says "came back", with the release when Sequential has one.
  - After 30 days with none, Fixed is final.
  - When Sequential could not read all of those 30 days, or changed how it counts the problem during them, Fixed is final too, with an incomplete watch. The release’s page does not call it held.
- Regressed and Not measured are final for that release.
- Quiet since the fix, for a case from your server, is not final. Sequential watches it for as long as the case is open. See [A case from your server](#a-case-from-your-server).
- A newer marker that names the same case starts a new measurement. The card always shows the newest one.

### When Sequential measures

- The job runs about once an hour.
- It measures only open cases. A dismissed case is not measured.
- It measures only projects where case detection is switched on.
- It measures only the newest marker, for the project's environment, that names the case.
- One run measures at most 200 cases over all projects. From 25 December 2026, the cases that are due for the last look of their 30-day watch go first, then the cases that Sequential has not tried yet, then the cases tried longest ago. A case whose last try failed goes to the end, also when it is due.
- A marker less than 2 minutes old waits for the next run.
- If a run fails, the case page keeps the last result and says "The last measurement failed; it retries on its own."

### Archived projects

- While a project is archived, Sequential does not look for cases in it and does not measure its cases.
- Its tokens stop working.
- The app opens only live projects, so you cannot open the cases of an archived project.
- Sequential still deletes old cases, with their results, on the same schedule as in a live project. See [A server-wide limit](/docs/retention-and-deletion#a-server-wide-limit). Until then, a final result does not change. After the project is restored, measuring starts again for the other cases. If a window has aged out of [retention](/docs/retention-and-deletion) in the meantime, the result is Not measured.
- The 30-day regression watch of a Fixed result keeps counting while the project is archived. Sequential does not look at the sessions of that time.

## Where cases come from

Sequential looks for five kinds of problems in your events: Error, Failed request, Dead click, Rage click and Dead end.

| Way | Which problems | When it opens |
|---|---|---|
| From the first session | A JavaScript error in your own code, or a request that fails with a server error (5xx) or a network failure, such as a timeout | The first session it happens in. One session of one person is enough. |
| From your server | An error that your server sends with the [backend SDK](/docs/backend-sdk) | Its first occurrence, also when it is in no browser session |
| When it repeats | A rage click, a dead click, a dead end, or a request that fails with another status, such as 404 | At least 3 sessions, of at least 2 different people, in the last 7 days. For a dead end, the sessions that came back through the browser’s history, not in a loop, count only toward a higher bar. |

Judgments never create a case. Some problems never open a case, for example most errors from browser extensions or a request that the page cancelled.

### How a case opens in detail

Sequential opens a case in one of two ways:

- From the first session. A JavaScript error (Error) in your own code, or a request that fails with a server error (5xx) or a network failure, such as a timeout, opens a case from the first session it happens in. One session of one person is enough, an anonymous person too. Until it repeats in 3 sessions from 2 people, its fix brief says "Opened from its first session", and the agents' `first_session` is `true`. From 3 November 2026, an error is in your own code when one of its occurrences ran in a script from the site of the page, that is the same domain or one of its subdomains, or from a host in Allowed origins. An error from your server is always your own code. From 4 November 2026, an error that says the browser could not load a part of your own code, such as "Importing a module script failed." or "Loading chunk 12 failed.", counts as your own code too. It most often comes after a release that removed a file that an open page still needed. An error only in scripts from other sites, such as a CDN or an ad or social script, or with no script named, such as `[native code]`, opens a case only when it repeats, as in When it repeats. Agents see such a case with `noise: "third_party"` in `list_findings` and `get_finding`. An open error case that is not in your own code gets that label when it happens again.
- From your server. An error that your server sends with the [backend SDK](/docs/backend-sdk) opens a case from its first occurrence, also when it is in no browser session. Until it repeats, its fix brief says "Opened from its first occurrence: an error from your server opens a finding at once." In the list and on the case, its page reads "your server". Its sample sessions are browser sessions only, so a case with only errors in no browser session shows "None from a server error." under Evidence. An error in no browser session counts in the people and occurrences of the case, not in its sessions. From 25 October 2026, Sequential measures a fix for a case from your server by its occurrences, not by sessions. See [A case from your server](#a-case-from-your-server). Agents read `sources`: `browser`, `server` or both.
- When it repeats. A rage click, a dead click, a dead end, or a request that fails with another status, such as 404, opens a case when the same problem happened in at least 3 sessions, of at least 2 different people, in the last 7 days.
- Repeated taps on something that is not a control. From 25 November 2026, a rage click case needs more when each of its rage clicks in the last 7 days was on something that is not a control, such as a picture, a block of text or a card: at least 10 people, and at least 0.1 % of the sessions that visited the page. Not a control means that the element is not a link, a button or an input, and that the session has no click on the element itself from 1 second before the rage click to 10 seconds after it. Sequential takes the element from the tag in the event, or from the end of its selector when the event has no tag. When neither names an element, the rage click counts as before. When Sequential cannot count the sessions that visited the page, it does not check the 0.1 %. From 17 December 2026, such a case still needs the 10 people then. Before, it opened at 3 sessions of 2 people. A case that is already open stays open, and its counts update.
- A dead end and how people came back. From 14 October 2026, Sequential also records how each person came back from the page that the click opened:
  - through the browser’s history: a move back or forward, by the person (a button, a swipe or a key) or by the page’s own script, also one that reloads the page. From 3 November 2026, the Sequential SDK also counts a Back that the router of the page answers, for example with `replaceState`. From 26 November 2026, a move in a browser without the Navigation API counts here too. Before, it was not known.
  - through the app or a page load: a redirect or a navigation that the page made, or a new page load, such as a link that loads the whole page, a typed address or a reload;
  - not known: Sequential cannot tell. This is so with a Sequential SDK from before 9 October 2026 and with another tool’s SDK. From 4 November 2026, a return with no click, half a second or more after the step, is not known too, also when the SDK recorded it as a navigation that the page made.

  The sessions that came back through the app or a page load, or in a way not known, open a dead end at 3 sessions of 2 people, as in When it repeats. The sessions that came back through the browser’s history, not in a loop, count only toward a higher bar: at least 6 sessions, of at least 4 people, and at least 20 % of the sessions that visited the page. A dead end that opens by that bar is a pattern of people going back, not a fault. Its title reads "People often go straight back from <page> after "<text>" on <page>". From 3 November 2026, when more people came back through the app or a page load than through the browser’s history and in a way not known together, the title read ""<text>" on <page> leads to <page>, and the app goes straight back by itself". From 20 December 2026, it reads ""<text>" on <page> leads to <page>, and the app or a page load brings most back". A case that Sequential has not found again since that change keeps the earlier title. Coming back through the app or a page load can be a guard or a redirect in your app, so it can still be a problem to check.

  From 26 November 2026, Sequential also finds loops. In a loop, the person’s latest page view before their click on the page, as Sequential recorded it, came by the app’s own navigation or a page load that was not a move back or forward; they clicked something on the page that took them to a page that they had first seen, in the same session and on the day (UTC) of the click, before they first saw this page that day; and then they came back through the browser’s history. How they came back shows loops apart: "in a loop". For a dead end that is already a case, loops count toward the bar of 3 sessions of 2 people, so the case stays open. A new dead end does not open on its loops: it must pass one of the two bars without them.

  On the case, What happens has a How they came back row. It counts the sessions by how people came back, for example "through the browser’s history ×2, in a way not known ×1". The other kinds read "through the app or a page load" and "in a loop". A kind with no sessions is left out. A dead end found before 14 October 2026 has no counts, so it has no row.

### What never opens a case

Some problems never open a case, under either rule:

- an error from a browser extension: its message, or the topmost script in its stack, names a `chrome-extension://`, `moz-extension://` or Safari extension address. When a built-in function of the browser stands above the extension in the stack, the error can still open a case, with the label Other sites’ code
- from 1 November 2026, an error only in code that the browser itself puts into the page: its message names `__firefox__` (Firefox for iOS), `__gCrWeb` (Chrome for iOS) or `webkit.messageHandlers`, and its frame names no http or https script, or only the page itself at line 1, such as `global code@https://example.com/:1:20`. From 3 November 2026, it is also an error whose frame names the script of an in-app browser, such as `iabjs://` in the in-app browser of Facebook or Instagram, and no http or https script. On 3 November 2026, Sequential dismissed such a case that was still open, as the last paragraph of this block describes. `list_errors` still lists such an error, with `noise: "browser_injected"`
- from 24 November 2026, an error that only says that an analytics or ad tool is missing: its whole message is a ReferenceError for `_AP_tracker` (AffiliatePort), `sznIVA` (Seznam retargeting) or `pintrk` (the Pinterest tag), such as `pintrk is not defined` or `Can't find variable: pintrk`. The visitor's browser or an ad blocker stopped that tool from loading. Another error in the code of that tool still counts.
- a request to an ad, analytics or tag host, such as Google Analytics, Google Tag Manager, Hotjar or Segment, or an error whose topmost script comes from such a host. When a built-in function of the browser stands above that script in the stack, the error can still open a case, with the label Other sites’ code. Payment and sign-in services are not on that list, and neither is the API of your own app: their failed requests count as usual. From 3 November 2026, the list also has the logging and remote config hosts of Firebase, the tag of Pinterest, and the paths `/rmkt/` and `/pagead/` on `www.google.com`. From 1 December 2026, the list also has AppLovin and Smartlook, for requests only: an error in their scripts still counts.
- from 1 December 2026, a request to an address of Google's tags on any host, such as a tag server on your own site: its path has `g/collect`, `ccm/collect`, `pagead` or another address of Google's tags as whole parts. The paths of your own app, such as `/api/collect` or `/g/collection`, still count.
- a request that the page cancelled, or that the browser cancelled because the person left the page
- from 3 November 2026, a request that failed with no HTTP status, as a network failure or hidden, when the session has no stored event later than 1 second after it. This is the page going away. A 4xx or 5xx status always counts, and so does a network failure in the middle of a visit.
- a prefetch request
- from 1 December 2026, the background request that Next.js sends after a page change to refresh a page in its cache: a `HEAD` request of a page's data file, `/_next/data/<build id>/….json`. Next.js ignores its answer. A `GET` of the same address still counts.
- from 1 December 2026, a request to the path `/ebpaap` or `/clickID` on the host of the page. The in-app browsers of Facebook and Instagram on Android send these requests, not your site. The same path on another host, a longer path or the same path in other letter case still counts.
- from 3 November 2026, a dead click on a form field (`input`, `textarea` or `select`): that click only puts the cursor in the field. The recorder does not send the type of an input, so a dead click on a submit or button input does not count either. From 25 November 2026, a rage click on the `label` of a form field does not count either: a tap on a label only puts the cursor in its field. A rage click on a field itself still counts. The Sequential SDK sends no rage click for an input that is not a button, a `select` or a `textarea`.
- from 5 November 2026, a dead click on a control that was already selected, such as a tab that is already open or a unit that is already chosen. Nothing changes after such a click, and rightly so. Only the Sequential SDK from the CDN tells Sequential about it (`$el_state: "selected"`). A rage click on such a control still counts.
- from 25 November 2026, a rage click that is a near miss: quick taps on an element that is not a link, a button or an input, when the person clicks a control inside that element, such as a link or a button, from 1 second before the rage click to 5 seconds after it. The person missed the control, then hit it. Rage clicks on a control that sends no click, such as a disabled button, still count.
- from 3 November 2026, a dead click on a link that leaves the site: a link to another host, such as an app store, or a link such as `mailto:`, `tel:` or `itms-apps:`. A link on the same host, a `javascript:` link and a click with no link still count. A rage click on such a link still counts.
- from 3 November 2026, a dead end that starts with a click on the own control of a consent manager: Cookiebot, OneTrust, Didomi, Usercentrics or Quantcast Choice. Such a click often reloads the page to store the choice. The own Accept button of your site is not on that list. Later on 3 November 2026, the rule became narrower: Sequential leaves out such a dead end only when the next page is a reload. When the person goes back from the next page instead, the dead end counts.

On 3 November 2026, Sequential checked the open cases again under these rules. It dismissed a case only when the rules no longer count it and a rule gives the reason: in the last 7 days, none of its occurrences counted and a new rule left them out, or it is an error only in code that the browser puts into the page. A case that only stopped happening was not dismissed. Such a case shows under Dismissed, with Reopen. Its history says "Sequential dismissed it:" and the reason, for example "Sequential's detection changed: a click that only puts the cursor in a form field is no longer a dead click. Sequential closed this case." On 24 November 2026, Sequential checked the open cases again once, under the rules of that day. A case of a missing analytics or ad tool that it dismissed then says "Sequential's detection changed: this error means that an analytics or ad tool did not load, usually because the visitor's browser or an ad blocker stopped it. It is not a problem of your site, so it no longer counts. Sequential closed this case." If you reopen the case, Sequential does not dismiss it again for the same rules. Its links, its hand-off and its history stay. Sequential does not close a case in this way when it has a fix link or a verification, was handed off or kept open, or when a person last confirmed or reopened it. On 3 November 2026, it reopened one case of the consent rule. Its history says "Sequential reopened it:" and the reason, "Sequential's detection changed: a click in a cookie consent banner hides a dead end only when the page then reloads, not when the visitor goes back. Sequential reopened this case."

### How Sequential joins and counts cases

From 3 November 2026, one problem is one case in more places:

- A dead click, a rage click or a dead end is one case on every language and version of its page. A language is a first part of the path that is a language code, such as `/en/` or `/en-GB/`. A version is the part right after it, made of letters and then 2 or more digits, such as `/abc01/`. So `/en/abc01/step` and `/hu/xyz02/step` are one page. Nothing else in a path is joined. The case shows the page where it happened most. From 19 December 2026, when Sequential found the case on more than one of these pages in the last 7 days, its title also says how many others, for example "Clicks on "Continue" do nothing on /en/m01/plan (and 2 other versions of this page)". In a title, a version of the page is any of the joined pages, with another language part, another version part, or both. An older case can keep its earlier title. In the brief, the sessions that visited the page are the sessions on all of those pages.
- From 3 November 2026, a dead click or a rage click is one case for each control on its page. Sequential knows the control by its selector, or by its text when it has no usable selector, so the translated texts of one button are one case. Sequential compares selectors by their first 120 characters. So if two controls have long selectors that are the same for the first 120 characters, Cases and Frustration show them as one control. A dead end is one case for each pair of pages, the page and the page that it leads to, whichever control started it. Its title shows the label that people clicked most often. From 6 November 2026, Sequential counts the labels exactly. If two labels have the same count, the title shows the label that is first in sort order. So the title does not change from one check to the next when the clicks do not change.
- From 25 November 2026, taps on an element with no text that is repeated side by side, such as cards in a row, are one case. Sequential joins the dead clicks or rage clicks on one page whose selectors differ only by the position of an element, such as `:nth-of-type(2)` or `:nth-child(3)`, when the element has no text, its selector is shorter than 120 characters, and neither the element nor an element that contains it is a link, a button, an input, a `select`, a `textarea` or a `label`. Elements with different texts, and buttons side by side, stay separate cases.
- An error is one case on every page where it happens, when it has the same type and the same message, and comes from the same side: a browser or your server. Its title names the page where it happened most. Its brief does not count the sessions that visited a page.

On 3 November 2026, Sequential joined the open cases that are now one problem. One case of each group kept its number, its history, its hand-off, its links and its verifications: a case whose page has no language part, or a case that opened after the change, then an open case with a fix link or a verification, then an open case that was handed off, then the case with the lowest number. Sequential dismissed each other open case of the group. Its history gives the reason, for example "Sequential's detection changed: it now counts an error with the same type and message as one case, on every page where it happens. This case is now part of F-12. Sequential closed this case." Later on 3 November 2026, Sequential also joined the open cases of one control or of one pair of pages. Their reason is "Sequential's detection changed: it now counts this problem as one case on every language and version of the same step, also when the text that people clicked differs. This case is now part of F-7. Sequential closed this case." If you reopen such a case after the merge, Sequential does not dismiss it again for the same change.

- The same problem is the same case as it grows. It keeps its id.
- The count of people is the "N people" in the counts of the row, for example "5 people, 12 sessions". With the Sequential SDK, PostHog or Mixpanel, one person counts once, even if they signed in between. Amplitude, Pendo and Smartlook send no link, so there each id counts as one person.
- A case that Sequential already shows never disappears because its count fell below 2. It stays, and the row shows its true count.
- The counts are exact. Sequential counts sessions. It does not estimate.
- Sequential looks for new cases every 15 minutes, by default.
- Judgments never create a case. When sessions with the problem are judged, the case says how many of them gave up after it: Gave up, for example "about 4 of 9 judged (±2)". From 23 December 2026, it can also say "Not known": the sessions were judged, but the judge's Outcome question was off or lacked an answer that this number needs.
- Sequential switches case detection on per project. The app has no setting for it. On a project where detection is off, it is paused. Problems › Cases still lists the stored cases, under the line "Detection is paused for this project: no new case opens, and the cases below are not updated." With no stored case, the line reads "Detection is paused for this project, so no case opens." From 15 October 2026, an agent's `list_findings` then answers `enabled: false` and still lists the stored cases: no new case opens, and the stored cases are not updated. `get_overview` counts them too.

## The stages

Under the title, a rail shows how far the case got, in five steps: New, Handed off, Fix linked, Shipped and Measured. Every step before the current one is filled. The current step has the colour of its stage. On the last step, the rail shows the result, for example Improved. A dismissed case has no current step.

| Stage | What it means |
|---|---|
| New | Nothing has happened to the case yet. |
| Handed off | Someone copied the fix brief or opened a GitHub issue from it. Or a token that holds `findings:link` got the fix brief with the `get_fix_brief` tool. From 7 December 2026, a token's GET of the case or its brief does not count. A token's fix brief of a dismissed case does not count either. The history shows when. See [What counts as a handoff](#what-counts-as-a-handoff). |
| Waiting on you | An agent asked to take the case. An owner or admin approves or declines it. See [Hand to an agent](#hand-to-an-agent). |
| Fix linked | A pull request, commit or issue link is on the case. |
| Shipped | A release marker names the case. Sequential has not measured that release yet. |
| Measuring | Sequential is counting the sessions after the release, or the days for a case from your server. There are not enough yet to tell. |
| Fixed, Improved, No change, Worse, Regressed, Not measured, Quiet since the fix | The result. See [Read the result](#read-the-result). |
| Dismissed | Someone set Not a problem or Won’t fix. This can happen at any stage except Fixed. Reopen makes the case open again. |

### How the rail and the list show the stage

- When more than one stage applies, the case shows the first of these: Dismissed, Shipped, the measurement, Fix linked, Handed off, New. Shipped applies while the newest release that names the case has no measurement yet.
- From 26 December 2026, a case in Fixed or Quiet since the fix does not go to Shipped when a newer release names it. It keeps its result as long as Sequential does not find that the problem happened again.
- The rail fills every step before the current one. A release alone can move a case to Measuring. Then Handed off and Fix linked are filled, also with no hand-off and no link. The history shows what really happened.
- New, Worse and Regressed are red. A New case that has gone quiet is not red.
- From 26 December 2026, the list shows Shipped too, also when an older release has a result, for example Improved. Before, the list showed the result of the older release. If Sequential could not finish saving the release, the list keeps the earlier stage. If you retract the release before its first measurement, or remove the case from it, the earlier stage comes back.

From 23 November 2026, the Fix timeline in the Case file lists what happened, the oldest first: the problem was first seen, the brief left Sequential, an agent asked to take the case, someone linked a fix, a pull request merged, a change was linked, each release that named the case, the result, a mute rule muted the case or let it go ("Mute rule"), and the verdicts with their reasons. Each entry says who and when, except First seen, which says what was first seen and when. Before, this was What happened to this case. From 16 December 2026, the first entry reads, for example, "First seen: an error on /checkout". Before, it read "Detector opened the case" at that same time, which can be earlier than the day the case opened. Hover over the time to see the date. From 13 November 2026, when a dismissal ends an agent's waiting request, the line says who ended it: "Sequential ended the agent’s request to take the case: it closed the case" after Sequential's own check, or "An agent ended the request to take the case: it dismissed the case" after an agent's verdict. The agent that dismissed the case can be another connection than the one that asked. When a person ended the request, the line still says "A person saw the agent’s request lapse: the case changed".

## Changes on a case

From 23 November 2026, the changes that are linked to a case are entries of its Fix timeline. Each one shows its title, its kind, where it applies, and whether Sequential saw the case again after it. To link a change, click More ▾, then Link a change. To unlink one, click Unlink on its entry: Sequential asks "Unlink this change?" Click Unlink, or Keep it. Before, the changes were the Changes card under Fix, and Unlink acted at once. It never says that a change fixed the case: "Seen or not seen is a fact about this case, not proof that a change worked." See [Link a change to a case](/docs/changes#link-a-change-to-a-case).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No release names F-12 yet." | Before 22 November 2026, Did the fix work? said this until a release named the case. From 22 November 2026, the measurement does not show until then. See [Before the first measurement](#read-the-result). | — |
| Not measured | Sequential could not compare. It never shows this as 0. | Read the sentence. See [Why a result is Not measured](#why-a-result-is-not-measured). |
| A note with the result in NOW, such as "Release fe@3 also shipped on 12 Oct." | Something else changed at the same time. The result stays, but read it with care. | See [Notes under the rates](#notes-under-the-rates). |
| Measuring for a long time | Not enough sessions reached the page. | Wait. After 28 days, the result becomes Not measured. |
| An agent gets `{"withheld": "needs findings:verify"}` | Its token does not have `findings:verify`. | Make a token with "checks fixes" (`findings:verify`) under Settings › Agents & tokens. |
| "The last measurement failed; it retries on its own." | The last run failed. It keeps the last good result. | Wait for the next run. |
| "Sequential could not check the releases just now." | See [Messages about the result](#read-the-result). | Reload the page. |
| Link says "kind: required (could not be inferred from the url)" | With Auto, Sequential could not tell the kind from the path of the address. | In the list next to the address, choose Pull request, Commit or Issue. Then click Link again. With the API or the `link_fix` tool, send `kind`. |

## For agents and the API

Agents and project access tokens (`sq_pat_…`) read cases with the [Agent tools](/docs/agent-tools) or the API, such as GET `/api/findings`. These two blocks hold most of the fields and scopes for cases.

Text that your visitors typed can try to steer an agent. With Let agents dismiss cases on, such text can close a case. See [Agents that review cases](#agents-that-review-cases).

From 12 November 2026, an agent gets no fix brief for a dismissed case. `get_fix_brief` answers 409 `dismissed`: "This finding is dismissed, so no fix brief is given and this call did not hand the finding off. Do not start a fix. get_finding says who dismissed it (dismissed_by_kind) and gives the reason when one was stored (latest_verdict). If the person you work for wants a fix, a person reopens the finding on its page first." Over MCP, this is a tool error with that text. Sequential writes nothing for the call. With a token, GET `/api/findings/:n/brief` answers 409 `dismissed`: "This finding is dismissed, so no fix brief is given. A person reopens it before a fix." From late 12 November 2026, both messages also end with the address of the case page, for example `Its page: https://app.usesequential.com/findings/17?project=<project id>`, with no full stop after it. The address names the project that the call acted on. The app opens that project first, then the case page, where a person can reopen the case. GET `/api/findings/:n` still gives the brief of a dismissed case, but it does not hand the case off. In the app, nothing changes.

[Limits](/docs/limits) has the limits for tokens and agents.

### Agents that review cases

From 5 November 2026, an agent connection can review cases, and the judge's readings of sessions. When you connect an agent, the consent page has the box "Review cases and readings". From 20 November 2026, the same box also lets the agent make and remove [mute rules](#mute-cases). Before 21 November 2026, the box said "Also: it can review cases and readings". A connection that ticked it then can make and remove mute rules too. You do not need to connect it again. From 6 November 2026, the instructions that an agent gets say that `get_calibration` tells how far to trust the readings, question by question, and that an agent's checks are counted apart from people's. A connection that was made without the box lists `review_finding` and `review_session` as "(not enabled)". A call to one does nothing and says how to turn it on.

- With `review_finding`, the agent gives a verdict on a case: "real" (the problem is real), "noise", "not a problem", or a "duplicate" of another case of the project. It names the sessions of the case that it checked, up to 20, and gives a reason in its own words, 10 to 500 characters.
- "real" confirms the case at once. On a case that a mute rule holds, "real" is a suggestion: Accept confirms the case and takes it out of Muted, and Keep muted leaves it there.
- "noise", "not a problem" and "duplicate" are suggestions. The case shows them under Agent says, with the connection, the sessions that the agent checked, and the reason under In the agent’s words. From 12 December 2026, only owners and admins see the name of an agent connection on a case. Everyone else sees "Connection 1", "Connection 2" and so on. An owner, an admin or a member clicks Accept, which dismisses the case, or Keep open. In the list, the case has a pill, for example "Agent says: noise". From 22 November 2026, the card names the people of the sessions that the agent checked, as the sample sessions do, for example "It checked Ana Novak. · 1 more session". A session that Sequential could not read is "1 more session". Until the people are read, or when none has a name, the card gives the count, for example "Checked 3 sessions". From 23 November 2026, next to "noise", "not a problem" or "duplicate", the card also says what the judge read in the samples: how many of the read samples are in the largest group that reads alike, and what the judge found in them, for example "The judge read 3 of 5 as: …".
- An owner or an admin can turn on Let agents dismiss cases under Settings › Agents & tokens › What agents may do. It is off by default. While it is on, an agent's "noise", "not a problem" or "duplicate" dismisses the case at once, and a person can reopen the case. Such a verdict still waits for a person on a case that is past New, that someone is fixing, that a release names (from 8 November 2026, in any environment), that a person confirmed, or that has a hand-off waiting, when the agent checked no session, and after 250 dismissals a day in the project (50 for one connection).
- An agent cannot change a case that a person decided, a dismissed case or a case that is now part of another case.
- Sequential checks the text of each reason. It refuses a reason with an address, a link or an instruction.
- With `review_session`, the agent says whether the judge's reading of a session was right or wrong. Sequential counts this apart from people's checks. It never changes how often people find the judge right. From 9 November 2026, the agent can also check a signal that is unclear, and whether a moment happened. A moment that happened at another event is still right, and the agent names that event in its reason.
- Each project can have 1,000 case reviews and 500 session checks from agents in a UTC day, and one connection 250 and 200 of them.
- A verdict is the agent's own judgment from the sessions it checked.

### Tokens and agents

- From 3 November 2026, `list_findings` gives `total`, the number of cases that match `status`, with `offset`, `truncated` and `next_offset`. It takes `offset` from 0 to 10000, and `limit` up to 100, with 50 as the default. When `truncated` is true, pass `next_offset` as `offset` to read the next page. `next_offset` is `null` on the last page. From 4 November 2026, `limit` and `offset` also take a number as text, such as `"50"`, or `null`. Pages are not a snapshot: `total` and the order can change between calls when a detection sweep runs, so a case can repeat or be skipped. Compare cases by number. Sequential checks up to 120 different texts in one call. When the rows of a page hold more different texts than that, some rows can come back with `{"withheld": …}` text. Read the page again, or pass a smaller `limit`.
- From 4 November 2026, `list_findings` and `get_finding` also give `dismissed_by_kind`: who dismissed a dismissed case, `person`, `agent` or `detector`. `detector` is a case that Sequential dismissed when its detection changed. It is `null` for a case that is not dismissed.
- Agents see the mute rules too. `list_findings` with `status` `open` leaves out the muted cases. Its argument `muted` is `exclude`, `include` or `only`; with any other status, the default is `include`. Its answer gives `muted_count`. `get_finding`, `get_verification`, `list_finding_sessions` and each case in `list_findings` give `muted`: `null`, or the rule that holds the case, with `since`, `covers` (`kind`, `page` or `pages_under`) and `returns`. `get_overview` gives `findings.muted`, and its `open` and `top` leave the muted cases out. GET `/api/findings` takes `muted` too.
- From 20 November 2026, an agent can read the project's rules with `list_mute_rules` (scope `findings:verify`). With the box "Review cases and readings" (scope `findings:review`), it can also make a rule with `create_mute_rule` and remove one with `remove_mute_rule`. It cannot change a rule. From 21 November 2026, Settings › Case rules says who made a rule that an agent made, for example "Made from F-12 by an agent (Claude Code) · 20 Nov". When the connection was deleted, it says "Made by an agent". A person who changes the rule later does not become its maker. A rule covers one kind of case on every page, one page, or every page under a path, as a rule in the app does.
- An agent's rule applies at once, like a person's: the cases stay open and still count, they leave Open, and a case that someone acted on is never muted. An owner, an admin or a member can remove the rule in Settings › Case rules. `remove_mute_rule` can remove only rules that agents made and no person has changed since. For any other rule it is refused: "This rule was made or changed by a person. A person removes it in Settings › Case rules; tell them which rule." The [audit log](/docs/audit-log) records each rule that an agent makes or removes, with the connection.
- Agents can make or remove 20 rules a UTC day in a project, and 10 for one connection. See [Limits › Cases and fixes](/docs/limits#cases-and-fixes).
- `findings:verify` is not on every token. Under Settings › Agents & tokens, a new token starts with the preset Read cases, and it includes `findings:verify`. The token that the app makes for an agent connection includes it too. An existing token does not get the new scope. In the app it reads "checks fixes".
- GET `/api/findings/:n/verification` and the `get_verification` tool need `findings:verify`. Without it, the route answers 403 `insufficient_scope`. A signed-in person does not need a scope.
- The findings list and one finding also carry the stage. For a token without `findings:verify`, the stage is one of `new`, `handed_off`, `fix_linked`, `fix_released` or `dismissed`. `measuring` and every result come back as `{"withheld": "needs findings:verify"}`. From 26 December 2026, `fix_released` means that a release names the case and Sequential has not measured that release yet. The `handed_off_at` time always shows.
- From 26 October 2026, the findings list and one finding also carry `stage_changed_at`: the time when the finding entered its current stage, in UTC. It is null when Sequential has no time for that stage. For a token, it is withheld when the stage is withheld.
- From 19 October 2026, the findings list takes `status=fixed`: the open findings whose fix Sequential measured and confirmed. It needs `findings:verify`. Without it, GET `/api/findings` answers 403 `insufficient_scope`, and the tool `list_findings` answers an error. With `findings:verify`, `status=open` leaves these findings out. Without it, `open` lists every open finding, as before.
- The findings list and one finding also carry `latest_verdict`, the newest verdict on the finding. For a token, its `reason` is screened like visitor text. It comes as `{"observed": …}`, `{"withheld": "removed by screen"}` or `{"withheld": "not screened"}`. A verdict with no reason has `"reason": null`. The name of the person who gave the verdict, `user_name`, always comes as `{"withheld": "person name"}`.
- This applies to GET `/api/findings` and `/api/findings/:n`, to POST `/api/agent/list_findings` and `/api/agent/get_finding`, and to the MCP tools `list_findings` and `get_finding`. The app, with a signed-in person, gets the reason and the name as stored.
- `scope` says where a finding happens. For an error, a dead click, a rage click or a dead end, it is the page where the finding happened most often, the same value as `page_route`. From 6 November 2026, if two pages have the same count, `scope` is the page that is first in sort order, so it does not change from one check to the next. For a failed request, `scope` is the method, the host and the path of the request, for example `POST api.example.com/checkout`.
- For a token, each title in the findings list is only the kind, for example `Exception`. `scope` and `page_route` are screened like visitor text. They come as `{"observed": …}`, a `withheld` form, or `""` if the finding has no page.
- For a token, each `session_id` in one finding's evidence and in a finding's sessions list comes as `{"id": "…", "source": "observed"}`. In the sessions list, a release name comes as `{"withheld": "not screened"}`. `get_session` gives the screened release.
- A token does not get a fix brief or a finding that Sequential could not fully screen. GET `/api/findings/:n` and `/api/findings/:n/brief` answer 503 `screen_unavailable`. The `get_fix_brief` and `get_finding` tools answer an error. The operator setting `FINDINGS_SCREEN_REQUIRED=false` turns this off. See [Privacy at a glance](/docs/privacy-overview).
- When the screen is paused, a token gets the brief and the finding with every quoted passage withheld. The brief says "screen paused". A finding with more quoted passages than the screen reads is still refused.
- `link_fix` needs `findings:link`. `/mcp/readonly` never lists it. No token can remove a link.
- With a token, GET `/api/findings/:n/verification` runs the `get_verification` tool. So REST, POST `/api/agent/get_verification` and MCP give the same answer. The request counts once toward the project read limit for tokens. If a limit refuses it, the answer keeps the status and the Retry-After of that limit. See [Limits](/docs/limits).
- In the answers of `link_fix` and `get_verification`, link addresses, release names, environments and commit SHAs are screened like visitor text. They come as `{"observed": …}` or a `withheld` form. See [Privacy at a glance](/docs/privacy-overview).
- The app, with a signed-in person, gets these values as stored.
- `released_elsewhere` lists up to 5 markers for other environments that name the finding, newest first. It shows only when no marker for the project's environment names the finding. Sequential does not measure these markers.
- In `get_verification`, `release_check: "unavailable"` means a release lookup failed. If Sequential could not read the release markers in the project's environment, `verification` can be `null` or show a stored result for another release, often an earlier one: `verification.release` names it, and `verification.credited` is `false`. If it found no matching release there and could not check other environments, `verification` is `null`. A missing `released` or `released_elsewhere` alone cannot tell you that no release exists.
- When `verification` has a result, use `verification.release` in that answer to identify the release the check covers. If `verification.credited` is `false`, Sequential shows the result but does not count it; `credit_reason` says why. The candidate in `release_path.release` can differ. `verification.observed_through` gives the end of continuous coverage and is `null` when unknown. A `null` value for `verification.watch_end` means no end was recorded.
- `confirmed_fixed` is the initial result. For that result, `complete` in `verification.watch_end` means the checks covered all 30 days after confirmation and Sequential saw no recurrence in the data it checked. The checks can miss events that arrive late. `release_path.next_action` can be `none` even when follow-up is incomplete.
- In a verification answer, a `null` count means that Sequential never read that window. It is not a zero. A failed run shows only `measurement_failed`, never the error text.

## Next steps

- [Problems › Judged sessions: the sessions worth a look](/docs/watch): find the sessions worth a look.
- [Roles and permissions](/docs/roles-and-permissions): see who can triage, link and hand off a case.
- [Audit log](/docs/audit-log): see who changed a rule or handed off a case.
- [Privacy at a glance](/docs/privacy-overview): read what Sequential removes from what agents get.
- [Retention and deletion](/docs/retention-and-deletion): read how long Sequential keeps each kind of data.
