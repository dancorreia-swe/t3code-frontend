<h1 align="center">T3 Code, but <code>:wq</code></h1>

<p align="center">
  My frontend for the <a href="https://github.com/pingdotgg/t3code">T3 Code</a> desktop app.<br>
  Vim keys for your drafts, chats, diffs and approvals, and a small plush that knows which mode you're in.
</p>

<p align="center">
  <a href="https://github.com/dancorreia-swe/t3code-frontend/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#keys">Keys</a> ·
  <a href="./assets/demo.mp4">Video in full quality</a>
</p>

<p align="center">
  <a href="./assets/demo.mp4"><img src="./assets/demo.webp" width="100%" alt="Fixing two words in a draft with ciw and the dot key, searching the chat, opening a thread by its hint letters, copying a code block, starting and cancelling a reply, approving a command, opening the diff from the Space menu, switching tabs, then hiding everything but the chat, all from the keyboard"></a>
</p>

## Meet the pet

It lives in the composer and changes shape and color with the mode. The light on the focused pane follows the same mode.

| | Mode | Get there | What it's for |
|:-:|---|---|---|
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-insert.png"><img src="./assets/pet-insert.webp" width="56" alt="Green blob"></picture> | **Insert** | `i` | Writing, like any other text box |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-normal.png"><img src="./assets/pet-normal.webp" width="56" alt="Violet ghost"></picture> | **Normal** | `Esc` or `kj` | Edit the draft with Vim motions. `Esc` again moves to the chat. |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-hints.png"><img src="./assets/pet-hints.webp" width="56" alt="Blue ghost"></picture> | **Hints** | `f` | Letters appear on everything you can click. Type them. |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-message.png"><img src="./assets/pet-message.webp" width="56" alt="Pink ghost with lines of text"></picture> | **Message** | `m` | Pick a whole message to copy, reply to or fork |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-visual.png"><img src="./assets/pet-visual.webp" width="56" alt="Amber capsule"></picture> | **Visual** | `v` or `V` | Select text or lines in a draft or a reply, to change, copy or cite |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-leader.png"><img src="./assets/pet-leader.webp" width="56" alt="Indigo ghost"></picture> | **Leader** | `Space` | A menu for the rest, grouped by letter. It also shows what you can do right now, like approve or cancel a reply. |

## Keys

Press `Space` then `?` to see them in the app. If you know Vim or LazyVim, most of them are what you'd guess.

These are the ones to learn first:

| Key | Does |
|---|---|
| `Esc` / `i` | Normal mode / back to writing |
| `f` | In the chat, click anything by typing its letters |
| `Space` | Open the menu, then follow the letters |
| `Ctrl+h/j/k/l` | Move between the sidebar, chat, composer and side chats |
| `J` / `K` | In the chat, next or previous thread |
| `Ctrl+y` / `Ctrl+x` | Approve or decline what the agent is asking |
| `Ctrl+g` | Back to the chat in Normal from anywhere, the terminal included |
| `Ctrl+Alt+G` | Turn all of this off, or back on |

### The `Space` menu

Press `Space` in Normal and the menu shows what comes next. Once you know a combination, type it without waiting. `Backspace` goes back a step.

| Key | Opens |
|---|---|
| `Space` `/` `n` `m` `t` `p` | Commands, project search, new chat, model, terminal, preview |
| `1`-`9` | That thread in the sidebar |
| `f` **Find** | `f` files, `g` text in the project, `c` in this chat, `o` open in your editor |
| `g` **Git** | `g` diff, `b` branch, `w` workspace, `l` last worktree |
| `c` **Chat** | `n` new, `l` new local, `N` without a project, `s` settle, `p` pin, `y` copy link, `u` undo |
| `a` **Agent** | `m` model, `e` effort, `a` mode, `h` host, `s` stop |
| `w` **Panes** | The same keys as `Ctrl+w`, below |
| `u` **View** | `u` usage, `t` theme, `a` light or dark, `l` focus light, `p` pet |

### Panes and tabs

Press `Ctrl+w`, then:

| Key | Does |
|---|---|
| `h j k l` / `w` `W` / `p` | Go to the pane on that side, the next or previous one, or the one you came from |
| `q` | Close this pane, or this tab in the right panel. The chat always stays open. |
| `o` | Hide everything but the chat, or zoom the right panel. Again brings it back. |
| `v` `s` `b` `d` | Show or hide the right panel, terminal, sidebar and details |
| `t` `T` / `n` / `u` | Next or previous tab, new tab, reopen what you closed |

`gt`, `gT` and `3gt` switch tabs too. You land on the tab itself; `i` starts typing in it. In a terminal, `Ctrl+w` still deletes a word, so press `Ctrl+g` first.

### Edit a draft

Press `Esc` or `kj` while writing. With an empty draft, `Esc` goes straight to the chat.

| Key | Does |
|---|---|
| `h j k l` `w b e` `0 ^ $` `gg G` `f t ; ,` | Move, with counts like `3b` |
| `ciw` `di"` `ya(` `cis` `dap` | Change, delete or copy a word, quote, bracket, sentence or paragraph |
| `dd` `yy` `p` `x` `D` `C` `o` `O` | The usual line edits |
| `u` / `Ctrl+r` / `.` | Undo, redo, repeat |
| `Enter` or `:w` | Send. `:wq` sends and moves to the chat. |
| `Ctrl+'` | Cancel the reply, or remove the last attachment. `Backspace` in an empty draft does the same. |

### Read a chat

| Key | Does |
|---|---|
| `j` `k` `d` `u` `gg` `G` | Scroll |
| `/` `?` `n` `N` `*` `#` | Search, as in Vim. `n` always goes forward. `:noh` clears it. |
| `}` / `{` | Next or previous turn, with counts like `3}`. `]t` and `[t` do the same. |
| `]m` `]c` `]e` | Next message, code block, or approval and alert. `[` goes back. |
| `yic` / `y` | Copy a code block / pick any block to copy |
| `m`, then `y` `r` `b` `e` | Pick a message, then copy it, reply, fork, or edit from there |
| `v`, then `iw` `is` `ip` `ic` `im` | Select a word, sentence, paragraph, code block or message. `gv` brings the last selection back. |
| `za` `zM` `zR` | Fold one block, all of them, or none |
| `zz` `zt` `zb` | Put the picked message in the middle, at the top or at the bottom |

With text selected in a reply, `y` copies it, `c` cites it and `s` asks about it in a side chat.

### Diffs, pull requests and the sidebar

| Where | Key | Does |
|---|---|---|
| **Diff** | `]f` / `]c` | Next file or change. `[` goes back. |
| **Diff** | `za` `zM` `zR` | Fold files |
| **Pull request** | `h` / `l` | Previous or next tab: Summary, Guide, Timeline, Code |
| **Pull request** | `]m` / `]c` | Next comment or code block. `[` goes back. |
| **Pull request** | `j` / `k` | In the Guide, next or previous stop |
| **Linked Items** | `j` `k` `gg` `G` `o` | Move through the list and open one |
| **Sidebar** | `j` `k` `gg` `G` `o` | Move through threads and open one |
| **Sidebar** | `/` | Search threads |
| **Sidebar** | `r` `x` `n` | Rename, settle, or start a new thread |

## Make it quieter

Open **Settings → Keybindings → Keyboard mode** to turn off the pet, the light, or Vim in the composer. The other keys keep working, and the composer still shows the name of the mode. Without Vim in the composer, `Esc` takes you straight to the chat.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/keyboard-mode-dark.png">
  <img src="./assets/keyboard-mode-light.png" width="100%" alt="The Keyboard mode settings, with a switch each for Vim keys, Vim in the composer, Mode pet and Focus light">
</picture>

## Also in here

- **Usage rings** in the chat header, with session and weekly usage for each account
- **A model picker** that keeps models and effort together
- **A compact composer** on new chats

## Install

Built for T3 Code **0.1.18-nightly.20261223.6701**. Check yours in **About T3 Code**; other versions may not work.

1. Download the zip from the [latest release](https://github.com/dancorreia-swe/t3code-frontend/releases/latest) and unzip it somewhere permanent.
2. In the desktop app, open **View → Use Custom Frontend…**
3. Paste the path of the unzipped folder and choose **Trust and Use**.

Changed your mind? **View → Restore Bundled Frontend** takes you back.

> [!NOTE]
> It changes only the interface. Your threads, settings and agents stay as they are. The build doesn't update itself when T3 Code does, and a custom frontend can do anything the app can, so only use ones you trust.

## Credits

An unofficial build of [T3 Code](https://github.com/pingdotgg/t3code) (MIT). The pet is [Bloub](https://github.com/NorbertBodziony/bloub) by Norbert Bodziony, modified here. The original flat bot is by [Jérémy Perret](https://github.com/jeremy-prt/bloub).

The plush code and art are under PolyForm Noncommercial 1.0.0, so **this build is for noncommercial use only**. All licenses are in the zip's `licenses` folder.
