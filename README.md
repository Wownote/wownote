<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/wownote-horizontal-on-dark.svg">
    <img src=".github/assets/wownote-horizontal.svg" alt="Wownote" width="260">
  </picture>
</p>

<h3 align="center">A browser for the notes your AI agent writes</h3>

<p align="center">
  AI agents build web pages in seconds, with charts, animations, even small apps. But most notes apps are made for
  plain text, and browsers aren't made for notes. Wownote solves both problems: it's a notes app that shows web pages,
  with your AI agent beside them to change any part you pick.
</p>

<p align="center"><a href="https://github.com/Wownote/wownote/releases/latest"><b>Download the latest version</b></a></p>

<p align="center">
  <img src=".github/assets/wownote-demo.gif" alt="Wownote: asking for a note about the solar system, getting it as a web page that moves, then picking parts of another page for the agent to change" width="900">
</p>

## What Wownote does

- **Describe a note, and an agent makes it.** Say in your own words what the note is for. Your AI agent writes it as
  a web page in your notes folder, with nothing to copy out of a chat, and the page opens as soon as it's ready.
- **Works with the AI agent you already use.** Wownote supports 17 AI agents, so you keep the agent and the account
  you already have. Whichever you choose can build a page, and change it later when you ask in plain words.
- **Built-in components save your agent tokens.** Wownote comes with 22 components, such as charts, timelines, tabs
  and quizzes, and teaches your agent how to use them. The agent writes one short tag instead of the code behind a
  chart, so a page takes fewer tokens and matches your Wownote theme.
- **Point at what's wrong, and say how to fix it.** When a page is almost right, pick the blocks, an area or the
  words that need work, and say what should change. Your agent gets exactly the parts you picked.
- **Mind maps from an outline** (new). A mind map is a plain Markdown list. Change the text or the map, and
  the other follows.
- **Boards** (new). Put cards, flowchart shapes and whole notes on one canvas, and connect them with arrows.
  Boards are .canvas files, which Obsidian opens too.
- **Graph view** (new). See every note and every link between them, following your files as they change. Pick a few
  notes there and send them to your agent with a message.
- **A history of your notes with Git.** Wownote commits your changes for you, with the message already written, and
  pushes them to GitHub or another server.
- **Passwords and keys in your notes.** Wownote encrypts them inside the note, and only your passphrase opens them.
  While they're locked, nothing on your computer can read them, your agent included.

## Your notes stay yours

- There's no account and no telemetry: Wownote collects nothing about you or how you use it. Notes stay plain
  Markdown, HTML and .canvas files in your folder, and Obsidian can open the same folder.
- A note's scripts run in a sandbox that keeps them away from your files and other programs. A note reaches no
  network unless you allow hosts in Settings.
- Your agent sends your request, and the notes it reads, to its maker, as it would outside Wownote.

## Download

Get the file for your system from the [latest release](https://github.com/Wownote/wownote/releases/latest).

- Windows may say it protected your PC. Choose **More info**, then **Run anyway**.
- The first time, macOS won't open it. Open **System Settings → Privacy & Security** and click **Open Anyway**.

**Why does my computer warn me before Wownote opens?** Because Wownote isn't signed, and signing costs money every
year. Wownote began as its author's tool for their own notes, and is now shared for others to use. Making money from
it isn't the plan for now, so there's no budget for signing. On Windows 11 with Smart App Control turned on, Windows
blocks unsigned apps outright, so Wownote can't run there.

To make pages with AI, install one of the agents Wownote supports: Claude Code, Codex, OpenCode, Qwen Code, Crush,
Aider, Goose, GitHub Copilot CLI, Grok Build, Kimi Code, Mistral Vibe, Open Interpreter, Kiro CLI, Antigravity CLI, Amp,
Pi or GigaCode CLI. Writing and reading notes works without one.

## Questions and bug reports

[Ask a question](https://github.com/Wownote/wownote/discussions) in Discussions, or
[open an issue](https://github.com/Wownote/wownote/issues/new/choose) for a bug or an idea. For a security problem, follow [SECURITY.md](SECURITY.md) instead.

## Source code

Wownote's source isn't public yet. One day it may be. Until then, this repository holds the releases, and is the place
for questions, bug reports and ideas.
