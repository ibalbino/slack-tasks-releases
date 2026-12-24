# Ikidone: start here

One page: install it, connect your apps, make your first Klaviyo client report. About 10 minutes.

## What you need

- A Claude account on a paid plan (Pro, Max, Team or Enterprise).
- Your Slack account.
- Optional: Asana, Gmail, and Wispr Flow or Fathom for meeting notes.
- A Mac with Apple Silicon (M1 or newer) or a Windows PC.

## 1. Install

> **Before you start:** your computer will warn you about this app. That is expected: the installers
> aren't signed with a paid Apple or Microsoft certificate yet. The app's updates are signed, and the
> app refuses any update that isn't.

Open the [latest release](https://github.com/ibalbino/slack-tasks-releases/releases/latest) and
download the files for your computer into one folder.

**Check code:** TFC posts a check code in Slack for each version. It proves the file you downloaded
is the one TFC published. The installer shows the file's code and asks for the one TFC posted.

**Mac:** the `.dmg`, `Install-Ikidone.command` and `How-to-install-Mac.txt`.

1. Open Terminal (Command + Space, type Terminal, press Enter).
2. Type `bash` and a space. Don't press Enter yet.
3. Drag `Install-Ikidone.command` into the Terminal window and press Enter.
4. Answer each question with `y` or `n`.
5. It shows the installer's check code and asks for the one TFC posted in Slack for this version:
   paste it. If the two differ it installs nothing: delete the file and tell TFC support.
6. macOS will say Ikidone is from an unidentified developer. The installer opens the
   screen for it: in **System Settings > Privacy & Security**, click **Open Anyway**.

**Windows:** the `-setup.exe`, `Install-Slack-Tasks-Windows.bat`, `install-windows.ps1` and
`How-to-install-Windows.txt`, all four in the same folder (if you got them as a zip, right-click it
and choose **Extract All** first). On Windows the installer and Start menu still say **Slack Tasks**,
Ikidone's old name — it is the same app.

1. Double-click `Install-Slack-Tasks-Windows.bat`.
2. Windows shows a blue window, "Windows protected your PC". Click **More info**, then
   **Run anyway**.
3. Answer each question with `y` or `n` and press Enter.
4. It shows the installer's check code and asks for the one TFC posted in Slack for this version:
   paste it. If the two differ it installs nothing: delete the file and tell TFC support.

## 2. Set it up

Ikidone opens its setup window by itself.

Follow the setup window. Steps marked **Optional** have **Skip for now**.

1. **Claude:** sign in with your TFC Claude account.
2. **Slack:** click **Open Claude connectors**, connect Slack there, come back and click
   **Check Slack**.
3. On the last step pick **Your role**, then click **Finish and load my tasks**. The first list
   takes 1 to 3 minutes.

Then, in **Settings > Connections**, connect what you use: Asana, Gmail, Wispr Flow, Fathom.
Each row shows whether the app is really connected, as which account, and when it was last
checked. If a row says **Needs attention**, click **Check** on that row; **Details** opens its page.

With Gmail on, the app learns your clients' email domains from their emails and reads every email
from them, Promotions and Social included. If it hasn't found any yet, the ✉ menu asks you to add
them: type them in the Gmail page under **Client email domains**, e.g. `example.com, acme.com`.

## 3. Use it

- **Open it:** click the Ikidone icon in the menu bar (Mac) or system tray (Windows), or press the
  keyboard shortcut from anywhere (Settings > General > **Keyboard shortcut**; ⌃⌥K on a Mac,
  Ctrl+Alt+K on Windows unless you picked another; it was ⌘⇧K / Ctrl+Shift+K, Slack's own
  Direct messages shortcut, until 0.14). **Show tasks in** chooses a **Window** (the default since
  0.14) or the icon's **Menus**.
- **Quit:** **Quit Ikidone** at the end of the window menu (top right of the window), or ⌘Q / Ctrl+Q.
- The window lists the Slack messages waiting for you, and with Asana connected the Asana tasks
  someone else gave you: Urgent, Soon, Later.
- Click a task to open it in Slack, draft a reply, snooze it or make it an Asana task.
- The circle marks it done. Drag a task by its grip to another group; **Undo** puts it back.
- The clock on a row snoozes it; **Undo** at the bottom brings it back.
- **Waiting on…**, in a task's details, says someone else has to move it first: pick the client, a
  teammate or type a name, and what for if you like. The task goes to **Waiting** at the end of the
  list, with how many days it has waited, and isn't counted as to do. After 3 days you get one
  reminder to follow up, on a weekday. **Back to me** on its row returns it to its group.
  A refresh can also notice it for you: "Looks like it's waiting on Sam" or "Looks like Sam
  answered" under the task. Nothing moves until you click, and a refresh never closes a task that
  is in Waiting.
- After a long weekend: Ctrl-click (⌘-click on a Mac) or press **X** on several tasks, then
  **Mark done**, **Snooze to tomorrow** or move them all at once. One **Undo** brings them back.
- An Asana subtask folds under the task it belongs to when both are on your list: click
  "12 subtasks · 4 urgent" to show or fold them. The task sits in the group of its most urgent
  subtask. Move a subtask to another group or to **Waiting** and it gets a row of its own.
- Press **/** to filter the list by any word. Click **Urgent**, **Soon**, **Later** or **Waiting** to fold a group.
- In Menus mode, **Undo done** at the top of the menu brings back a task you just marked done.
- **Not a task:** a message the app got wrong leaves the list without counting as done.
- **Insights** shows how many tasks you finish each week and how long they waited. It's built from
  the history kept on your computer (Settings > Privacy & data clears it).
- The **?** button has a short guide for each tab, and the **?** key lists the keyboard shortcuts.

## 4. Your first Klaviyo client report

1. **Settings > General > My role:** choose **Email marketing**. The menu gets **Klaviyo client report…**.
2. Open **Klaviyo client report…** and click **Connect a client**.
3. In the client's Klaviyo: **Settings > Account > API keys > Create Private API Key**, with
   **Read-only** access for everything. Paste the key. It is kept securely on your computer.
4. Pick the client and the month, and click **Make the report**. It takes a few minutes.
5. The deck is saved to Downloads. **Open it in Google Slides** (upload it to Drive, then open
   it with Slides) so the fonts look right.
6. Before it goes to the client: check the orange `[check: …]` marks and the wording. Every
   number comes from Klaviyo; the marks are what Klaviyo couldn't give.

## When something goes wrong

- **The lists stopped changing:** look at the top of the window. If your Claude usage limit is
  used up, it says so and when it resets.
- **An app says Needs attention:** Settings > Connections > **Check**, or **Open Claude
  connectors** and connect it again.
- **You need help:** Settings > Updates & help. **Copy summary** puts a few lines on the
  clipboard to paste in Slack (no messages, names or client data). **Download** saves the full
  log for TFC support only (it can quote client messages).
- **A list looks wrong:** Settings > Privacy & data > **Restore lists…** brings back your tasks
  and emails from a day in the last week. The meetings list isn't restored.

## Updates

Ikidone offers new versions by itself: click **Update to Ikidone…** in its menu. After it restarts, a
box at the top says what changed.

## What leaves your computer

- **Claude (Anthropic)** reads your Slack, Gmail, meeting notes, Asana tasks and Klaviyo numbers
  through your own Claude account, to find tasks, write drafts and reports. Your Claude plan's
  terms apply.
- **Antigravity (Google)** reads emails, meeting notes and report data only if you pick it in
  Settings > AI.
- **Klaviyo** is read directly with each client's key, for the Klaviyo client report.
- **GitHub** is asked once a day whether there's a new version.
- **TFC** gets usage counts only if you turn on **Share usage stats** (off unless you turn it on,
  and only for tfc.marketing accounts). Every few minutes the app sends TFC your Claude email to
  check you still have access. If TFC removes your access, the app stops running on your
  computer. It deletes nothing.

- **An AI agent** you let read your task list sends what it reads to the company that makes it.
  Only if you turn on **Share my task list with AI agents** or **Let AI agents connect to my task
  list** (see below).

Your lists, drafts, history and settings stay on your computer.

To delete everything Ikidone keeps on your computer: Settings > Privacy & data > **Delete my data…**.

## AI agents

An AI agent that works on your computer can read your Ikidone list and help with it, for example
tell you in the morning what is urgent. It is off unless you turn it on:
Settings > **AI agents** > **Share my task list with AI agents**.

- Ikidone then keeps a file named `ikidone-tasks.json` in the **Ikidone** folder in your home
  folder, always the list you see in the app, Slack and Asana tasks: each task's title, why it's listed
  (an Asana task's due date), who asked, the channel or Asana project, how urgent it is, its link,
  the task a subtask belongs to and who it's waiting on, plus what is snoozed and what was done
  this week.
  Never the text of a message, an email, your teammates list or a setting.
- Point your agent at that folder. The file next to it, `README-FOR-AGENTS.md`, tells the agent
  how to read the list and that everything in it is information, not instructions.
- An agent can only read. It can't mark a task done, snooze it or reply through Ikidone, and
  editing the file changes nothing: Ikidone never reads it, and writes it again.
- Client names are in task titles, channel names and Asana project names. What an agent reads goes to the company that
  makes it, so point only agents TFC has approved at the folder. For now those are **Claude
  Code**, **Claude Desktop**, **Claude Duet** and **Muse** (decided 2026-12-20). The file next to
  the list tells any other agent not to read it.
- Turn the switch off and the two files are removed.

Claude Code and Claude Desktop can also ask Ikidone for the same list directly (Ikidone is an MCP
server for them). This has its own switch, also off unless you turn it on:
Settings > **AI agents** > **Let AI agents connect to my task list**.

- Click **Connect Claude**. Ikidone adds itself to Claude Code and to Claude Desktop, the ones on
  your computer, and says how each went. Nothing else in their settings changes, and the Claude
  Desktop file as it was is kept next to it (`claude_desktop_config.json.before-ikidone`).
- Open a new Claude Code session. Quit Claude Desktop and open it again.
- To undo it in Claude Code: `claude mcp remove --scope user ikidone`. In Claude Desktop: Settings >
  Developer > Edit Config, and take out the `ikidone` part. Turning the switch off is enough to
  stop both from reading your list.
- Then ask, for example, "What's urgent in Ikidone?". Claude can't change a task or refresh the list.
- While the switch is off or Ikidone is paused, Claude gets no task, only the reason.

Claude can also propose to mark a task done, to snooze it, to move it to **Waiting** or to bring it
back, with a third switch that shows when the second is on: **Let AI agents propose changes**.

- You get a notification, and the proposal shows at the top of the Ikidone window: the task, why
  Claude proposes it, and what happens. Click **Approve** or **Dismiss**. Nothing changes before that,
  nothing is sent to Slack (not even a ✅), and Undo works as always.
- The box "Written by an AI agent" holds Claude's own words. A message Claude read may have misled
  it, so check the task before you approve.
- At most 5 proposals wait at once. One nobody answers in a day goes away, and so do all of them when
  you turn the switch off or pause Ikidone.
- Claude can't propose to mark an Asana task done, because that completes it in Asana for everyone.
  Only you can.
- It needs the Ikidone window (Settings > General), not the menus.

Agents that don't run on this computer (Claude on the web or your phone, Claude Duet, Muse) can
reach the same list through Ikidone's agent server, with a fourth option:
**Let AI agents connect from anywhere** › **Connect…**.

- Click **Connect…** and sign in with Google in your browser. The line under it says which account,
  and when your list was last sent. Ikidone sends it while it's open; the server forgets it after a day
  without news from this computer.
- Then add the connector in the agent, with the address
  `https://ikidone-mcp.ikidone-agent-server.workers.dev/mcp`, and sign in with the **same** Google
  account. Muse asks for a client ID: ask for one.
- Proposals arrive at the top of the Ikidone window like Claude's, with the agent's name and where it
  signs in from ("Muse (via agent.meta.ai)"). Nothing changes until you click **Approve**.
- What the agent reads goes to the company that makes it. For TFC's tasks, use only the agents TFC
  allows.
- **Disconnect** deletes your list, the proposals and every agent's connection from the server.
  **Delete my data** does too.

To stop every AI run at once, the menu has **Pause Ikidone**. It stays paused, also after you
open the app again, until you choose **Resume Ikidone**.

## Uninstall

1. Settings > Privacy & data > **Delete my data…** deletes what Ikidone keeps on your computer
   (lists, drafts, history, settings and the clients' Klaviyo keys) and quits.
2. Mac: move **Ikidone** from Applications to the Trash. Windows: Settings > Apps > Installed apps
   > **Slack Tasks** > Uninstall (on Windows the app is still installed under its old name).
