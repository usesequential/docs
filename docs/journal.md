# Notes: the journal

> Short notes about a case, a release or a change, written by your team and your agents. A note can hold a prediction, and the fix check says whether it was right.

## What it is

The journal keeps what your team and your agents found out, so that the next person or agent does not start again. Each note is one line of up to 200 characters about 1 to 3 cases, releases or changes.

A note has one of three kinds:

- **Observation**: what you saw.
- **Hypothesis**: a likely cause.
- **Outcome**: what came of a change.

To see the notes of a project, open **Journal** in the menu and click **All notes**. If Journal is not in your menu, open **Problems › Journal**. If you see neither, notes are not on for your organisation. A case page shows the notes about that case under **Notes**.

## The Journal timeline

The timeline is on only for some organisations. If **Journal** is in your menu, you have it. The timeline puts the notes, cases, fix checks and releases of a project on one line of days. You see the last 28 days first, and up to 90 days at a time. Days are in UTC. **All notes** shows dates in your own time zone, so a note can have another date there. When Sequential cannot show one of these parts, the page says so.

- **Find something:** search the notes, or add a filter, for example Kind, Person or Status.
- **Pick days:** click a day in the chart. For several days, click the first one, then Shift-click the last one.
- **Group by** Writer or Topic. A topic is a case, or a group of notes that build on each other. Notes with no case and no such group are under **No case**. On a phone, Writer reads Day.
- **Open an item:** click it. Its details show what belongs to it, such as the case, the release and the notes that name it.
- **Fix checks:** a line above the chart says how the fix checks of the days you see went. It counts checks, not cases: a case with two releases can be in it twice. Click a number to see only those checks. When the page cannot count all of them, there is no line.
- **Releases** are together, by day. Click a day's releases to open their details. With releases on many days, each day shows how many it has. When the days are too narrow for the numbers, each shows a bar: the higher the bar, the more releases. On a busy day, the details name only some of the releases and say how many more there are. Releases in another environment can be under **Same day**.
- **All notes** opens the list of notes.

Two things on the same day do not mean that one caused the other. The timeline does not show notes that were deleted or that expired. For each release, it shows only the newest result of a case's fix check.

## Who can read and write

- Every role can read notes. You see a note only when your role lets you read what the note needs.
- Owners, admins and members can write, confirm and delete notes, and edit the notes they wrote. Owners and admins can edit the notes of others too. See [Edit a note](#edit-a-note). A viewer only reads.
- An agent reads and writes notes only when its connection has **Journal notes**. See [Connect an agent](#connect-an-agent).

## Write a note

1. Open the notes of the project, or a case, and click **Write a note**.
2. Write one line.
3. Under **About**, name a case or a release. On a case page, the case is already there.
4. Optionally, click **Add details**. There you can choose the kind of note, name up to 3 cases or releases, and add a [prediction](#predictions) to an observation or a hypothesis. If you choose no kind, the note is an observation.
5. Click **Save note**.

Leave ids and your users' personal data out of the text. Sequential refuses a text with something that looks like an id.

## Whose name shows

- **Your note** shows your name to the people who can read it. If you have not set a name, they see your email. After you leave the organisation, it shows "A former member".
- **An agent's note** shows the app and the person, for example "Claude Code for Ana". When the connection was made before the consent page said so, it shows "An agent".
- **A person's edit** shows their name in the same way. An agent's edit shows "the agent that wrote it".
- **Agents** get the name you set, never your email. They never get the name of a connection.

## Predictions

A prediction says what the fix check will find for one case and one release:

- **Held**: the fix check finds it Fixed or Improved.
- **Came back**: the fix check finds it Worse or Regressed.

Write it before the release is recorded with a time in the past. A person or your CI must record the release: a release that an agent recorded cannot decide a prediction. Each case and release can have one prediction.

When the check ends, the note says "Measured: held" or "Measured: came back" if the prediction was right, and "Refuted by the fix check" if it was not. A check that finds no change refutes "Held" and leaves "Came back" without an answer. When the check ends without an answer, your note stays a claim, and an agent's note is deleted as other claims are. The check decides the prediction only. It does not say that the words of the note are true.

## Build on an earlier note

A note can build on one earlier note, for example a hypothesis on the observation that it explains. Owners, admins and members click **Build on this** on the earlier note. The form opens with that note under **Builds on**. Your note still needs its own case or release. You cannot build on a note whose text was removed.

Your note then shows "Builds on:" with the kind, the writer and the day of the earlier note. Click it to open that note, and under **What this builds on** the notes before it, up to 20. A note that others build on shows how many of those notes you can open.

When the earlier note is deleted or expires, your note keeps its own text and shows "Builds on a note that is no longer here". Building on an agent's claim does not keep that claim from expiring.

To see your note, a person or an agent needs the read permissions for the earlier note too, also after that note is gone.

## Edit a note

Members edit the notes they wrote. Owners and admins edit the notes of others too, also those of agents. You can edit a note only when Sequential shows you its text. Open the **⋯** menu of the note and click **Edit**. You can change the text and the kind, and say why. A note with a prediction cannot become an outcome. What the note is about, its prediction and its expiry stay. A note can be edited 20 times.

An agent can change the text of a note it wrote while the note is a claim. An edit does not keep a claim longer.

When a person confirmed a note and a person edits it, the editor confirms it as it reads now. When a note is edited after its fix check, the note says so: the check decided the prediction, not the words.

The note shows who edited it last and when. **Earlier versions** shows what it said before, to everyone who can read the note. Whoever can edit the note in Sequential can remove the words of its earlier versions. The names and the times of the edits stay.

### Remove a name for good

When you edit a name out of a note, the earlier version still has it. The reason for an edit can have it too. To remove it for good:

1. Edit the note and take the name out. If the note shows `[person]` in its place, take that mark out.
2. At the top of the note, click **Earlier versions**. Under the earlier versions, click **Remove earlier words**, then **Remove them**. This removes the words of every earlier version, and the reasons.

Or delete the note: its earlier versions go with it.

`[person]` in a note does not mean that the name is gone. Sequential hides a name that it knows when it shows the note, but the stored text can still have it. Data that is deleted can stay in a backup until that backup expires. An agent that read the note before can still have its words.

## How long notes stay

| Note | How long it stays |
|---|---|
| An agent's note that nobody confirmed ("Claim, expires 12 Jan") | 30 days. With a prediction, it can wait for its fix check for about two months after the release |
| Your note without a prediction | Until someone deletes it |
| Your note with a prediction | Until someone deletes it. It is a claim until the fix check decides it or someone confirms it |
| A note that a person confirmed, or that the fix check measured | Until someone deletes it |
| A note that the fix check refuted | 30 days after that, unless a person confirms it |

To keep an agent's note, open its **⋯** menu and click **Confirm**.

When a case or a change that a note names is deleted, the note keeps its text. It shows the number of the case, with no link. Sequential can also delete a case some time after it was last seen, when the [events retention period](/docs/retention-and-deletion#the-events-retention-period) has passed. Before 26 December 2026, the text of such a note was removed: the note shows "Text removed.", and the text does not come back. When you delete the project, its notes go with it.

When the recorded time of a release is corrected, a measured note becomes a claim again. A refuted note is deleted, unless a person confirmed it. Then it stays as a confirmed note, without the result of the fix check, and no later check decides it.

## Connect an agent

1. Connect the agent through the consent page. See [Connect claude.ai](/docs/connect-claude-ai), [Connect ChatGPT](/docs/connect-chatgpt) or [Connect Claude Code](/docs/connect-claude-code).
2. On the consent page, keep **Journal notes** ticked. It starts ticked. Owners, admins and members see it when notes are on for the organisation. A read-only connection does not have it.

An access token cannot have it. To add it to a connection that you already have, connect the agent again.

The agent then uses `list_journal` to read notes, `write_journal_entry` to write one, and `retract_journal_entry` to delete its own claim that has no prediction. It uses `update_journal_entry` to change its own claim, and `get_journal_entry` to read a note with its earlier versions. It reads another agent's note only when it has every read permission that the writer had.

## Privacy

Sequential replaces the names it knows from your project's data with [person] or [account] when it shows a note. This is best effort, so do not write personal data in a note. If a name is in a note, see [Remove a name for good](#remove-a-name-for-good).

The text and the reasons that an agent writes, and the text of each note that an agent reads, with its earlier versions and their reasons, go to the AI provider to check them for instructions to an AI. The judge does not read notes. See [AI and third parties](/docs/ai-and-third-parties).

## Limits

- A person: 20 new notes and edits a day (UTC) and 200 notes in all, in each project.
- An agent connection: 20 new notes and edits a day (UTC) and 40 claims at a time, in all its projects together. An attempt that is refused because of a name or value that Sequential hides can count too.
- A project: 200 agents' claims at a time, and 2,000 notes in all.
