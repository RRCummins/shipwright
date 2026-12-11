# Changelog

All notable changes to Shipwright releases are documented here.

## 0.7.7 — 2026-12-11

- **Chat mode uses the whole pane.** The conversation and the message box now fill the pane's width, with an even margin on each side, instead of a narrow centered column with wide empty space around it. Your own messages stay a comfortable width on the right.

**Download:** `Shipwright-0.7.7.dmg` (macOS, Apple Silicon only) from the release assets below. This release is for Mac only. For Windows (alpha), use [0.7.4](https://github.com/RRCummins/shipwright/releases/tag/v0.7.4).

## 0.7.6 — 2026-12-10

- **Claude's steps, one line each.** Chat mode (Beta) now lists Claude's steps as it works. Each step gets one line, with a mark for how it went and how long it took. Reads and searches in a row share a line. A failed command shows its exit code and the first line of its error. The step that's running stays open; a running command says its output is in the terminal, with a link there. The last 25 steps show, with a link above them to the earlier ones.
- **Choose how steps show.** A Claude tab's ⋯ menu now offers Folded (the rows from 0.7.5), Step by step (the new default) or Every step open.
- **Background commands.** When Claude runs a command in the background, the status line shows it with its running time until it finishes, even after Claude's turn ends. Open its step to see the last lines of its output.
- **Errors and messages in the chat.** API errors, such as "Your computer went to sleep mid-response", show as red cards. Messages from other Claude sessions and reports from subagents show as "From …" cards.
- **Chat | Terminal switch.** The header above a running Claude tab now has a switch between chat and the terminal. Like the ⋯ menu's Chat mode, it applies to every Claude tab.
- **Images and files in the message box.** Paste a screenshot, or drop PNG, JPEG, GIF or WebP files on chat mode. They wait above your message, and Claude gets them when you send. Other files go in as `@` mentions, which Claude reads itself. A paste of 10 lines or more becomes a "Pasted text" chip; click it to edit the text in the box. Claude can't read HEIC images, so those are turned away with a note.
- **No import popup at launch.** To import projects and command history from older versions, go to Settings › Privacy › Import older data.
- **New icons** in the sidebar and menus, with an anchor for Sail.

**Download:** `Shipwright-0.7.6.dmg` (macOS, Apple Silicon only) from the release assets below. This release is for Mac only. For Windows (alpha), use [0.7.4](https://github.com/RRCummins/shipwright/releases/tag/v0.7.4).

## 0.7.5 — 2026-12-09

- **Chat mode for Claude Code (Beta).** See a Claude Code session as a conversation instead of a terminal. Claude's replies are formatted text, code blocks have a copy button, and you type prompts in a box at the bottom. Claude keeps running in the terminal underneath. When Claude asks to run a command or edit a file, a card shows the command or the diff, with Allow and Deny. When it needs another kind of answer, such as a question, a plan or a slash menu, the terminal opens below the conversation. Chat mode is off by default. Turn it on from any Claude tab's ⋯ menu, or in Settings (search for "chat mode"). The one switch applies to every Claude tab. It doesn't work with Codex yet.
- **Claude's steps, folded.** Each command or edit becomes one short row:
  - A command shows what Claude said it was doing, with the command itself underneath.
  - An edit shows the file and how many lines were added and removed.
  - Steps that failed, were denied or were stopped say so.
  - Click a row to open it. A command shows in full, with its last lines of output. "Show all" brings up the rest.
  - An edit opens as a diff with line numbers and the unchanged lines around it. Added lines are green and removed lines are rose, with the changed words marked.
- **Everything Claude Code shows, in the chat.** The conversation also shows:
  - Claude's short notes on what it's doing between steps.
  - Messages you send while Claude is working.
  - The advisor's reviews.
  - Recaps written while you were away, and compaction notices.

  While Claude works, the status line shows how long the turn has run, how many tokens Claude has written and how long it last thought, like Claude Code's spinner. A finished turn says how long it took and when it ended.

**Download:** `Shipwright-0.7.5.dmg` (macOS, Apple Silicon only) from the release assets below. This release is for Mac only. For Windows (alpha), use [0.7.4](https://github.com/RRCummins/shipwright/releases/tag/v0.7.4).

## 0.7.4 — 2026-12-06

- **Focus on one project.** Click a project's name in the sidebar to see just that project: a "Projects / name" header with its branch and folder, its Inbox and its tabs, and a short list of your other projects below, with the ones that need you first. Focusing a project also opens one of its tabs, preferring one that needs you, and never wakes a sleeping agent to do it. Switch to another project's tab and the focus follows. Click "Projects" to see every project again. Projects no longer collapse.
- **Bigger project names** in the sidebar, each with a count of the tabs that need you.
- **A header above the terminal.** It shows the project and tab, the agent's status, the git branch, and a ⋯ button with the tab's menu. Click the project name to focus that project.
- **Agents can use Shipwright's tools.** Shipwright adds itself to Claude Code and Codex as an MCP server named `shipwright`. Agents can then turn Sail on and off, so the computer stays awake through long work, put idle agents to sleep, and put themselves to sleep when they finish (ask yours to "go to sleep when you're done"). To remove it, run `claude mcp remove shipwright -s user`, or delete `[mcp_servers.shipwright]` from `~/.codex/config.toml`. Shipwright won't add it back.
- **Windows (alpha) is back.** This is the first Windows build since 0.6.3. It's built from the same code as the Mac app, so it also gets the changes from 0.7.1 to 0.7.3 that aren't specific to the Mac. It's still an alpha and isn't code-signed, so Windows may warn you before it runs.

**Download:** `Shipwright-0.7.4.dmg` (macOS, Apple Silicon only) or `Shipwright-0.7.4-windows-x64-setup.exe` (Windows x64, alpha) from the release assets below. A portable `Shipwright-0.7.4-windows-x64.zip` is there too.

## 0.7.3 — 2026-12-05

- **Sleeping tabs keep their names.** When Memory saver put an agent to sleep, or an agent quit, its tab could lose the agent's title and show something like `..4:~/Developer/Projects` instead. Tabs now keep the agent's last title. A tab that has already lost its name gets it back once you resume its agent and send a prompt.
- **Sleep all idle agents.** A new moon button left of search in the sidebar puts every idle agent to sleep at once, in every window. It's also in the command palette. Agents that are working, asking you something or holding an unread result stay awake. The toast then offers "Sleep them too", which puts those to sleep as well, interrupting whatever they were doing.
- **Agents come back asleep after you quit.** Quitting Shipwright still ends your agents, but now their tabs come back asleep, with their names, and each one resumes its session when you open its tab. The tab you had open resumes right away. Quit with Cmd-Q: closing the window first closes its tabs. You can turn this off on the Usage page's Memory saver card. The quit warning no longer counts agents waiting at their prompt as running processes.
- **New Dark mode icon.** The appearance button shows a half-filled circle in Dark mode, since the moon now means an agent is asleep.
- The Usage page's "Sleep N" now skips unread results, so they keep their place in the Inbox.

**Download:** `Shipwright-0.7.3.dmg` (macOS, Apple Silicon only) from the release assets below. This release is for Mac only. For Windows (alpha), use [0.6.3](https://github.com/RRCummins/shipwright/releases/tag/v0.6.3).

## 0.7.2 — 2026-11-30

- **Import projects and command history from older versions.** Up to 0.6.3, Shipwright may have kept its data in Warp's shared folder on macOS, which 0.7.1 stopped using. If you've used Shipwright on this Mac before, a popup now offers to import that data. It can't check the folder before you say yes, so it may ask even if there's nothing to import.
  - **Yes** copies the data. **Quit and reopen Shipwright to finish the import.** macOS may ask you to allow access to the folder. If access is blocked, the popup tells you which setting to change and lets you try again.
  - **Later** asks again the next time Shipwright opens.
  - **No** doesn't ask again, and leaves the old data where it is.
- **What's included:** projects and command history. Windows and tabs aren't imported. Anything already in Shipwright stays as it is, and the original files aren't changed. History is still limited to 10,000 commands, so the oldest imported ones are left out if there isn't room.
- **Updating from 0.6.3 or earlier?** Your projects, tabs and command history may be missing when Shipwright first opens. The old data isn't deleted by the update. Don't delete `~/Library/Group Containers/2BBY89MBSN.dev.warp` if you want to keep or import it.

**Download:** `Shipwright-0.7.2.dmg` (macOS, Apple Silicon only) from the release assets below. This release is for Mac only. For Windows (alpha), use [0.6.3](https://github.com/RRCummins/shipwright/releases/tag/v0.6.3).

## 0.7.1 — 2026-11-29

- **Before you update: your projects, tabs and command history may start fresh.** Shipwright no longer uses Warp's shared data folder on macOS. Earlier versions kept this data there if macOS allowed it, and 0.7.1 doesn't import it. If yours did, Shipwright will open without it. Updating doesn't delete the old data: it stays in `~/Library/Group Containers/2BBY89MBSN.dev.warp`, so don't delete that folder if you want to keep it. Your code and your Claude Code and Codex session files aren't stored there.
- **New Memory saver.** Idle Claude Code agents in background tabs go to sleep to free memory: after 1 hour, or after 5 minutes if the tab uses more than 2 GB. If your Mac runs low on memory, the longest-idle one goes to sleep first. Open a sleeping tab to resume its session. Agents that are busy or have unread results aren't put to sleep automatically. An agent whose own process passes 6 GB is paused, even mid-turn, until you continue it. Change the limits or turn them off on the Usage page. You can also sleep or pause an agent yourself from the Usage page, the tab's right-click menu or the command palette.
- **Simpler collapsed sidebar.** Each project is now a single icon. Hover over it to see its tabs.
- **New look for menus.** Right-click menus, dropdowns and pickers now share one style, with rounded corners and clearer highlights.
- You can resize the window by dragging its edges again.

**Download:** `Shipwright-0.7.1.dmg` (macOS, Apple Silicon only) from the release assets below. This release is for Mac only. For Windows (alpha), use [0.6.3](https://github.com/RRCummins/shipwright/releases/tag/v0.6.3).

## 0.6.3 — 2026-10-14

- **Cmd and Option arrows work in Claude Code's prompt.** Cmd+←/→ jumps to the start or end of the line, Option+←/→ moves by word, Option+Backspace deletes a word, Cmd+Backspace deletes to the start of the line and Cmd+Delete to the end. Before, Cmd+← moved one character and the rest did nothing. Vim, less and other full-screen apps still get the raw keys.
- **Window corners fit macOS 26.** Shipwright now uses the corner radius macOS gives its windows (larger on macOS 26 Tahoe), so the window's painted corners match its rounded edge. Dialogs follow the same radius.
- **Windows (alpha) gets the Mac layout.** The sidebar now runs to the top of the window, like on macOS: its header holds search, new project and collapse, and the toolbar buttons (inbox, tools, Sail, appearance) sit in the sidebar footer next to Settings. The old Warp tab bar is gone. Minimize, maximize and close sit in a slim strip above the terminal, which you can also drag to move the window.
- Once an agent quits, its tab switches to the terminal icon and keeps the agent's last title, even after you click it. Resume still works from the right-click menu. The Codex logo is now the same size as Claude's.

**Download:** `Shipwright-0.6.3.dmg` (macOS) or `Shipwright-0.6.3-windows-x64-setup.exe` (Windows, alpha) from the release assets below.

## 0.6.2 — 2026-10-11

- **New Background status.** When a Claude turn ends while its background shells, monitors or subagents are still running, the tab shows Background until they finish, instead of looking done.
- Tabs no longer bounce back into the Inbox after you click them, and agents that have exited no longer show as a fresh Result.
- **Less Warp left over.** Warp account, Drive, sharing and Warp AI commands are gone from the menus, command palette and keybinding settings. Settings, menus and notifications say Shipwright, Help links open the Shipwright repo, and the first-run theme picker no longer asks you to accept Warp's terms.
- `shipwright://` links now open in Shipwright. They were being dropped before.
- **Windows (alpha).** `Shipwright-0.6.2-windows-x64-setup.exe` installs Shipwright on Windows 10/11 x64. It installs for your user by default, so it doesn't need admin rights. It adds a Start menu entry and an "Open in Shipwright" item when you right-click a folder, and it can optionally put Shipwright on your PATH. Uninstall it from Settings → Apps; your settings are kept. If you'd rather not install, `Shipwright-0.6.2-windows-x64.zip` is a portable copy: unzip it and run `shipwright.exe`. Neither is code-signed yet, so SmartScreen will warn the first time. Expect rough edges.

**Download:** `Shipwright-0.6.2.dmg` (macOS) or `Shipwright-0.6.2-windows-x64-setup.exe` (Windows, alpha) from the release assets below.

## 0.6.1 — 2026-10-11

- **New Usage page.** Open it from the chart button in the sidebar footer. It shows tokens, cache reads, sessions and active days for Claude Code and Codex over 7 days to a year, a daily chart you can split by agent, a 12-month activity heatmap with your busiest hours, and a breakdown by agent, project or model. Everything is read from your local transcripts and stays on your Mac.
- **See what each open tab costs.** The Usage page lists every open tab with its memory (agent, MCP servers, shell and scrollback), how long it has been open and its session's tokens. Quick-select shells, tabs idle for over an hour, or tabs over 400 MB, and close them in one go. Restart an agent to free its memory; it picks up the same session.
- Freshly launched or resumed agents no longer show as Running before you've sent a prompt (for example, every resumed tab after relaunching Shipwright).
- Claude's "waiting for your input" reminders no longer push an idle tab back to Asking.

**Download:** `Shipwright-0.6.1.dmg` from the release assets below.

## 0.6.0 — 2026-10-10

- **New Linear Indigo colors.** Untinted neutral-grey window and cards, an indigo accent, and clearer agent status colors: yellow for Asking, indigo for Running, green for Done, red for errors, violet for Approve. Light mode gets matching tones.
- Refreshed project badge colors and an Indigo option in the project color picker.
- **No more beachballs during builds.** Shipwright no longer freezes while a build or an agent is writing lots of files. A leftover Warp file watcher was rescanning your whole project on every change; it and the other leftover Warp AI background scanners (skills, MCP configs, code indexing, rules) are now turned off.
- Faster file lookups in large projects, so the file explorer and diff views stay snappy.
- Claude Code sessions keep saving their transcripts even when Shipwright itself was opened from a Claude session, so `--resume` and session history work.

**Download:** `Shipwright-0.6.0.dmg` from the release assets below.

## 0.4.1 — 2026-10-09

- Linear-inspired UI refresh: the sidebar now owns the title bar, so the terminal card rises to the top of the window.
- Window controls (Settings, View options, Notifications, Code review, Sail, Appearance) moved to the sidebar footer, or the rail when collapsed.
- Single-line sidebar rows with status dots, Linear-style project headers, and a cleaner collapsed rail.
- Darker, deeper dark mode, thin-stroke icon set, and a soft fade at the top of the terminal card.
- Redesigned agent notifications, and the code review panel now floats as its own card.
- Diff view: Linear-style red/green, colored line numbers, slim file headers, and softer highlights.

**Download:** `Shipwright-0.4.1.dmg` from the release assets below.

## 0.3.3 — 2026-06-22

- Added an in-app App icon chooser (Settings → Appearance): Dark, Light, or Follow System, with pre-squircled dock art.
- Integrated status/time chip on project tabs showing agent state and last activity at a glance.
- Resume-clear affordances and a move-to-inbox action for tidying up project tabs.

**Download:** `Shipwright-0.3.3.dmg` from the release assets below.

## 0.3.2 — 2026-06-22

- Removed remaining Warp/Oz cloud surfaces: session sharing (Share menu + sign-up popup), Warp AI/Drive menus, and the Teams settings page.
- Resume now targets the exact Claude session (captures the session id), plus a "Resume all" action per project.
- Added a "Clear status" right-click action to reset a stuck tab.
- Project list alphabetical sort ignores leading symbols.

**Download:** `Shipwright-0.3.2.dmg` from the release assets below.

## 0.3.1 — 2026-06-20

First publicly distributed, signed and notarized macOS build.

- Signed with Apple Developer ID and notarized by Apple (launches without Gatekeeper warnings).
- Light/dark "Linear treatment" UI revision, with the shell chrome following the active theme.
- Floating conversation/card layout with uniform spacing between the sidebar and cards.
- Unified appearance setting (Light / Dark / System) with a first-run appearance choice.

**Download:** `Shipwright-0.3.1.dmg` from the release assets below.
