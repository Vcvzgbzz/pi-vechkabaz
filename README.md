# pi-vechkabaz

Connects [pi](https://github.com/earendil-works/pi) to ai.vechkabaz.com.

## Install

```bash
pi install git:github.com/Vcvzgbzz/pi-vechkabaz
```

Start `pi`. The first time, it asks for your API key (the site → Settings → API access).
Paste it and you're done: the default model becomes `vechkabaz/coder-max`.

Already had this server set up by hand in `~/.pi/agent/models.json`? The first start
replaces that entry with this one, keeps your key, and saves a backup next to the file.

## What you get

- **Models**, listed live from the server: `coder-max` (the default) and whatever else
  your account can use. Switch with `/model`.
- **`web_search`** and **`web_fetch`**: the model can look things up and read pages.
  Limited to 60 an hour.
- **`subagent`** (on `coder-max` only): hands a big read-only investigation, like
  mapping a codebase or researching a library, to a helper running on the server's
  second GPU, and gets a report back. The helper can read and search but can't edit
  files or run commands.
- `/vechkabaz-key` to change your key later.

**Memory**: pi remembers things between sessions, as small notes that are either global
(about you) or per project. They're stored on ai.vechkabaz.com under your account, so they
follow you to any machine; `/memory local` keeps them in `~/.pi/agent/vechkabaz-memory/`
on this machine instead, and `/memory cloud` moves them back.

- It saves when you ask ("remember that we deploy with `make ship`", or `/remember …`),
  when you correct it, when you state a preference, and when it works out something
  non-obvious about the project. Every save shows a `memory saved: …` line.
- Before each message, notes relevant to it are recalled automatically and shown to the
  model in full; you see a `↳ recalled …` line when that happens. Short replies and
  unrelated questions recall nothing. (Cloud mode only: the search runs on the server.)
- It looks notes up itself: before deploying, connecting to something or touching unfamiliar code,
  and when a command fails. Notes show their age and are treated as leads: the code wins, and a
  note that turns out wrong gets fixed.
- Memory is only used with models that run on ai.vechkabaz.com's own hardware. With a
  peer model (fable-711) pi sends no notes and the memory tool is off.
- At the end of each session it updates a short status note for the project (goal, what
  was done, next steps), so the next session picks up where you left off.
- `/memory` lists what's saved; `/forget project/<name>` deletes a note. In local mode the
  notes are plain markdown files you can read, edit or delete yourself.
- Notes you already had locally are uploaded the first time you start this version; the
  files are kept as a backup next to them.
- If a turn read web content, pi asks before saving anything from it.

**Status line** (below the input): whether your model is warm or will load on the next
turn, the subagent helper's state on `coder-max`, and a context-window bar. While a cold
model loads it counts down, based on how long that model's loads have recently taken.

**Turn receipt**: a dim line after each response, e.g. `read 12.4k fresh (41k cached)
in 13.1s · wrote 1.9k at 53.8 t/s · coder-max on B70`. Shown to you only; never sent to
the model.

**Subagents**: while helpers run, the block under the input shows each one's last few
actions (files read, searches). Their reports arrive as a styled card; ctrl+o expands.

**Themes:** `vechkabaz-dark` and `vechkabaz-light`, in the site's colors. Pick one in
`/settings` → theme.

**Screenshots:** paste with **Ctrl+V** (Cmd+V only pastes text in a terminal), or drag
the image file onto the pi window.

## Good to know

- Your key is stored in `~/.pi/agent/vechkabaz.json`, readable only by you.
- Every request made with your key is logged by the server, including each search and
  each page fetched.
- Memory notes are stored on the server with your account (up to 200 notes) and can be read
  by the server's admins, like your chats. Use `/memory local` to keep them on your machine.
- `VECHKABAZ_URL` points the extension at a different deployment.
