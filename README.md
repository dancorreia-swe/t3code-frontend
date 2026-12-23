<h1 align="center">T3 Code, but <code>:wq</code></h1>

<p align="center">
  My frontend for the <a href="https://github.com/pingdotgg/t3code">T3 Code</a> desktop app.<br>
  Vim keys, click hints, and a small plush that knows which mode you're in.
</p>

<p align="center">
  <a href="https://github.com/dancorreia-swe/t3code-frontend/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#keys">Keys</a> ·
  <a href="./assets/demo.mp4">Video in full quality</a>
</p>

<p align="center">
  <a href="./assets/demo.mp4"><img src="./assets/demo.webp" width="100%" alt="Typing a message, pressing Escape for Normal mode, moving between panes, opening a thread by its hint letters, copying a message, selecting lines, then opening the model picker, all from the keyboard"></a>
</p>

## Meet the pet

It lives in the composer and changes shape and color with the mode. The light on the focused pane follows the same mode.

| | Mode | Get there | What it's for |
|:-:|---|---|---|
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-insert.png"><img src="./assets/pet-insert.webp" width="56" alt="Green blob"></picture> | **Insert** | `i` | Writing, like any other text box |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-normal.png"><img src="./assets/pet-normal.webp" width="56" alt="Violet ghost"></picture> | **Normal** | `Esc` | Every key is a shortcut |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-hints.png"><img src="./assets/pet-hints.webp" width="56" alt="Blue ghost"></picture> | **Hints** | `f` | Letters appear on everything you can click. Type them. |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-message.png"><img src="./assets/pet-message.webp" width="56" alt="Pink ghost with lines of text"></picture> | **Message** | `m` | Pick a whole message to copy, reply to or fork |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-visual.png"><img src="./assets/pet-visual.webp" width="56" alt="Amber capsule"></picture> | **Visual** | `v` or `V` | Select text or lines to copy, cite or ask about in a side chat |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/pet-leader.png"><img src="./assets/pet-leader.webp" width="56" alt="Indigo ghost"></picture> | **Leader** | `Space` | A menu for the rest: models, terminal, diff, files |

## Keys

Press `?` in Normal mode to see them all. These are the ones to learn first:

| Key | Does |
|---|---|
| `Ctrl+h/j/k/l` | Move between the sidebar, chat, composer and side chats |
| `J` / `K` | Next or previous thread |
| `j` `k` `d` `u` `gg` `G` | Scroll |
| `y` | Copy a block |
| `/` | Find in the chat |
| `Ctrl+g` | Back to Normal from anywhere, the terminal included |
| `Ctrl+Alt+G` | Turn all of this off, or back on |

## Make it quieter

Not into the pet or the light? Open **Settings → Keybindings → Keyboard mode** and turn off either one. The Vim keys keep working, and the composer still shows the name of the mode.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/keyboard-mode-dark.png">
  <img src="./assets/keyboard-mode-light.png" width="100%" alt="The Keyboard mode settings, with a switch each for Vim keys, Mode pet and Focus light">
</picture>

## Also in here

- **Usage rings** in the chat header, with session and weekly usage for each account
- **A model picker** that keeps models and effort together
- **A compact composer** on new chats

## Install

Built for T3 Code **0.1.18-nightly.20261223.6656**. Check yours in **About T3 Code**; other versions may not work.

1. Download the zip from the [latest release](https://github.com/dancorreia-swe/t3code-frontend/releases/latest) and unzip it somewhere permanent.
2. In the desktop app, open **View → Use Custom Frontend…**
3. Paste the path of the unzipped folder and choose **Trust and Use**.

Changed your mind? **View → Restore Bundled Frontend** takes you back.

> [!NOTE]
> It changes only the interface. Your threads, settings and agents stay as they are. The build doesn't update itself when T3 Code does, and a custom frontend can do anything the app can, so only use ones you trust.

## Credits

An unofficial build of [T3 Code](https://github.com/pingdotgg/t3code) (MIT). The pet is [Bloub](https://github.com/NorbertBodziony/bloub) by Norbert Bodziony, modified here. The original flat bot is by [Jérémy Perret](https://github.com/jeremy-prt/bloub).

The plush code and art are under PolyForm Noncommercial 1.0.0, so **this build is for noncommercial use only**. All licenses are in the zip's `licenses` folder.
