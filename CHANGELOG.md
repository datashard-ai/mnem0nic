# Changelog

All notable changes to mnem0nic are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

These are the files for running the memory service; the program is unchanged.

### Added

- **AWS template.** `aws/mnem0nic.cfn.yaml` sets the memory service up on one EC2 server.

### Changed

- **The container downloads the search models by itself** before the service starts, and pins release 0.16.0.

## [0.16.0] - 2026-12-29

### Changed

- **The memory takes less disk.** Tool calls and the log for paired Macs are stored compressed, and the numbers used to
  search by meaning take less room. On a store of 2.3 GB the index is now 1.4 GB. Searches give the same results.
- **There is nothing to do.** After the upgrade the background process converts your memory by itself, a piece at a time
  (about a minute for 2.3 GB), and you can go on working meanwhile. The file gets smaller once nothing has happened for a
  minute; that needs free disk space of about twice the size of the index.
- **From this version on, open sessions move to a new version by themselves**, at their next memory request. No restart
  and no `/mcp reconnect`. A session opened with 0.15.0 or before keeps working, but searches the notes by words alone
  until it is closed or you type `/mcp reconnect mnem0nic` in it (in Codex, restart).
- **An older mnem0nic cannot open a memory that this version has opened.** The README says how to go back
  ("Going back to an older version").

## [0.15.0] - 2026-12-29

### Changed

- **Search finds more of what was only said in a conversation.** The saved conversations now have a search model of their
  own, `shimmer-multilingual` (34 MB, once), which also finds a message that uses other words close to yours. In our
  test of 45 questions whose answer is only in a reply, `search` had it in its results for 42, against 33 before. Notes
  are searched as before. When no message holds every word, the answer says that these are the closest ones.
- **The model comes by itself.** After the upgrade the background process downloads it and indexes your conversations;
  until it has finished, search works as before. The index takes about 2 MB of disk for every 1,000 messages, and the
  background process about 120 MB more memory while you search.
- **To do without it,** delete `models/shimmer-multilingual-b55d696f` in the store; it is not downloaded again unless you
  run `mnem0nic embed`.
- **`mnem0nic doctor` has a new line, "Chat search model".**
- **After an upgrade, open Claude Code sessions need no restart.** Type `/mcp reconnect mnem0nic` in each one: it moves
  to the new version and the chat stays open. This works for the upgrade to 0.14.0 too. Codex still needs a restart.
  `mnem0nic install` and the README now say so.

## [0.14.0] - 2026-12-28

### Before you upgrade

- **`mem_search` is gone, so a permission rule that names it covers nothing.** If you allow tools one by one, a rule for
  `mcp__mnem0nic__mem_search` no longer covers memory search: allow `mcp__mnem0nic__search`,
  `mcp__mnem0nic__timeline` and `mcp__mnem0nic__get_observations` instead (with the name your install gives the server).
- **Change any skill or instruction of your own that calls `mem_search`** to call `search`.
- **Restart open Claude Code and Codex sessions after the upgrade.** Each keeps the memory server it started with, and
  still lists `mem_search`.

### Changed

- **`search` now looks in the saved conversations too.** Until now a search of the notes could not find a thing that
  was only said in a reply, and an empty answer did not say so. `search` now answers with the table of notes, then a
  block "From the saved chat" with at most 5 messages, each with the session and seq to read around it with
  `memory_get`. The last line of every answer says what was searched, by words only or by words and meaning, and what was
  left out and why: a type, obs_type, concepts, files or date filter, a later page, or a missing search model.
- **The AI's own calls to its memory are never among the results**, and do not use up the places for results. That is
  its memory tools, and `mnem0nic search`, `save` and `resume` when it runs them as a command; a command that only
  mentions them (a commit message, a search of the code) is found like any other.
- **`get_observations` opens session summaries and prompts.** Pass `S12` for a session summary and `P34` for a prompt, as
  `search` shows them. A record whose messages are saved ends with a line that names the session and the seq range, and
  the `memory_get` call that reads them (two calls, for the start and the end, when the turn is too long for one). A
  note imported from claude-mem has no such line.

### Removed

- **The `mem_search` tool is no longer offered to the AI.** `search` does what it did, and also reads the saved
  conversations. The step-by-step reading it guided is `search`, then `timeline`, then `get_observations`. The
  instructions, the workflow text and the session start no longer mention it. The local HTTP door keeps its answer for
  `/search` and adds the saved-chat block and the last line to it.

## [0.13.0] - 2026-12-27

### Before you upgrade

- **The upgrade of your memory is one way.** The first run changes the format of the search index, and an older
  mnem0nic cannot open it afterwards. To be able to go back, stop the background process
  (`mnem0nic daemon stop`), copy `~/.local/share/mnem0nic` somewhere else, and then upgrade.
- **Upgrade every paired Mac before you use `mnem0nic forget`.** Until your first delete, a Mac on 0.12 goes on
  syncing. After it, that Mac receives nothing logged after the delete, notes and sessions too, until you
  upgrade it.
- **Restart open Claude Code and Codex sessions after the upgrade.** Each keeps the memory server it started with.

### Added

- **After Claude Code compacts a chat, the agent gets your own requests back, in your words.** The text a session
  starts with then opens with what you asked in that session, up to 3,000 characters, the newest and the first
  kept when they do not all fit. `[context] compaction_note = false` switches it off.
- **Notes wait for a usage limit instead of being lost.** When a limit or a sign-out stops the note calls,
  mnem0nic waits until the time the message gives, or 30 minutes, and tries one call before the rest. Any other
  failure is tried again after 5 minutes, 30 minutes and 2 hours. `mnem0nic doctor` and the start of a session
  say what is waiting.
- **`mnem0nic notes retry` writes the notes that failed for good.** It says how many calls that takes on your plan
  and asks first. `--since DATE` takes only the newer ones.
- **`mnem0nic forget` deletes for good:** a note, a session, a project, or every project that lives only in
  temporary folders. It shows what goes and asks first. The text is removed from the files and the search index,
  no import, rebuild, sync or restore brings it back, and your paired Macs delete it too. Either Mac can delete
  what the other wrote. It does not touch Claude Code's own chat files, claude-mem's database, a backup you made,
  or the old data a restore set aside. The first delete rewrites the whole index and can take a minute.
- **`mnem0nic backup` and `mnem0nic restore` copy your memory out and put it back,** checked file by file. A
  restore over a store that holds data needs `--replace`, and moves the old data aside instead of deleting it. A
  restore that is stopped half way is finished or undone by the next one, by `mnem0nic reindex`, or by the
  background process. Notes this Mac wrote after the backup are only in the data set aside.
- **`mnem0nic stats` shows what is stored,** per project and in all, and **`mnem0nic export`** writes your notes,
  summaries, to-dos and checkpoints as files you can read.

### Fixed

- **Claude Code's summaries of a compacted chat are no longer stored as if you had typed them.** The ones already
  stored stay in the files but no longer show up in search, in `sessions` or in the counts.

## [0.12.0] - 2026-12-08

### Changed

- **Search by meaning now works in more than 100 languages, and across them.** The search model is now
  `blink-multilingual-64M` (Minish, MIT licence) in place of `potion-retrieval-32M`, which was English only. A
  question in one language finds a note in another: an Italian question finds an English note, and an English
  question an Italian one. Search in English is unchanged: the right note comes first as often as before, and
  words still hold the first places.
- **The search model is 268 MB, downloaded once.** The old one was 130 MB. `mnem0nic install` and
  `mnem0nic embed` download it as before. Each of its three files is checked against a fixed size and checksum
  after the download, and a download that does not match is refused.
- **After you upgrade, you do nothing.** The background process downloads the new model by itself, once, the next
  time it starts. A turn that ends in Claude Code or Codex starts it, so this works with notes off and with no
  paired Mac too. It does so only when the new model is missing, the old model's folder is there, and the new
  model has never been placed in your memory before. So a normal upgrade fetches it, and these are left alone: a
  memory set up with `--no-model`, one where you deleted the old model's folder before upgrading, and one where
  you delete the new model's folder after the upgrade, to switch search by meaning off (also after
  `mnem0nic reindex`). Until the download finishes,
  search matches words only. When the model is there, the background process indexes every note by meaning
  again, and until it is done search by meaning covers only the notes indexed so far (the old and new indexes
  are never mixed, and search by words is not affected). On our test Mac (an M5), a store of about 190,000 records took under a minute in all, download
  included. `mnem0nic doctor` says when the new model is still downloading or missing.
- **The download is careful with your disk and your network.** It asks for about 800 MB of free disk space (the
  download, and room for the new index) and with less it waits, logs it, and `mnem0nic doctor` says how much it
  needs and how much there is. If the disk fills during the download, the half-downloaded files are deleted.
  If the download fails, for example offline, or no data arrives for 60 seconds, it is tried again every 30
  minutes while the background process runs, and `mnem0nic embed` fetches the model at once. A slow connection
  is not cut off while data keeps arriving. It runs in a process of its own,
  so a stalled download never blocks `mnem0nic embed`, and stopping the background process stops it. A model
  folder you left incomplete is moved aside (`...incomplete-<time>`) instead of making the download fail
  again. `mnem0nic embed` says when it waits for a download that is already in progress.
- **A memory service or container fetches the new model when it starts after the upgrade,** by the same rules.
  With no route to the internet, search stays on words only and it tries again every 30 minutes.
- **Replacing the old model's vectors holds your store for less time.** They are dropped in one step: 1.4 s
  instead of 4.5 s on a store of 191,535 vectors (measured on a debug build), where a hook or a save waits at
  most 5 s for the store.
- **The old model's folder stays, and you can remove it by hand.** It is
  `~/.local/share/mnem0nic/models/potion-retrieval-32M-6fc8051f` (130 MB; under `$MNEM0NIC_HOME` instead if you
  set it). It is needed only to go back to 0.11: with it there, the older release finds its model and needs no
  download. Remove it only once `mnem0nic doctor` shows the new search model present: removing it while the
  download is still pending stops the automatic download, and `mnem0nic embed` then fetches the model.

## [0.11.0] - 2026-11-23

### Added

- **`mnem0nic dream answer` prints excerpts from your notes that answer a question for one of your Datashard's
  sections.** `mnem0nic dream answer --section NAME "question"` searches only the projects mapped to that
  section and prints up to `--limit` excerpts (1 to 20, default 5), each with the project, the note's date
  (UTC day), its type, its title and up to 600 characters of its text. `--json` prints the same as one JSON
  object with the keys `section`, `question` and `answers`. The question is searched by words and, with the
  search model downloaded, by meaning, inside the command: no background process is started and no model is
  called. Notes of type `sensitive`, `security_note` and `security_alert`, notes of an excluded project and
  session ids never appear; each excerpt is redacted again on the way out, with every built-in pattern on. A
  path inside the folder of a mapped project is shown relative to it, and every other absolute path (two
  parts or more from `/`, a path from `~`, your home folder) becomes `<local path>`. A path with a space in it
  is replaced whole only when a quote, a backtick or a bracket opens it. A project that shares a folder with a
  mapped one is read only if it is mapped to the same section. When no note answers it prints
  `No note of the projects mapped to <section> answers that.` and exits 0. Nothing is sent to Datashard.
- **`mnem0nic dream patterns` finds what recurs across a project's sessions and logs it on this Mac.** For each
  mapped project it groups the notes of the last `--days` days (default 30) by their stored search vectors: a
  group is a note and its nearest notes, and counts only with at least 3 sessions on at least 3 different
  days. There is no similarity cut-off; the tightest groups come first and the first `--max-calls` (default
  10) each make one call to Claude (`claude -p`, through your own Claude login, on your plan and never an API
  key), which says whether the group is one recurring thing and words it about the system, naming no person.
  Each call sends the group's notes, redacted and with local paths cut, to Claude. The command prints how many
  groups and calls there will be before it makes any, asks nothing, then prints the notes without a vector
  yet, if any, and each judged group (`<project>: N notes, S sessions, D days, distance X.X` and its verdict
  or why it was not judged), and ends with `shadow: nothing was sent to Datashard`. Each judged group is appended to `dreaming/patterns.jsonl` in the memory folder
  (readable only by you), with its distance, so you can see how tight a real pattern is. It needs Claude
  Code signed in with a paid Claude plan and the notes' search vectors (`mnem0nic embed`).
- **A `[datashard]` table in `config.toml` turns dreaming on.** `url` is the address of your Datashard (`https`,
  or `http` only on `127.0.0.1` and `localhost`) and `[datashard.sections]` maps a project name to a section.
  Both `dream` commands make one request before they run, a `GET` of
  `<url>/.well-known/oauth-protected-resource` that must answer 200 within 5 seconds with no redirect followed,
  and otherwise print `mnem0nic: dreaming is off: <url> did not answer` on standard error and exit 1; with no
  `url` they print `mnem0nic: dreaming is off: config.toml has no [datashard] url` and exit 1. A `url` with a
  login, a query or a fragment is refused. Where `config.toml` has an `[http]` table, which is how mnem0nic runs
  as a memory service, `dream` is off unless `[datashard]` says `in_service = true`; then anyone who can run
  mnem0nic on that machine can print excerpts of the shared store for a mapped section. A mistake in the
  table stops no hook and no other command, only `dream`, which names the key. An older mnem0nic rejects a `config.toml` that has a
  `[datashard]` table, and cannot look up the project until it is removed.
- **Email addresses and phone numbers are redacted when text is stored.** Two new built-in patterns, `email` and
  `phone`, replace an address or a phone number with its country code with `<redacted type='NAME'/>`, like
  every other built-in. Git remotes, `noreply` addresses, package and image names such as `react@18.2.0`,
  versions, IP addresses, ISO timestamps, a `+` and a date or an epoch time (`+2026-11-15`, `+1731628800000`)
  and a short signed number (8 to 10 digits, no separator) right after `=` stay as they are. Some code-like
  strings are redacted too (`name@1000.service`, `foo@bar.baz`): over-redaction, never a leak. `disabled`
  switches either off. Text stored before this release is not rewritten.

## [0.10.1] - 2026-11-13

### Added

- **`mnem0nic doctor` and `mnem0nic sync status` now say whether each paired Mac runs the same mnem0nic as
  this one.** `doctor` warns, naming the Mac to upgrade, when the two sync versions differ, because only then
  can records wait for an upgrade. When only the mnem0nic version differs it notes both versions and does not
  warn, since Macs upgraded on different days are normal and sync fine. `sync status` shows `same_version` for
  every paired Mac (`null` until it has said its version) and the version of this Mac's mnem0nic at the top.

## [0.10.0] - 2026-11-12

### Added

- **Each Mac tells the other which version it runs.** When two Macs sync, each now says its sync version and its
  mnem0nic version. `mnem0nic sync status` shows both for every paired Mac, with how many of its records wait
  here for an upgrade, and `mnem0nic doctor` adds them to its sync lines. A Mac that says nothing (0.9.1 and
  older) counts as sync version 0, and the two keep syncing both ways.
- **A record a Mac can't read yet is kept, and added after you upgrade it.** Before, a Mac that met a kind of
  record it did not know tried three times, quarantined it and went on, and nothing sent the record again after
  the upgrade. Now, when the sender is on a newer sync version, the record is kept whole and set aside, the
  records after it keep arriving, and `mnem0nic doctor` warns, names the Mac that sent them and says to upgrade
  the Mac that holds them. The next start of the background process after the upgrade, or the next sync, adds
  the record, with no need for the other Mac to be there. A record that fails to apply is tried again and
  quarantined after three failures, as before. This release adds no new kind of record, so none is set aside
  between Macs on this release.

### Changed

- **Records an earlier release quarantined as an unknown kind come back, once.** The first time this release
  opens a store, the log of each paired Mac with such a quarantined record is taken again from its start.
  Records already held are matched and skipped, so nothing doubles. It costs one pass over that Mac's log.
  Records quarantined for any other reason are tried once more in that pass.
- **A background process of a different build is stopped.** An older process cannot open the upgraded store.
  Now the first command that upgrades the store asks a background process of a different build to finish its
  job and exit, and a hook that finds one does the same, then starts a new one as soon as the old one has
  gone. Before, a hook only woke the old process.
- **The store format moves to 8.** An older mnem0nic can't open a store this release has opened, and says so;
  there is no downgrade.

## [0.9.1] - 2026-11-08

### Changed

These three changes are for people running the memory service, in a container or on a server. The first is off
unless you set a variable. The other two apply wherever their condition holds, on a Mac too: a machine with no
`git` program, and a machine whose `config.toml` has a `listen` under `[http]`.

- **`MNEM0NIC_DOOR_REQUIRED=1` makes a door that is not configured a failed start.** With the variable set to
  `1`, `true`, `yes` or `on` (in any letter case; unset, or any other value, leaves it off),
  `mnem0nic daemon serve` refuses to start, and says why, when `config.toml` cannot be read or has no `listen`
  under `[http]`. Before, such a daemon started with no door, served nothing and exited after 15 minutes
  idle, so a container restarted every 15 minutes with nothing wrong in its log. Without the variable the
  start is as before.
- **`mnem0nic search` and `mnem0nic resume` work where there is no `git` program.** Before, they stopped with
  `No such file or directory (os error 2)` on a machine without `git`, as in the container image, unless the
  search was run with `--all-projects`. A machine without `git` is now treated like a folder outside Git: its
  branch is `no-git`.
- **`mnem0nic doctor` passes on a memory service.** When `config.toml` has a `listen` under `[http]` and no
  coding agent on the machine has mnem0nic's hooks, the "Hooks" check is now information ("no client hooks
  here: this is a memory service") and no longer a failure, so `doctor` exits 0 on a healthy service. The
  lines for each agent's hooks still warn. Without a `listen` under `[http]`, the check fails as before.

## [0.9.0] - 2026-11-08

### Added

- **A Linux x86_64 release file.** `mnem0nic-x86_64-unknown-linux-gnu.tar.gz` and its checksum are now
  published, built in CI like the aarch64 file and scanned for leaked paths before it is published. `install.sh`
  picks it on Linux on x86_64 (Intel or AMD), and `install.sh --system` installs the memory service on either
  aarch64 or x86_64. This is for the memory service only: the personal tool is still for Macs with Apple
  silicon, and is not supported on x86_64.

The program is unchanged apart from its version.

## [0.8.2] - 2026-11-08

### Added

- **A JavaScript client for the memory service's door**, in `clients/typescript/`: one file, `mnem0nic.mjs`, on
  the standard `fetch` (Node 18+, Bun, Deno, Cloudflare Workers) with no dependencies, the types in
  `mnem0nic.d.mts`, and a README. It matches the Python client: a `503` is repeated up to three times, any other
  failure throws `Mnem0nicError`, and the token goes only to the address you give it, with no redirect followed.

The program is unchanged apart from its version.

## [0.8.1] - 2026-11-08

### Added

- **A Linux release file.** `mnem0nic-aarch64-unknown-linux-gnu.tar.gz` and its checksum are now published, so
  `install.sh --system` installs the memory service on Linux on aarch64: the binary, a `mnem0nic` user and a
  systemd service that is enabled but not started. The file holds the program, the licence and the third-party
  notices for the Linux build. It is built with the same path-removal flags as the Mac file and scanned for
  leaked paths before it is published.
- **The Python client for the memory service's door** is now in this repository, in `clients/python/`: one
  file, `mnem0nic.py`, with no dependencies, and a README. It repeats a `503` up to three times, raises
  `Mnem0nicError` for any other failure, and sends the token only to the address you give it.

The Mac program is unchanged apart from its version.

## [0.8.0] - 2026-11-08

### Added

- **mnem0nic can run as a memory service for scripts and agent pipelines.** Configure `[http]` in `config.toml`
  and the daemon serves a small JSON API over HTTP, behind a bearer token read from an environment variable:
  `/ping`, `/save`, `/search`, `/timeline`, `/work-state/write` and `/work-state/read`, with the meaning of the
  MCP tools of the same names. A save is written before the call returns, so a search sees it at once. The
  door checks the token before it reads a request body, answers `503` while its 32 connections are in use,
  refuses a request that carries an `Origin` header and a body over 4 MiB, and speaks plain HTTP, so keep it on
  `127.0.0.1` or a private network. It is off by default, and nothing changes on your Macs. See Running as a
  Memory Service in the README.
- **Notes for that service are written through your own model provider.** A save with `"mode": "extract"`
  queues a note written through any Anthropic-compatible `/v1/messages` endpoint you set in
  `[observer] api_base_url`, with the key in `MNEM0NIC_OBSERVER_API_KEY`. This is the one place mnem0nic uses an
  API key, set by you and billed per token by your provider; the cost is not tracked. The text, title and
  metadata are redacted before they are stored or sent. The provider URL must be `https` (a provider on the same
  machine excepted), and a redirect is never followed, so the key cannot be sent anywhere else. A save answers
  `"extraction": "unavailable"` when no provider URL or key is set, and a save over the redaction limit (about a
  million characters) is refused with a 400. The default `"mode": "verbatim"` calls no model.
- **`install.sh --system` for Linux on aarch64** installs the binary and a systemd service that restarts when it
  stops, and prints the steps to configure it. Release 0.8.0 publishes the Mac file only, so on Linux the
  installer stops at the download until a Linux file is published.

## [0.7.0] - 2026-11-05

### Added

- **`mnem0nic eval` measures whether search finds the right past note.** It makes its questions when you run
  it, from your own notes: a note's title is the question and that note is the right answer, which costs
  nothing. It copies your index, search models, stored records and settings file to a temporary folder (keep
  about as much free disk space as those take together), asks each question through the prompt hook Claude
  Code runs, and removes the copy. Your notes are only read, and the questions are kept in a private `eval`
  folder in your store; the background process your sessions use is neither started nor stopped. It prints
  counts only: how often the right note came first, how often it was among the notes handed over (`--limit`,
  1 to 20, default 5), and the hook's median and 90th-percentile time. A run uses the first 200 questions of
  each set; `--questions N` changes that. `--paraphrases N` also asks Claude to reword a question for N notes:
  it prints how many `claude -p` calls that takes and asks yes or no, makes no more than it said, and sends
  those notes' text to Claude through your own Claude login, on your plan and never an API key. `eval` needs
  Claude Code signed in with a paid Claude plan. The first run on a store is a baseline, not a pass or a fail:
  `mnem0nic eval --save-baseline base.json` keeps the numbers, and `mnem0nic eval --against base.json --fall 2`
  exits 1 if a reported percentage fell by more than 2 points.

## [0.6.3] - 2026-11-04

### Changed

- **mnem0nic now records a Claude Code session that you sent to another provider.** An example is Claude Code
  on GLM through Z.ai, with the API key and URL set in the terminal. Claude Code then reports a token login,
  not a Claude plan, so mnem0nic used to switch itself off for that session: nothing was recorded and no past
  work was offered. It now records the session and writes its notes through your own plan; the notes never use
  that key. Two consequences: the session's turns go to Anthropic through your plan, not to the provider the
  session used, and the session is handed notes from the project's earlier sessions, so those notes can reach
  that provider. Exclude the project if that must not happen (see Privacy in the README). Sessions on Amazon
  Bedrock, Google Vertex or Microsoft Foundry are still not recorded, and neither is a Claude Code session whose
  key and URL are set in Claude Code's `settings.json` instead of the terminal. Codex is unchanged: it was never
  switched off this way.

## [0.6.2] - 2026-11-03

### Added

- **`/mnem0nic` in Claude Code.** Type `/mnem0nic search "redis queue"`, `/mnem0nic sessions` or
  `/mnem0nic doctor` in a Claude Code session to see the command's output there, as it is. `mnem0nic install`
  adds the command and `mnem0nic uninstall` removes it. It runs only commands that read memory; anything that
  changes it, such as `uninstall`, `pair` or `daemon stop`, and `search --all-projects`, `--project` and `--home`, still runs only
  in a terminal. Only you can run it: Claude can't call it on its own. Quote your words as in a terminal
  (`/mnem0nic search "what's new"`). Run `mnem0nic install` again to get it.

## [0.6.1] - 2026-11-03

### Fixed

- **Sync works when mnem0nic was started from somewhere whose PATH lacks `/usr/sbin`.** On a Mac,
  mnem0nic reads the machine's hardware id with `ioreg`, and it now finds that program by its full path.
  Before, a process started from such a place could not sync: it failed with `running ioreg: No such
  file or directory`.
- **`mnem0nic doctor` warns about a failed background job for 7 days, then counts it as older.** A
  failed job is never retried or deleted, so one failure used to keep the Background jobs line at a
  warning for good. Now only a failure from the last 7 days warns; older ones are counted on the same
  line (`older than 7 days: 3 (newest 8 days ago)`) and the line is `[ok]`, unless a waiting job is stuck.
- **`mnem0nic doctor` no longer prints an empty Projects section when it couldn't read the store.** The
  text report leaves the section out; `--json` still has an empty list.
- **`mnem0nic doctor` refuses a store folder that is a symbolic link,** as the rest of mnem0nic does. It
  reports a failed Store check instead of reading through the link.

## [0.6.0] - 2026-11-03

### Added

- **`mnem0nic doctor` says whether mnem0nic is working.** It checks the store, the hooks, the background
  process, the search model, the notes and background jobs, and sync, and names the command that fixes
  most problems. It only reads: it changes nothing in your memory, starts nothing and prints no
  conversation or note text. It exits 1 only if the store is missing, can't be read or is newer than the
  program, or neither Claude Code nor Codex has the hooks. `mnem0nic doctor --json` prints the same
  checks, and every project, for scripts.

## [0.5.0] - 2026-10-30

### Added

- **Text inside `<private>` tags is never stored.** `<private>…</private>` is removed from your
  prompts, the agent's replies, and the input and output of tool calls, and from imported claude-mem
  history, before anything else is done to the text: before it is cut to its stored length, redacted,
  stored, sent to the notes model or sent to a paired Mac. Five more tags are treated the same way, which
  with `<private>` makes the six that claude-mem removes: `<claude-mem-context>`, `<system_instruction>`, `<system-instruction>`,
  `<persisted-output>` and `<system-reminder>`. The rules are claude-mem's: an opening tag may carry
  attributes, a closing tag ends the earliest opening tag of its name that is still open and everything
  between goes, nested and overlapping blocks are removed whole, names are case-sensitive, and a tag
  with no closing tag is left as written, so `explain how <private> works` is kept. A tool call's input
  is cleaned string by string, so it stays valid JSON. A prompt that is only private text is not stored
  at all: no message, no prompt record, no note.
- **Excluded projects.** `excluded_projects = [...]` under `[capture]` in `config.toml`, or
  `MNEM0NIC_EXCLUDED_PROJECTS` (comma-separated), which replaces the file's list. Patterns are
  claude-mem's (`*`, `**`, `?`, a leading `~`, the whole path or just the folder's name, `dir/**` also
  matches `dir`), and the file also takes claude-mem's form, one comma-separated string. A session is
  tested by the folder it runs in and by its project's root: a pattern that matches the project's root
  (the root itself, or `parent/**`) excludes every session in that project, and a pattern that matches
  only a subfolder excludes the sessions started there. In an excluded project every hook returns at once, on Claude
  Code and on Codex: nothing is stored or noted, and no start-of-session context or past work is
  handed back; the only thing a hook records is how far each excluded session's transcript was read (a
  session id and a number, in `excluded-offsets/`), so removing an exclusion never brings back what was
  typed meanwhile. A note queued before the project was excluded is not written, `mnem0nic
  import-claude-mem` leaves out the project's history (each row is also tested by the folder its own
  session or call recorded, a call with none by its session's, then the project), and `work_state_write` answers "Not saved". Searching, reading and
  `save_memory` still work. Hooks and note jobs read the file every time; the background process reads the
  environment variable only when it starts, so run `mnem0nic daemon stop` after changing it. An older
  mnem0nic rejects a `config.toml` that has a `[capture]` section, and cannot look up the project until
  it is removed.
- **Three more secrets are redacted:** GitLab access tokens (`glpat-…`, including the longer ones with
  dot-separated parts), Hugging Face user tokens (`hf_…`) and npm access tokens (`npm_…`).

### Changed

- **Calls to Datashard's tools are no longer stored at all.** Before, the call's input was kept and
  only its result was replaced by a note. Now there is no message and no tool record for the call, its
  result goes nowhere, the notes model never sees it, and the claude-mem import skips it. A tool counts
  when its name contains `datashard`, in any letter case, and a Codex `exec` script that calls one is
  left out too. Records stored by an earlier version are not rewritten (their results stay replaced),
  but the notes model no longer reads them.
- **The notes model gets each tool input and output cut on its own.** Each is cut to at most 16,000
  characters, keeping the first 60% and the last 30% of the limit, and the tool calls of one turn share
  about 160,000 characters of tool text (the characters kept: the cut markers and escaping come on
  top), so a short field leaves what it does not need to the longer ones. The gap is now
  marked `<elided chars="…" original_size_chars="…" reason="oversize" />`, which names the original
  size. It was 2,000 characters a field and 40,000 for a turn, which cut a 6,400-character output in a
  turn of 19 tool calls to about 1,050. Long outputs now reach the notes model in more detail, so a turn
  with large outputs uses more of your plan's allowance.

### Known limits

- The agent's reply and tool calls in a turn whose prompt was only private text are still stored, as
  claude-mem does, and may quote what you wrapped. The tool calls are filed with the turn before.
- `<private>` tags are not removed from a chat you paste without them, from anything already stored,
  or from text written through `save_memory`, `work_state_write`, a checkpoint or Claude Code's memory
  notes synced between your Macs.
- A `<private>` block that opens in one string of a tool call's input and closes in another is not
  removed, so that the stored input stays valid JSON. A mention of an opening tag earlier in the same
  text as a real block goes with it, as in claude-mem.
- A `config.toml` that cannot be read, or whose `[capture]` section is mistaken, excludes nothing.
- The project root is matched by its real path, so a pattern written through a symlink matches the
  folder a session was started in but not the root. Imported claude-mem sessions that recorded no
  folder (most of the old ones) are judged by their project alone.
- A note queued before a project was excluded learns the session's folder from its tool calls, so a
  session with no tool call is judged by its project's root alone.
- An imported claude-mem record's id is made from its text before private blocks come out, and it must
  not change, so that your Macs hold the record once. A short private value, such as a PIN, could
  therefore be guessed from the id and the stored record.

## [0.4.0] - 2026-10-29

### Added

- **More secrets are redacted.** Temporary AWS key ids (`ASIA…`), the value after
  `AWS_SECRET_ACCESS_KEY` or `AWS_SESSION_TOKEN`, Slack `xapp-` and `xoxe-` tokens, Google API keys,
  claude-mem's own keys, PGP private key blocks, the credential in any
  `Authorization` header (Basic and Token as well as Bearer), `Cookie` and `Set-Cookie` values, and the
  user and password in a URL. A `password` value of four characters is now taken (a bare number needs six
  digits, so `password=1234` stays as it is and `"1234"` in quotes is redacted); a quoted value is
  taken whole, spaces and all; and secrets are found inside the JSON of a tool call, and after a line
  break in it.
- **A `[redaction]` section in `config.toml`.** `generic` switches on two patterns that go by the name
  alone (`generic_password` for names such as `DB_PASSWORD`, `generic_token` for names such as
  `NPM_TOKEN`), `disabled` switches built-in patterns off by name, `custom` adds your own as
  `{ name, regex }`, and `log_matches` keeps counts. `MNEM0NIC_REDACT_GENERIC` and
  `MNEM0NIC_REDACT_LOG_MATCHES` take precedence over the file; a variable set in your shell does not
  reach an import that an already-running background process performs, so put the setting in
  `config.toml`. The generic patterns are off by default, so `NPM_TOKEN=…` and `DB_PASSWORD=…` are
  still stored as written until you switch them on.
  - A mistyped key, a `custom` entry without a name and a regex, a name in `disabled` that is not a
    built-in, and a custom pattern whose name or regex does not work are each skipped with a warning on
    stderr, and the rest of the section applies. A typo cannot switch a built-in pattern off, and a
    custom regex that stops compiling keeps the last version of its name that worked.
  - A section with a value of the wrong type, or a `config.toml` that cannot be read or is not valid
    TOML, is not used: the settings that last loaded without a warning stay in force (kept in
    `redaction.last-good.toml` in the memory folder), or the built-in patterns if there are none.
  - An older mnem0nic rejects a `config.toml` with this section and cannot look up the project until
    it is removed.
  - A hook or command reads the section the first time it redacts something. The background process
    reads it at the start of each claude-mem import; the memory server reads it when it first saves a
    note and keeps those settings, so restart Claude Code or Codex after a change.
- **A match log.** With `log_matches` on, `redact.log` in the memory folder gets a `pattern,count` line
  for each replacement, never what was found. It is readable only by you and stops growing past 1 MiB.

### Changed

- **A redacted secret is now marked `<redacted type='NAME'/>`,** where `NAME` is the pattern that
  found it, instead of `[redacted]`. The notes model is told what the marker means. Records stored
  before this keep `[redacted]` and any secret an earlier version let through; they are not
  rewritten. What a paired Mac sends you is stored as that Mac sent it.
- **A prompt that is only a `<task-notification>` block is no longer stored,** and gets no note. It
  is text a background agent sends back to the agent, not something you typed. The replies and tool
  calls after one are still stored.
- **Imported claude-mem records keep the ids 0.3.2 gave them,** although the new patterns change the
  text they hold. Update both paired Macs together: a Mac still on 0.3.2 can hold such a record twice
  when an updated Mac sends it one that the new patterns changed, and a copy made that way stays after
  the Mac is updated.

### Known limits

- A secret that is a bare number in JSON, such as `{"token": 12345678}`, is replaced by a marker, and
  the marker is not a JSON number, so the text is not valid JSON afterwards, as before. In a note's
  `metadata` that drops the note's `metadata`.
- Redaction does not cover `work_state_write`, checkpoints, or Claude Code's memory notes synced
  between your Macs.
- A single prompt, reply or tool input longer than 1,048,576 UTF-16 code units is not scanned: it is
  stored as the marker `<redacted type='oversize'/>` alone, so a very large paste is not kept.

### Fixed

- **A secret across the cut in a tool call was stored half kept.** Tool-call text was cut to 300
  characters before it was redacted, so a secret that straddled the cut was partly stored, and a
  private key whose last line fell past the cut was stored as raw key text. It is now redacted before
  it is cut.
- A test only: `an_observer_job_killed_mid_call_resumes_without_duplicate_notes` no longer races on its
  fake `claude`'s marker file (it killed the daemon before the fake had removed the marker).

## [0.3.2] - 2026-10-29

### Changed

- **The small re-ranker added in 0.3.0 is now off by default.** On real history it added about 40 to
  70 ms to each question it reordered without a clear gain in the results. Turn it on with
  `rerank = true` under `[search]` in `config.toml`, or with `MNEM0NIC_RERANK=true`. Only `true`,
  `on`, `yes` or `1` count as on (in `config.toml`, write `on` and `yes` in quotes: unquoted they are
  not valid TOML and make the whole file unreadable); anything else leaves it off, and an older
  `rerank = false` line is still valid. `mnem0nic install` and `mnem0nic embed` download its 18 MB
  model only when it is on, and a model already downloaded stays. A `config.toml` that cannot be read
  now leaves it off. A memory server that is already running keeps its setting until its session is
  restarted; the notes handed over with each prompt follow `config.toml` at once. The keyword-first
  order of results is unchanged.

## [0.3.1] - 2026-10-28

### Fixed

- **A model download that stops no longer hangs `mnem0nic install` or `mnem0nic embed`.** If the
  search model or the re-ranker sends nothing for 60 seconds, the download is given up with a
  message. `mnem0nic install` carries on without it; run `mnem0nic embed` later to try again, and a
  search model download that was cut picks up where it stopped.
- **A to-do you updated after a `mnem0nic reindex` could keep showing its old status.** Reindex gave
  entries written before 0.2.0 an ordering number above every newer one, so a newer update to the same
  item lost to them. Reindex now keeps later updates on top. An update that was already hidden stays
  hidden until you write it again.
- **The background sync log no longer fills with lines about your own Mac.** Each Mac found itself on
  the network and logged "refused a machine that is not paired". It now ignores itself, so such a
  line in that log means some other machine tried to connect and is not paired. Lines already in
  the log stay.

## [0.3.0] - 2026-10-28

### Added

- **A small re-ranker puts the best results of a question in order.** When you ask for five
  results or more and your question is six words or more with nothing that looks like code or a
  path, a small model (TinyBERT, 18 MB, run by the memory daemon) reads the first ten results with
  your question and puts the best match first. It applies to `search`, `mem_search` and the past
  work handed over on every prompt. `mnem0nic install` and `mnem0nic embed` download it once, next
  to the search model; if that fails you are told, and search works without it. Turn it off with
  `rerank = false` under `[search]` in `config.toml` or `MNEM0NIC_RERANK=false`; an older mnem0nic
  rejects a `config.toml` that holds that key until the line is removed.

### Changed

- **Search puts the notes that match your words first.** Notes found by your words keep the first
  places, and the two nearest in meaning take the last two of the results (the first ten at most), so the note you meant
  comes first more often. It applies to `search`, `mem_search`, `memory_search` and the past work
  handed over on every prompt, whenever five results or more are asked for; fewer results keep the
  earlier order. Nothing is downloaded and no setting changes.

## [0.2.2] - 2026-10-26

### Added

- **Past work on every prompt, as claude-mem's `CLAUDE_MEM_SEMANTIC_INJECT`.** With
  `semantic_inject = true` under `[search]` in `config.toml`, every prompt of 20 characters or more
  reaches Claude Code or Codex with the project's best-matching notes, up to `semantic_inject_limit`
  (5 by default), so the agent sees past work before it starts. Off by default. `mnem0nic install`
  adds the hook; run it again after upgrading.

### Changed

- **Search by meaning works from install.** `mnem0nic install` now downloads the search model (130 MB,
  once) and indexes your history in the background; `--no-model` skips it, and `mnem0nic embed` still
  fetches it later. Without a network, install finishes and tells you to run `mnem0nic embed`.

## [0.2.1] - 2026-10-26

### Fixed

- **claude-mem history imported on two paired Macs is no longer kept twice.** 0.2.0 gave each
  imported record a new id on each Mac, so two Macs that had both imported the same claude-mem
  history each held all of it twice after their first sync. An imported record's id now comes from
  the record itself, so it is the same on every Mac. The first time mnem0nic runs after the upgrade,
  it removes the copies already doubled in the background, keeping each Mac's own. Before it removes
  anything it copies the search index to `index/metadata.before-0.2.1.sqlite` in its folder, which
  you can delete once you're happy. Your record files are not changed.
- **A Mac restored from a backup stays paired.** If it wrote more after the restore than it had lost,
  0.2.0 took it for a copy of itself, gave it a new identity and unpaired it from your other Macs.
- `mnem0nic reindex` works on a store holding a project from your other Mac that was never opened
  on this one, and keeps this Mac's own copy of each record.
- Session start no longer says sync with your other Mac has failed while it works: the Mac that
  answers no longer saves the other's passing port as its address.
- Session start returns its context even when a sync round cannot be queued.
- Looking for your other Mac on the network takes 3 seconds; it now happens at most once every 30
  seconds instead of on every hook.
- `mnem0nic install` asks to import claude-mem's history only until it has been imported.

## [0.2.0] - 2026-10-26

### Added

- **Your Macs in step.** Run `mnem0nic pair` on two of your Macs and type the six-digit code one of
  them shows. From then on, whenever both are on the same network, they sync your memory between
  them: notes, session summaries, prompts, to-do lists, checkpoints, and Claude Code's own memory
  notes. There is no server and no account; only Macs you paired take part, and the link between
  them is encrypted.
- **Catching up.** Both Macs keep working while apart and catch up when they meet again, with nothing
  sent twice. A record that cannot be applied is set aside after three tries instead of blocking the
  rest. If the same Claude Code note was edited on both, the later edit is kept, the other stays in
  its history (`mnem0nic notes history NAME`), and the next session start says so.
- **New commands:** `mnem0nic pair`, `devices`, `unpair`, `sync status`, `sync now`,
  `notes history` and `project merge`.

### Changed

- **A project is named after its Git remote** (`org/repo`), so it keeps its memory when its folder
  moves, every clone and worktree of a repository shares it, and it has the same name on each of your
  Macs. Memory recorded under the old folder-based names stays where it was and is still found.
- After pairing, macOS keeps the sync port open for mnem0nic and starts it only when your other Mac
  connects; nothing runs while you're idle. `mnem0nic uninstall` removes it.

## [0.1.3] - 2026-10-25

### Added

- **`mnem0nic install` brings your claude-mem history over.** When claude-mem's database is on your
  Mac, it asks whether to import it (Enter means yes), and imports it without asking when there is
  no terminal to answer. `--no-import` skips it. The import only reads claude-mem's database, and
  running it again adds only what is new.

## [0.1.2] - 2026-10-25

### Changed

- **`mnem0nic import-claude-mem` finds your claude-mem history on its own,** where claude-mem keeps it,
  even if you moved claude-mem's data folder. `--db` is only needed for a copy kept somewhere else.
- **Clearer messages:** if there is no claude-mem database, the import says where it looked.
  `mnem0nic install` points to the step-by-step guide for moving from claude-mem.

## [0.1.1] - 2026-10-25

First public release.

### Added

- **One-command setup.** `mnem0nic install` sets up capture and the MCP tools for all your projects, in
  Claude Code and Codex, and backs up each settings file it changes. `mnem0nic uninstall` removes
  them again; `--purge` also deletes your memory.
- **Capture** of Claude Code and Codex sessions: prompts, replies, and tool calls with their input and
  output, with recognised secrets redacted.
- **Notes after every turn,** written through each CLI's own paid plan: Claude Code turns with Claude
  Haiku, Codex turns with `codex exec`.
- **Paid plans only.** Each CLI is set up only when it is signed in with its own paid plan, and checked
  again at every session start and before every note. API keys, Amazon Bedrock and Google Vertex AI
  are never used.
- **Search** by words, and by meaning once `mnem0nic embed` has downloaded the model.
- **claude-mem compatibility:** the same MCP tools by name, and `mnem0nic import-claude-mem` to bring
  your history over.
- **Install script** that checks each download's SHA-256 checksum.

[Unreleased]: https://github.com/datashard-ai/mnem0nic/compare/v0.14.0...HEAD
[0.14.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.14.0
[0.13.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.13.0
[0.12.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.12.0
[0.11.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.11.0
[0.10.1]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.10.1
[0.10.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.10.0
[0.9.1]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.9.1
[0.9.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.9.0
[0.8.2]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.8.2
[0.8.1]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.8.1
[0.8.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.8.0
[0.7.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.7.0
[0.6.3]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.6.3
[0.6.2]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.6.2
[0.6.1]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.6.1
[0.6.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.6.0
[0.5.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.5.0
[0.4.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.4.0
[0.3.2]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.3.2
[0.3.1]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.3.1
[0.3.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.3.0
[0.2.2]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.2.2
[0.2.1]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.2.1
[0.2.0]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.2.0
[0.1.3]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.1.3
[0.1.2]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.1.2
[0.1.1]: https://github.com/datashard-ai/mnem0nic/releases/tag/v0.1.1
