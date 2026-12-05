# Changelog

What changes in Clak from one version to the next, for the people who use it and for those
who write extensions. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Every merge into `main` publishes a release, `X.Y.<run number>`, unless it changes only the
documentation: `X.Y` comes from the root `Cargo.toml` (see `.github/workflows/release.yml`).
So the entries are grouped by `X.Y`:

- a pull request that changes something worth telling adds a line under **Unreleased**;
- every release puts the **Unreleased** section at the top of its GitHub notes;
- moving to a new `X.Y` in `Cargo.toml`, **Unreleased** becomes that version, with its date.

## [Unreleased]

### Added

- MCP: servers that still speak the older HTTP+SSE transport (a GET that opens a stream,
  then the messages POSTed to the endpoint it names), like the one some desktop programs
  have inside. Nothing to choose: when a server refuses the POST that opens
  the session with 400, 404 or 405, Clak tries that transport at the same address by itself.
  The endpoint must be on the same server as the stream, so the token doesn't travel
  elsewhere; when the stream closes (the program quits) the connector shows it unreachable
  and reconnects when it's back.
- MCP and APIs: the servers and the APIs are grouped by the domain of their address, so
  that the services of one provider stay together (`storage.googleapis.com` and
  `bigquery.googleapis.com` under `googleapis.com`). The programs on this computer come
  last, under "On this computer". Each group opens and closes, and stays as you left it; a
  closed one still says when something in it needs you.
- Backup, in Settings › General, off until you turn it on: the MCP servers with their tokens,
  sign-ins and variables, the APIs with their secrets, the presets, the allowed applications
  and the "Always allow" rules, in a file locked with a password of yours (Argon2id,
  X25519, XChaCha20-Poly1305), written by itself into a folder you choose a few seconds after
  every change; the last 10 are kept, or as many as you say. Clak doesn't keep the password:
  it keeps a key the backups are locked for, and the password opens it when you restore.
  Restoring, even on another computer or system, shows each item as it stands there first:
  an application or a rule comes back only if its program is the same one at the same
  place (or the one you point to), a server whose program or paths aren't there comes back
  turned off, a preset whose folder isn't there comes back to be changed. Nothing already
  there is removed or replaced; a server or an API already there without its token only
  gets the token. In the new `clak-backup` crate, so that the hub without an interface can
  have it too.
- Applications: an allowed application can be renamed, given a command of its own
  (`clak <command>`) and pointed to where it has moved. Its open instances, its "Always
  allow" rules, its approved commands and the presets that name it follow; at the new place it is remembered by
  that file, as when it was allowed. Only from the panel of the app that runs the hub.
- Status: in a connected program's page, its name for the agents can be given a suffix of
  your own (`notes-test` instead of `notes-2`), to tell it apart when you talk to an agent.
  It lasts while the program stays connected, and stays if the application's command
  changes. Only from the panel of the app that runs the hub.
- Usage, a tab of its own above Settings: what the agents' tokens would cost at the API's
  prices, from the agents' own files (Claude Code and Claude Desktop's Code tab, Codex,
  Gemini CLI, OpenCode). Today, the last 7 days, the month and all time; Claude's five-hour
  window while it is open, with the cost an hour and where it is heading; each day (today,
  each hour) by harness or by kind of token; what input, output, cache written and cache
  read cost (each at its rate, the cache of an hour and long prompts dearer), grouped by
  harness, model or folder. The prices are LiteLLM's list, read once a day; a copy comes
  with Clak for when there is no network. The files are only read, and only those that
  changed are read again. The Agents tab loses its Usage section, the commands per program.
- Protocol: `resource_changed`, for a document saved under another name while connected.
  The new title shows to the user and to agents at once, and their permissions stay; a
  different document is still a new connection, and agents ask again. In `clak-kit`,
  `LiveResource::set_title`. Hubs that don't know it ignore it: the protocol stays version 1.
- Import, in the MCP tab: the MCP servers Claude Desktop, Cursor and VS Code already have, to
  tick and add in one go, with their environment variables and their token (a Bearer header).
  Those already in Clak, and those Clak can't take as they are (a `${input:…}` VS Code fills
  in, another header, an environment file), are shown with the reason. The other apps' files
  are only read, and the panel sees the names of the variables, never their values.
- Conversations, in the Agents tab: the past Claude Code conversations, the latest first, with
  their folder, filtered by words, or grouped under their folder with a switch. Each one resumes
  in a terminal in the folder where it took place, authorized like a launch from Clak, gets a
  name of its own, as `/rename` gives it, or is deleted, after a confirmation. From its row
  it is also pinned at the top, its folder opens in Finder or File Explorer, and the command
  that resumes it by hand is copied.
- Claude Desktop's Code sessions, in the Agents tab: listed with the title and the folder the
  app shows, archived ones left out. Each one opens again in the app, authorized like a launch
  from Clak, or in a terminal with its command; the app keeps renaming and deleting them.
- Conversations of Codex, Gemini CLI and OpenCode too, each resumed in a terminal in its
  folder (`codex resume`, `gemini --resume`, `opencode --session`), with the names Codex gives
  and the titles Gemini makes. The filter also finds words said in a conversation, not only in
  its title. A conversation is saved as Markdown (what was asked, what was answered, the
  commands used), and Claude Code's show what they take on disk: Clean up… deletes in one go
  those not used for more than a week, a month, three, six months or a year, pinned ones
  excepted. A row's actions are in its More menu.
- Launch, in the Agents tab: the agents installed on this computer (Claude Code, Codex, Gemini
  CLI, OpenCode, Claude Desktop, VS Code, Cursor, Windsurf), launched from Clak and authorized
  without a question. A command-line agent opens in a terminal in the folder you pick, with a
  one-time secret valid for 12 hours; an app counts if its new session arrives within three
  minutes, signed or running inside it.
- Each agent in the Agents tab shows its version, and a command-line agent says when a newer
  one is out on npm: Update runs its own update in a terminal (`claude update`, `opencode
  upgrade`), or the command to type is copied (npm or Homebrew, as it was installed).
- Usage, in the Agents tab: how many commands each agent ran, today or in the last 7 days, and
  to which programs. Only names and counts, kept for a month in `usage.json`.
- Presets: an agent, a folder and the programs it may use without being asked first; if you
  choose some of their commands, only those run without a question. A preset doesn't
  approve commands: those you haven't approved still ask. A known application covers all
  its instances; the preset opens the ones that aren't running. Other programs still ask.
- A preset can also start a command-line agent with a model and a system prompt of its own,
  added to the agent's or in its place, as far as each agent allows: Claude Code both, Codex
  and Gemini CLI in its place, OpenCode added. With a folder, it edits the instructions file
  the agent reads there (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`).
- Each agent's global instructions (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`,
  `~/.gemini/GEMINI.md`, OpenCode's `AGENTS.md`) open from its row in the Agents tab, to read
  and change; the text replaced is kept as `.clak-bak`.
- Show brings a connected agent to the front (in Status and in the tray box), and the eye a
  program it uses, when the program has a window: the app it runs in comes forward. On the
  Mac, Terminal and iTerm also select the agent's tab (macOS asks first whether Clak may
  control them); on Windows a console or Windows Terminal window comes forward.
- Try it, on a command's page in Status: a field for each parameter (a list for the choices
  and yes/no, numbers, JSON for objects), Run, and what came back. It runs as you, for real,
  and only in the app where the hub runs. Commands… in an MCP server's or an API's menu opens
  that page's program.
- An MCP server's and an API's card say how they have been answering the agents: how many
  commands, how many failed, the average time, the last one, in the warning color when it
  failed.
- MCP servers and REST APIs can show their own icon in the MCP and APIs tabs, in Status, in
  the tray box and in the tray menu: the one an MCP server declares, otherwise the one of its
  website (SVG too). Server icons in Settings › Hub turns it on (off by default: it tells
  each site that Clak uses it); Clak fetches them, not the page, and keeps them for a week in
  `~/.clak/icons`.
- Settings › General › Configuration: Export… writes the presets, the MCP servers and the APIs
  in one file, Import… adds those of a file that aren't here yet, each with what happened. No
  token, key or sign-in goes in it (of a program's variables, only the names), and no
  permission: the allowed applications and the "Always allow" rules stay on this computer. A
  command line that looks like it carries a key is pointed out before exporting.
- An MCP server or an API that needs you (its sign-in expired, its token refused) says so
  before an agent finds out: a notification, a bar in Status with Sign in… or Edit…, and a red
  count on the MCP and APIs tabs.
- Clak's own settings show Clak's icon in Status, in the tray box and in the tray menu.
- Clak updates itself. When a newer version is out it says so (a notification, the tray box
  and Settings › About), and Install and restart downloads it, checks its signature and
  installs it. Install updates automatically (off by default) does it alone, when no agent is
  connected. Clak looks every hour, and Check now looks at once; Check for updates turns the
  hourly checks off, and so does the `CLAK_NO_UPDATE_CHECK` variable.
- A brief clack animation when an agent connects, with an optional connection sound in Settings
  (off by default). The animation respects reduced motion and groups rapid connections.
- On the Mac, the app follows the accent color chosen in System Settings, and changes with it.
- The menu bar icon opens a box like the Windows one: each agent with the programs it may
  use under it, a Revoke button on each, and links into the panel. The right click opens it
  too.
- Always allow, in the question to use a program: ticked with Allow, that agent may use that
  program from then on without being asked first, in the folder it works in (anywhere, if it
  doesn't say); the commands you haven't approved still ask. The agent is
  recognized as programs are in `apps.json` (same executable and signer or, unsigned, same
  content), the program as a preset names it; offered only for applications, MCP servers and
  APIs, never ticked from the start. The rules are listed in Applications, where Remove brings
  the questions back.
- Several consent windows at once say which they are: "1 of 3".
- In a permission's history, a click on a call shows what the agent sent and what came back.
  They stay only in memory, trimmed, for the latest 100 calls, and only the app hosting the
  hub sees them: never the control channel.
- Applications: an Open button, to start an allowed program.
- Mac releases are signed with a Developer ID and notarized by Apple.
- Linux, for servers and containers: each release has an archive for x64 and ARM, linked
  statically, with `clak`, `clak-shim` and `clak-daemon`, the hub without an interface
  (`--ask` asks its questions in its terminal). Who is asking is read from `/proc`, up to
  sshd, tmux or the user's systemd, and the agents are recognized as on the other systems,
  the editors' remote servers (`~/.vscode-server`) included. Programs connected over loopback
  are told by their process. Tokens and API secrets are kept in a file only the user can
  read. No app yet: the skill and the MCP clients are set up by hand.
- `clak-daemon --web`: the questions on a web page, for servers and containers. It listens on
  loopback only (reached through SSH or Tailscale) and asks for a password, kept only as its
  hash. An agent gets the link of its question at once, instead of waiting, and tries again
  after the answer; the question stays open until it is answered or expires (10 minutes).
  The page also shows what is allowed now and takes it away.
- MCP servers can ask you something halfway through a command (elicitation, MCP
  2025-11-25), in the Clak window, on clak-daemon's page and on its terminal (`--ask`):
  - a form, with its fields as the server describes them (text, email, address, date, date
    and time, numbers, yes or no, one or several choices), their defaults filled in, and
    what doesn't fit said field by field before it goes; only what the server asked for is
    sent. A field that looks like a password, a key or a card number is pointed out:
    servers must not ask for those in a form;
  - a page to open: the address is shown whole, with the site set apart and warnings for
    unencrypted, foreign-alphabet or misleading addresses, and opens in your browser only
    when you choose to;
  - a command the server can't run until you've done something in your browser (a sign-in
    elsewhere): the question waits, goes by itself when the server says you're done (or
    when you choose Continue), and the command runs again, once.
  Closing the question tells the server nobody chose, unlike Decline. Clak now speaks MCP
  2025-11-25 with servers, and resumes a server's stream that closes before its answer.

### Changed

- Clak's repository moves to [clakproject/clak](https://github.com/clakproject/clak): the
  releases, the updates Clak looks for and the extension guide are there from this version.
- A program's commands, in Status: one row per command, with its name and its state as three
  icons to choose from (disabled, ask every time, always approved), each explained on hover.
  A click on the name opens what the command does, what changed since it was approved and
  when it was approved. New and changed commands come first, marked, and count as asking
  until you choose. A command stays in its place when its state changes.
- The extension guide and the protocol say what they left out or got wrong since the
  permissions changed: a connection may stand for a document or for the whole program (one
  entry whose title follows the document in front); an agent's yes covers every opening of
  a program Clak can identify, so a document opened again or a program connected again no
  longer asks; the user may approve a program's commands as it first connects, and give it
  a name and a command of their own. The examples name no real program.
- The skill is several files instead of one: `SKILL.md` keeps when to use Clak, the commands
  and the rules, and says what Clak is; `programs.md` (what a program is and how applications,
  MCP servers and REST APIs are added, with the repository for writing an extension),
  `calling.md` (parameters, results, exit codes) and `permissions.md` sit next to it and are
  read only when needed. It names no program in particular. On Windows the installer updates the skills already installed; on
  the Mac they show as outdated in Settings › Integration until updated there. The text to
  paste for agents without skills carries everything.

- Clak keeps each program's commands, and what you decided about each: approved (it runs,
  as it is, for every agent you let use the program), asking at every call, or off. A
  command that is new, or changed since you approved it, asks you at the call, showing what
  the agent sends (secrets masked, long values cut and saying so), the command in full with
  its parameters and, for a changed one, what changed: you allow only this call, the
  command for the agent's session, or approve it. One window at a time per agent and
  program. Approving a command doesn't let an agent use the program: each agent still asks the
  first time it uses each program, even when all its commands are approved ("Always allow"
  there makes it standing). Both questions can block the program for that agent until its
  process ends, on every instance of the application; the panel shows the block and lifts
  it. When a program brings new or changed commands Clak tells you, and you review them in
  the Status tab (or on `clak-daemon`'s web page): approve, ask each time, turn off, approve
  all, reset. Allowing a program to connect can approve its commands at once. Presets choose
  which programs an agent uses, not which commands are approved. The approvals are in the
  backups, and come back with the applications, servers and APIs a restore adds. Programs
  you used before start with their commands to review. Clak's own settings ask once per
  session (or not, under a preset that names them): every change asks anyway.
- Releases: the Mac's installer is for Apple silicon only; the Intel Mac no longer has one,
  nor updates. It can still be built by hand (`node scripts/bundle.mjs --target
  x86_64-apple-darwin`).
- One look across the windows: every card starts its content at the same place (on the Mac
  groups of rows had a double margin), one segmented control for the Usage spans and the
  MCP and API editors, and in the light theme a hover that shows on icons, links, rows,
  the sidebar and the tabs. The flyout counts programs as Status does.
- Motion, as Windows and the Mac move: a tab or a page rises into place, a new agent or
  program arrives in its list, the bars of Usage rise from the axis, an expander's content
  drops in, a question arrives in its window; buttons and rows fade under the pointer, the
  selection's pill grows onto the new item. None when the system asks for less motion.
- `clak list` shows the programs the agent can use without asking: permission already given,
  covered by the preset it was launched with, or always allowed by the user, each saying
  which. It ends with how many other programs are connected; `clak list --others` lists them
  (their first use asks the user; those the user blocked are marked), `clak list --all`
  (`-a`) lists both. The same for MCP
  clients, with `programs {"which": "others" | "all"}`, and in the skill.
- Settings › Integration no longer confirms under a row what the row already says
  ("Installed · applies to new sessions", "Applies to new sessions"…): only what is left to
  do, such as restarting Claude Desktop, and the errors.
- The consent window is shorter and easier to read: who asks with its real icon and who
  signed it, the commands as names to tap, the rest under Details. On the Mac it is no longer
  see-through.
- A consent window plays Clak's own sound, of the same family as the connection sound, not
  the system one. Sound for consent windows in Settings still turns it off.
- Applications show who signed the program without "signed by".
- The Agents tab holds only the agents to launch and the presets. The command line, the
  skills and the MCP clients moved to Settings › Integration; Settings has three parts:
  General, Integration and About.
- Settings › About shows the version, where the updates stand and Check now together, as
  Windows Update does; the two switches stay in their own rows.
- On Windows too, Status lays the connected programs out in a grid, as on the Mac.
- The protocol's session diagram is a Mermaid diagram.
- The questions take less room. The commands are names only: a tap shows what one does. A
  command's question shows its command as one row, which opens what it does, what it takes
  and what the agent sends (code keeps its lines) in a window of its own beside the
  question. How far a yes goes stays by the buttons, never scrolled out of sight. On the Mac
  "Block…" is a link again, not a button.

### Removed

- The Agents tab, with everything in it: launching agents from Clak, the presets, the agents'
  conversations, their instructions files and their versions. Clak is what stands between
  agents and programs, not a place to start agents from. With it goes the only way an agent
  got in without a question: every agent now asks before it uses a program, each time it
  starts; `CLAK_LAUNCH` is no longer read. `presets.json` and the presets' folders are left
  where they are; backups and exported configurations no longer carry presets, and the ones
  an older file holds are left out when it is restored or imported.
- The Usage tab: what the agents' tokens would cost. The price list kept in `~/.clak` is
  left where it is.
- Show, next to an agent in Status, and the eye in the tray box, next to agents and
  programs. In the panel, the eye and Show still bring a program to the front.
- The count of the commands each agent ran, per hour, kept for a month in `usage.json`:
  nothing showed it any more. The file is left where it is. The calls of each permission,
  with their times and errors, stay in Status.
- "Always allow" in the question to use a program: an agent's permission to use a program
  ends with its process.
  The rules made with it no longer count, are no longer listed (in Applications and on the
  hub's web page) and no longer go into backups; `rules.json` is left where it is.
  Approving a command, for every agent you let use its program, stays.

### Fixed

- A server's question no longer stays open, in its window and among the questions waiting,
  after the agent that ran the command stops waiting; and its window, or that of a settings
  change, always closes when its time runs out.
- With two commands of a program on this computer running at once, a question from the
  program no longer names only the agent of the latest one: it says which others could be
  asking.
- A server that asks something when no command is running is told that nobody chose,
  instead of being told Clak doesn't support questions.
- `clak settings`: an agent can no longer give a program on this computer a variable that
  makes it load other code (`PATH`, `LD_*`, `DYLD_*`, `NODE_OPTIONS`, `PYTHONPATH`, npm and
  git settings…); you still can, on the MCP page. Every change to the variables says so in
  its confirmation, which shows their values (not those of secrets) and names those that
  send the program elsewhere (`HOME`, a package registry, a proxy).
- A preset or an "Always allow" for an MCP server or an API, which names it, covered a
  program that had connected with that name when its application couldn't be identified.
  It now covers only the server or the API.
- Agents' conversations by folder, and Usage by folder: one folder is one group, even when the
  agents wrote it two ways (`C:\…` from a terminal, `c:\…` from VS Code, or with a separator
  at the end). On Windows the case of a path no longer splits it in two.
- `clak-daemon --ask`: only a line typed while a question is on screen answers it. A "y"
  typed before (for a question that had gone, or for none) no longer answers the next one,
  unseen. A question that goes away unanswered says so, withdrawn or expired, and each one
  says how many seconds are left to answer.
- The questions are as tall as what they say: they no longer grew at every redraw up to
  the height of the screen, and they shrink again when Details closes. Many commands as
  names, a long change and Details scroll in a box of their own, as the commands in full
  and the arguments already did. They appear only
  once their page is ready, already in their place and at their height, without a white
  (on the Mac, empty) frame first; their buttons count from when they appear. On Windows
  every window starts transparent over its material, or with the color it will draw,
  instead of white.
- On Windows the icon's box opens at once, as on the Mac: closed, it is now cloaked rather
  than hidden, so it doesn't come back through a redrawn frame, its backdrop applied again
  and its page starting to draw from a stop; and opened in the same place it isn't moved.
- The icon's box, on the Mac in light mode: the frosted white of the system's popovers, where
  the glass showed the desktop through as a murky grey; the buttons no longer sit on a band
  of their own.
- Times read naturally: "yesterday" rather than "1 days ago", and the date past a week
  ("Oct 12", with the year when it isn't this one) rather than "240 days ago".
- From the keyboard, a page drawn again (an agent connecting, a minute gone by, a switch
  turned, a program ticked in a preset) no longer takes the focus away: the same control
  keeps it. The tray box no longer rebuilds its rows when nothing changed.
- On Windows, the first click on the icon opened the box and closed it at once: it took a
  second click. The box now opens when its page is ready.
- The icon's box was always as tall as with several agents connected: now it takes the height
  of what it shows, and scrolls past 440 points.
- Under the pointer, the main button (Open the panel, Allow, Save…) turned the grey of the
  others, as if it were no longer the main one. Now it stays its color, a little lighter.
- On Windows, OpenCode wasn't recognized as an agent: its launcher exits as soon as it starts
  it, and every command failed with "Cannot tell which agent launched this command". It is
  now recognized by its executable, and authorized when launched from Clak.
- A program that runs in a runtime (Java, Python, Node.js, .NET…) looked signed by whoever
  signed the runtime, as if it were their own. Applications and the consent window now name
  the runtime next to the signature.
- A newer Clak could go unnoticed for hours: Clak looked every six hours, a failed look left
  no trace, and turning off the notifications about programs turned this one off too.
  Settings now shows when Clak last looked, and why it could not.
- On Windows, Claude Code that had updated itself while running was no longer recognized
  (the update renames the running file to `claude.exe.old.…`): from Windows Terminal every
  command failed with "Cannot tell which agent launched this command". The name now comes
  from the file the program started from.
- On Windows, Clak started by an agent inside Claude Desktop ran inside its package: its
  updates went into Claude's own folder, and the PATH, the shortcuts and the notifications
  pointed to a Clak that nothing else could see. Now Clak opens outside it, and an installer
  opened from inside an app asks to be opened from File Explorer.
- On Windows, Open the panel in the tray box left a blank window, and Clak stopped
  responding until it was ended from Task Manager.
- The menu bar icon with a green or amber dot stayed black on a dark bar.
- "Sign in…" on an MCP server added from the command line closed its window at once.
- Mac windows could not be dragged by their top edge.
- Windows: updating while the app was open could leave it blank after the restart.
- Under the pointer, the programs in Status, the agents' rows with Revoke, the commands and
  the rows of the tray box light up whole, not only a part of them.

## [0.3] - 2026-10-17

### Added

- Clak in Rust and Tauri for Windows and Mac: the hub, the `clak` command line, the MCP shim
  and the app, with the tray or menu bar icon, notifications, consent windows and the panel.
- MCP servers (HTTP with a token or OAuth, or local programs over stdio) and REST APIs, from
  OpenAPI or by hand, as commands for the agents.
- The extension protocol, version 1, with examples in Python, JavaScript and C#.

[Unreleased]: https://github.com/clakproject/clak/compare/0f6ebde...HEAD
[0.3]: https://github.com/clakproject/clak/commit/0f6ebde
