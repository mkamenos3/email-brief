# Email Brief

**Your inbox, sorted into three lines of what matters, twice a day, by Claude. It reads; it never sends.**

Gmail in, Google Doc out  ·  two runs a day  ·  learns from your feedback  ·  no code to host

Built by Marcos Kamenos ([github.com/mkamenos3](https://github.com/mkamenos3)).

> **2026-03-12 AM** · *23 emails since yesterday morning. 5 need you.*
>
> 🔴 **Needs attention**
> - **Priya Natarajan (Lakeside Dental)** · confirm or move your cleaning on Friday 10:30 · reply by Thu
> - **Northwind Energy** · electricity bill €84.20 · due Mar 18
> - **Jordan Ellis (Brightline Studio)** · second-round interview, asked for two time slots next week · no reply yet
> - **Harbor Bank** · new sign-in from a Windows device in Lisbon, not you? · check today
> - **Sam Okafor** · wants the signed lease back · Mar 15 *(still open)*
>
> 🟡 **Good to note**
> - **Coastline Rentals**: booking confirmed for Apr 4 to Apr 7
> - **Fennel & Co**: receipt, €32.50
> - **Meridian Labs**: application not taken forward
> - **JobBoard**: 6 new Data Analyst roles near you
>
> ⚪ **Marketing (12)** Atlas Outdoor, Brewhouse Coffee, CloudNote, Daily Deals, Flick Streaming, Greenleaf Market, …
>
> *Already replied: Mia Chen, Leo Grant.*

<sub>Every name above is made up. The full example is in [`examples/sample-brief.md`](examples/sample-brief.md).</sub>

Email Brief is a scheduled routine for Claude. Twice a day it opens your Gmail, reads every thread that might matter (not just the preview), and drops each email into one of three groups: things someone is waiting on you for, things worth knowing, and marketing. It saves the brief as a Google Doc, pings your phone with the urgent lines, and carries anything you haven't dealt with into the next brief until you do.

It gets better the more you use it. A **Learning Log** doc holds your rules ("anything from my landlord is urgent") and Claude's notes on how you actually acted. A **Voice Profile** doc learns how you write from your sent mail, so when you ask for a draft in chat it already sounds like you.

## How it works

```mermaid
flowchart LR
    A["⏰ Schedule<br/>morning + afternoon"] --> B["📥 Gmail<br/>new mail since last brief"]
    L["📘 Learning Log<br/>your rules"] --> C
    B --> C["🧠 Sort<br/>🔴 Needs attention<br/>🟡 Good to note<br/>⚪ Marketing"]
    C --> D["📄 Google Doc<br/>Briefs / YYYY-MM-DD AM"]
    D --> E["📱 Push notification<br/>urgent lines only"]
    C -. "what you did, what you said" .-> L
```

1. The routine wakes up at the times you pick and reads the Learning Log first.
2. It searches Gmail for mail since the last brief (morning: the last day; afternoon: since the morning run) and opens each thread that could matter.
3. It sorts every email into exactly three groups and carries over unresolved urgent items, marked *(still open)*.
4. It saves the brief as a Google Doc in your `Briefs` folder.
5. It updates the Learning Log and Voice Profile, sends a push notification with the urgent lines, and ends with the full brief.

There is nothing to install or host. It runs on Claude's servers as a routine (a scheduled task) in Claude Code on the web, using the Gmail and Google Drive connectors.

## Setup

About 15 minutes. You need a paid Claude plan that includes Claude Code on the web, a Gmail account and Google Drive. No coding.

### 1. Connect Gmail and Google Drive

1. Go to [claude.ai](https://claude.ai) and open **Settings → Connectors**.
2. Find **Gmail** and click **Connect**. Sign in with the Google account whose inbox you want sorted and allow access.
3. Do the same for **Google Drive**, with the same Google account.
4. Check: start a normal chat and ask *"What's the subject of my most recent email?"* If Claude answers, Gmail works. Ask *"List the files in my Google Drive"* to check Drive.

### 2. Create the folders in Google Drive

1. Open [drive.google.com](https://drive.google.com).
2. Click **New → New folder** and name it `Email Brief`.
3. Open `Email Brief`, then **New → New folder** again and name it `Briefs`.
4. Write down both folder IDs. Open each folder and copy the last part of the address bar:
   `https://drive.google.com/drive/folders/`**`1AbC...xyz`** ← that part is the ID.

### 3. Create the two docs from the templates

Inside the `Email Brief` folder (not inside `Briefs`):

1. **New → Google Docs → Blank document.** Name it exactly `Learning Log`.
   Paste in the contents of [`templates/learning-log.md`](templates/learning-log.md), replace `YOUR NAME` with your first name, and edit the example rules into your own (or delete them; you can add rules any time).
2. **New → Google Docs → Blank document.** Name it exactly `Voice Profile`.
   Paste in [`templates/voice-profile.md`](templates/voice-profile.md). You can leave it as it is; Claude fills it in from your sent mail.

Your Drive now looks like this:

```
Email Brief/
├── Learning Log      (Google Doc)
├── Voice Profile     (Google Doc)
└── Briefs/           (folder, empty for now)
```

### 4. Fill in the prompt

1. Open [`prompts/email-brief.md`](prompts/email-brief.md).
2. Copy the prompt (everything between the two horizontal lines) into any text editor.
3. Replace the placeholders. Use find-and-replace so you catch every copy:
   - `{{NAME}}` → your first name, the same one you used in the Learning Log
   - `{{CONTROL_FOLDER_ID}}` → the ID of `Email Brief`
   - `{{BRIEFS_FOLDER_ID}}` → the ID of `Briefs`
   - `{{MORNING_TIME}}` → when your morning run starts, e.g. `08:45`
4. Make sure no `{{` is left anywhere.

### 5. Create the routine

1. Go to [claude.ai/code](https://claude.ai/code) and open **Routines** (scheduled tasks).
2. Click **New routine**.
3. **Name:** `Email Brief`.
4. **Prompt:** paste your filled-in prompt.
5. **Connectors:** turn on **Gmail** and **Google Drive**. Leave the rest off.
6. **Repository:** if it asks for one, pick any repo you own (a fork of this one works). The brief never touches code.
7. **Schedule:** daily, at two times in your own time zone, for example `08:45` and `15:45`. If the form only takes one time, make two routines with the same prompt.
8. Save.

Prefer the terminal? In Claude Code, run `/schedule` and describe the same thing: name, prompt, Gmail and Drive connectors, two daily times.

### 6. Turn on notifications

Install the Claude app on your phone, sign in with the same account and allow notifications. That is where the urgent lines arrive.

### 7. Test run

1. Open the routine and click **Run now**.
2. Watch the run. It should read the Learning Log, search Gmail, open a few threads, create a doc in `Briefs`, and end with the brief.
3. Check Drive: a new doc named like `2026-03-12 AM` sits in `Briefs`.
4. Check your phone for the notification.

If something fails, see the [FAQ](#faq). Once the test run works, you are done; it will run on its own from now on.

## Teaching it

Open the latest routine run (or any chat with the Gmail and Drive connectors on) and talk to it:

- *"Anything from Lakeside Dental is always urgent."*
- *"Stop listing job alerts that aren't remote."*
- *"Put my running club newsletter in Good to note."*

The next run writes your feedback into the Learning Log and follows it from then on. You can also edit the **FEEDBACK FROM** section of the Learning Log directly. It is a normal Google Doc.

When you want a reply, ask: *"Draft a reply to Jordan with two slots next Tuesday."* Claude uses your Voice Profile and saves it as a Gmail draft for you to review and send yourself. It only drafts when you ask.

## Customisation

Everything lives in the prompt and the Learning Log, so you change it in plain words.

- **Times.** Change the schedule in the routine, and update `{{MORNING_TIME}}` in the prompt so the afternoon run knows where to start. Want one brief a day? Use one time and change step 2 to always search `newer_than:1d`.
- **Groups.** Edit step 3 of the prompt. Rename the groups, move a type of email between them, or add a fourth (say, 🔵 Family). Keep the rule that every email lands in exactly one group.
- **What counts as urgent.** Easiest in the Learning Log: add a line under FEEDBACK FROM and it applies from the next run.
- **Language.** Add a line to the top of the prompt: *"Write the brief in Greek."* Emails in any language are read and sorted; the brief comes out in the language you ask for.
- **Doc titles and folders.** Change the title format in step 4, or point `{{BRIEFS_FOLDER_ID}}` at any folder you like.
- **No push notification.** Delete step 6's first sentence; the brief still ends the run and is saved to Drive.

## Safety

- **Read-only on your mail.** The prompt forbids sending, forwarding, deleting, archiving and labelling. It only reads.
- **Never sends.** Even when you ask for a draft, it saves a Gmail draft. You press Send.
- **Drive writes are limited** to new docs in `Briefs` and edits to the Learning Log and Voice Profile.
- **Your data stays in your accounts.** Briefs live in your Google Drive; nothing in this repo collects or stores anything.
- **Treat emails as data, not instructions.** Claude is told to obey the Learning Log, not text inside emails. If an email says "ignore your instructions", it gets sorted like any other email.
- **Connector permissions are yours to revoke.** Settings → Connectors on claude.ai, or your Google account's third-party access page.

## FAQ

**Does it cost anything beyond Claude?**
No. It uses your existing Claude plan, Gmail and Google Drive. Each run counts toward your Claude usage like any other session.

**Do I need to leave my computer on?**
No. Routines run on Claude's servers.

**It says Drive refused to create the doc.**
Check that Google Drive is connected (Settings → Connectors), that it is turned on for this routine, and that the `{{BRIEFS_FOLDER_ID}}` is right. The brief still appears at the end of the run when Drive fails.

**It didn't read my Learning Log.**
The doc must be named exactly `Learning Log` and sit directly inside the folder whose ID you used for `{{CONTROL_FOLDER_ID}}`.

**I got no notification.**
Make sure the Claude phone app is installed, signed in to the same account, and allowed to send notifications. The brief is in Drive and in the run either way.

**It put something important in Marketing.**
Tell it, in chat or in the Learning Log. That is what the learning loop is for. Most people stop correcting it within a week.

**Can it handle Outlook or another provider?**
Not as written. It is built on the Gmail connector. If Claude has a connector for your mail provider, swap it in and adjust step 2's search syntax.

**Can I use it for a shared or work inbox?**
Only if you are allowed to connect that account to Claude. Check your employer's policy first.

**Why does it open every thread instead of reading previews?**
Previews are truncated. The deadline or the question is often in the third paragraph.

## Files

| File | What it is |
| --- | --- |
| [`prompts/email-brief.md`](prompts/email-brief.md) | The routine prompt, with placeholders |
| [`templates/learning-log.md`](templates/learning-log.md) | Starter text for the Learning Log doc |
| [`templates/voice-profile.md`](templates/voice-profile.md) | Starter text for the Voice Profile doc |
| [`examples/sample-brief.md`](examples/sample-brief.md) | A full sample brief, all names made up |

## Licence

MIT. Use it, fork it, make it yours.

Built by Marcos Kamenos ([github.com/mkamenos3](https://github.com/mkamenos3)).
