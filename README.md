# My T3 Code frontend

My custom frontend for the T3 Code desktop app. It changes only the interface, so your threads, settings and agents stay as they are.

## What's different

- **Keyboard mode**, somewhere between Vim, Homerow and Zellij. `Esc` for Normal, `i` to write, `f` to click anything, `v` to select text, `m` to pick a message, `space` for a leader menu, `?` for every key.
- **Panes:** `Ctrl+h/j/k/l` moves between the sidebar, chat, composer, terminal and side chats, and a light marks the focused one.
- **Mode pet:** a small plush in the composer that changes shape and color with the mode.
- **Usage rings** in the chat header, with session and weekly usage per account.
- **Model picker** that keeps the models and effort slider together.
- **Compact composer** on new chats.

Keyboard mode is on by default. `Ctrl+Alt+G` turns it off and on.

## Install

Built for T3 Code **0.1.18-nightly.20261223.6652**. Check yours in **About T3 Code**; other versions may not work.

1. Download the zip from the [latest release](https://github.com/dancorreia-swe/t3code-frontend/releases/latest) and unzip it somewhere permanent.
2. In the desktop app, open **View → Use Custom Frontend…**
3. Paste the path of the unzipped folder and choose **Trust and Use**.

**View → Restore Bundled Frontend** takes you back. The build does not update itself when T3 Code does.

A custom frontend can do anything the app can, so only use ones you trust.

## Credits

An unofficial build of [T3 Code](https://github.com/pingdotgg/t3code) (MIT). The pet is [Bloub](https://github.com/NorbertBodziony/bloub) by Norbert Bodziony, modified here; the original flat bot is by [Jérémy Perret](https://github.com/jeremy-prt/bloub). The plush code and art are licensed under PolyForm Noncommercial 1.0.0, so **this build is for noncommercial use only**. All licenses are in the zip's `licenses` folder.
