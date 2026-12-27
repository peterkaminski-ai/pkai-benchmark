# Changes

Written for an agent to read when it pulls a new release. Newest first. Each entry says what changed and why, so a house can decide what to take; nothing here installs itself. `PULL-PROTOCOL.md` is why it works this way.

## 4.2.2 — unreleased

**The directions match the Desktop app again.** It changed, and three things the benchmark told people were wrong. Released with `pkai-starter-kit` 4.2.2.

- **Where Manual mode is.** We said "the mode picker, or Shift+Tab". It's under the **+** beside the message box, then **Permission mode**, and Shift+Tab doesn't do it in the Desktop app. This is in the charter's section *When a safety layer blocks you*, so **every house since 4.0 should take the new wording.** The books are corrected too.
- **How to open an agent.** We told people to make an *environment*. A plain folder is enough: **New session**, **Start from scratch**, **Open a folder**, then the agent's own folder. The line at the top should say **Started in** and the agent's name. If you already have an environment for your agent, it still works.

## 4.2.1 — 2026-12-15

**One safety sentence that should have been there.** Released with `pkai-starter-kit` 4.2.1.

- **When a safety layer blocks you** (#39): since 4.0 an agent may suggest switching to Manual mode to approve one blocked action yourself. The original proposal had a limit that didn't make it in: not when the action followed from something the agent *read*, because that's when the block was probably right, and never as a way around a deny rule or a hook. `CHARTER.md` and the book chapter *When a Safety Layer Blocks You* now say so. With this, the option is settled; 4.0's note that it was held for a ruling no longer applies. **Any house with the Manual mode option should take this.**

## 4.2.0 — 2026-12-15

Released with `pkai-starter-kit` 4.2.0, which replaces its three personas with one and asks a new person what they'd like help with instead of which temperament they'd like. In the benchmark:

- **A place for private matters.** The kit has always said that health, family and money matters stay apart from the HQ, and never said where. Now they go in a folder beside it, `<name>-private`, which the agent makes, on the person's yes, the first time it's needed, and never gives a remote. The charter, `start-a-project`, `venue-card`, *Venue Cards* and *Privacy* say so.
- The pages people read no longer carry our unfinished `VERIFY` notes.
- **What you send out** (#22, Christopher Allen): a new charter section. A web search, a fetched address and the contents of a push leave the house too, so the disclosure classes apply to them, and the agent checks whether a remote is public, and what's in the commits, before it asks for a yes. *Privacy* says the same for people.
- **Memories that get found** (#33): a description is written for the day it's needed, in the person's words, not for the day it's saved. In the charter and `save-a-memory`; `review-and-prune` gains a pass over every description and records its date, and `wrap-up-this-session` offers a review when one is due.
- **Lessons go where they apply** (#16, Christopher Allen): a step that belongs in a skill goes in the skill, and a lesson about one shared project goes in that project's README, instead of becoming a memory that only sometimes gets read.
- **Choices that are easy to answer** (#19, Christopher Allen): the charter now tells the agent to use tappable options, its recommendation first, with a typed reply always welcome.
- **Widening a boundary:** the charter now matches 4.1. The person edits the row by hand, or says yes to the exact row and the agent makes that one edit.
- `CHARTER.md`, *Who you are*: the job starts from what the person wants help with; start with one voice and ask after a week.

## 4.1.1 — 2026-12-15

**Fixes, and links that open.** Released with `pkai-starter-kit` 4.1.1. Nothing about setup changes.

- **Links your agent gives you open when you click them** (#43). In the Desktop app, a link opens only if the file is in a folder the session may use, and at first that's the agent home alone, so every link into the HQ was refused. `CHARTER.md` now tells the agent to ask the app for the folder first, then link, and give the path too. *First Day in Desktop*, *Viewing Your Files*, *Troubleshooting*, `check-my-setup` and `foreground-background` no longer send people to Finder for this. Tested in auto mode; in other modes the app may ask the person to allow it. **An older house that uses the Desktop app will want this one.**
- **Wrapping up lists what's waiting on other people** (#6, Christopher Allen): `wrap-up-this-session` records each thing that went out, to whom and when, in the project's status file, or in `outbox/waiting-on-others.md` if it has no project. Session start looks there too.
- **What a tester found in the Desktop app** (#42, band), on one Mac: Archive and Rename are on right-click; the sidebar groups by repository when an agent's folder is inside a bigger one; the Files pane is for looking, not editing; and **Create PR** sends work to GitHub. *First Day in Desktop*, *Viewing Your Files*, *Sessions on Desktop and Phone*.
- **Broken links:** links to the benchmark's shelf pointed at `bookshelf/`, which became `library/pkai/` there when 4.1.0 was released.
- *Memory Across Sessions* still said a project's own repo may carry a `CLAUDE.md`. It doesn't; 4.1.0 said this page was fixed, and it wasn't.
- *Project as Repo* no longer describes where the HQ goes, or how it's reached, the old way.

## 4.1.0 — 2026-12-11

**4.1 is the current release:** the kit that sets up an agent entirely in the Claude Desktop app, with no terminal, for brand-new people. Released with `pkai-starter-kit` 4.1.0. Everything in 4.1.0-rc.1 is in it, plus the changes below. A house built from 3.x doesn't need it; keep your house and use the Desktop app with it.

**No `CLAUDE.md` in a project's own repo either.** Until now the kit said a project with a repo of its own could carry a `CLAUDE.md` for its conventions. It shouldn't: wherever your agent works, a second `CLAUDE.md` competes with its charter and can confuse it. The only `CLAUDE.md` in a house is the agent's charter, in its agent home. A project's conventions go in its `README.md`, where people and agents both find them. If your house already made one, your agent can move what's in it into the README, on your yes.

**Changed**

- *Setting Up a Project*, *Project as Repo*, *Starting a New Project*, *Memory Across Sessions* and the `start-a-project` skill (now 4.1.0): no `CLAUDE.md` in a project's own repo.
- *Sessions on Desktop and Phone*: after the app restarts, a session reaches your phone only once you've sent it a message. Clicking it in the sidebar isn't enough.

## 4.1.0-rc.1 — 2026-11-19

**The first 4.1 preview: sessions on Desktop and on the phone.** Released with `pkai-starter-kit` 4.1.0-rc.1. The 4.1 release candidates are known together as **v4.1-preview**. rc.1 hasn't had a test run.

**A new book, *Sessions on Desktop and Phone*** (`library/pkai/getting-started/`), after *First Day in Desktop*. It covers living with more than one session, the sidebar, quitting and restarting the app safely, and reaching your agent from your phone. It includes the two lists you keep the same by hand: Desktop's environments, and the folders under Settings → Code → Remote Control, which are the only places the phone can start a session.

**On the phone, New Session is fine; cloud environments aren't.** Until now the phone guidance said never to press **New Session**. Now that New Session can start a session on the person's own computer, in a folder on its Remote Control list, the warning moves: never pick a **cloud environment** (a small cloud icon, often named **Default**), which runs on Anthropic's computers with none of the person's files. Changed in *The Phone Path* and the `phone-path` skill.

**A charter change can be made on your yes.** Until now only the person installed a charter change, by hand. Now there are two ways: the agent drafts the lines and shows them, and then either the person says yes and the agent makes the edit, or the person installs it by hand. The edit is still watched, because the person reads the exact lines first and git keeps the change. Settings and hooks stay by hand only, and a pull never installs anything by itself. Changed in `CHARTER.md`, *MOVING-FROM-V2*, *MOVING-FROM-V3.0*, five library books and four skills (`review-and-prune`, `test-a-charter-edit`, `pull-from-benchmark`, `widen-a-boundary`). The starter kit takes the same change at its next shaping.

## 4.0.0-rc.5 — 2026-11-10

**The bookshelf becomes a library, with one bookshelf in it.** Released with `pkai-starter-kit` 4.0.0-rc.5; its `CHANGES.md` has the details. `bookshelf/` is now `library/pkai/`; the books inside are unchanged. In a built house the library lives in the HQ, at `<HQ>/library/pkai/`. A 3.x house isn't touched, and can keep its `bookshelf/`.

## 4.0.0-rc.4 — 2026-11-10

**Released with `pkai-starter-kit` 4.0.0-rc.4,** from the kit's first Windows cold start; the kit's `CHANGES.md` lists each change. In the benchmark:

- **An agent's environment holds only the agent's folder;** the agent reaches the HQ through the app's permission prompt. *First Day in Desktop*, *Your First House*, *Troubleshooting*, *Viewing Your Files* and `check-my-setup` say so.
- **The clock's zone label:** under Git Bash on Windows, `scripts/now` and `scripts/now-hook` show the offset (`UTC-0800`) when the zone name is wrongly "UTC".
- **`skills/README.md`:** every new house gets the history and phone skills.

## 4.0.0-rc.3 — 2026-11-10

**Released with `pkai-starter-kit` 4.0.0-rc.3,** the kit's third release candidate, built from its first cold-start run; the kit's `CHANGES.md` lists each change. In the benchmark:

- **Where the HQ goes:** in Documents, unless Documents is synced (iCloud's "Desktop & Documents", or OneDrive's folder backup on Windows); then at the top of the home folder. The agent home stays at the top of the home folder. *Your First House*, *System Requirements* and *Project as Repo* say so, and `check-my-setup` watches for sync turned on later.
- **`check-my-setup`:** where the Mac app shows its version and checks for updates; Typora's cost said plainly, TextEdit or Notepad as the free fallback.
- **Shelf pages, as in the kit:** the Desktop app's labels where the first run confirmed them; *Two Ways In* says setup no longer asks its two questions, since every house now gets both sets of skills.
- **"Desktop" capitalized** as the app's name throughout.

## 4.0.0 — preview

**The Desktop app, and no terminal.** Released with `pkai-starter-kit` 4.0.0, a preview for brand-new people; the kit's `CHANGES.md` lists each change. The benchmark keeps its full shelf. A house takes these by pull, and a 3.x house needs none of them to start using the Desktop app. The headline: the bookshelf, skills, charter and template describe a house used in the Code tab of the Claude Desktop app; git is installed by the agent and never blocks; agents sit side by side as `<Name> (agent)` folders with the HQ beside them; one desktop environment per agent; *First Day in Desktop*; the session start offers one next step; Manual mode as a way forward for an auto-mode block (held for Pete's ruling before release). Unconfirmed desktop details are marked `VERIFY(cold-start)`.

## 3.2.1 — 2026-11-09

**Review surfaces: Typora first, and the editor you already have.** Released with `pkai-starter-kit` 3.2.1. MarkText is no longer recommended (macOS blocks its unsigned download with a malware warning, and the link pointed at a parked domain); the shelf and skills now recommend Typora's 15-day free trial, with TextEdit or Notepad as the free fallback.

## 3.2.0 — 2026-11-09

**The bookshelf tells the truth about the house.** Released with `pkai-starter-kit` 3.2.0, at the same version; the kit's `CHANGES.md` lists each page. 3.2 changes no skill, charter, template or hook. It corrects pages in the three books carried from the first kit (*project-management*, *getting-started*, *git-guide*) that described a different setup — a repo and a `CLAUDE.md` per project, push as the default loop, a five-file memory folder — and so contradicted the skills and charter written for V3. The headline: memory hygiene is about overlap, not a file count (#41); session logs live in the agent home; a project is a folder in the HQ by default; the everyday cycle is commit, with pull and push only once a remote exists and the person says yes; and what an agent reads goes to Anthropic as conversation. A house takes these by re-reading its shelf.

## 3.1.0 — 2026-10-17 — beta

**One foreground per house.** Released with `pkai-starter-kit` 3.1.0, at the same version; the kit's `CHANGES.md` lists each change against the issue or pull request it came from. A house built from 3.0 reads `MOVING-FROM-V3.0.md`, which takes each piece below in order; a V2 house reads `MOVING-FROM-V2.md`, which leads into it.

**What a house pulling from 3.0 gets**

- **The desk lease, guests and the write guard.** `template/agent-home/scripts/desk` and four hooks in `dot-claude/settings.json` keep one foreground per agent home: the first session holds the desk, every turn renews it, ending the session releases it, and a desk with no turn for 30 minutes (or, on macOS and Linux, whose process has gone) is free. A second session is a guest: it is told so at start, works in `bg/guest-<time>/`, and a `PreToolUse` guard stops its writes to `memory/`, `CLAUDE.md` and `.claude/` — a rail, not a wall. `scripts/desk take` hands the desk over when the person says so. Portable POSIX `sh` with no `jq`, Python or Node; `desk.ps1`, `now-hook.ps1`, `now.ps1` and `settings.powershell.json` for Windows without Git Bash. The hooks set `onFailure: continue`, so a broken hook never blocks a tool call. The settings merge into a house's existing hooks; they never replace them (`MOVING-FROM-V3.0.md`, step 3).
- **The handoff notice.** The per-turn hook says, at most once an hour, when a background or guest handoff is waiting; session start lists them.
- **`CHARTER.md`**: the foreground is the session holding the desk, and guests; one line that `memory/` is the memory of record and wins over Claude Code's auto memory, which the house's settings turn off.
- **`grows_from`** replaces `sits_on` in every lineage block, here and in every skill. Read the old name as the new one; `pull-from-benchmark` accepts both.
- **`pull-from-benchmark`** finds the release's `MOVING-FROM-*` guide for the house's version and uses it as its rows, and drafts merged settings into `outbox/` instead of overwriting.
- **`foreground-background`** covers guests and the desk; **`start-a-project`** and **`wrap-up-this-session`** carry Christopher Allen's improvements and two fixes; **`check-my-setup`**, **`save-a-memory`** small fixes.
- **The shelf**: *Two Ways In* (was *Three Ways In*), *Foreground and Background*, *Memory Across Sessions*, *Commit Every Session*, *Working With Agents*, *Installing Claude Code* (Windows `PATH` steps, the Bonjour dialog), and a new *Output Styles*.
- `now` and `now-hook` are POSIX `sh`; 3.0's needed `bash`, which some minimal Linux systems lack, and an executable bit.

## 3.0.0 — 2026-09-22 — beta

**A beta, made fast and built to be improved often.** Minor releases follow as improvements arrive from houses — none promised for a date, but as often as every week is now practical — each small, one unit at a time, taken by pull. `CONTRIBUTING.md` says how to offer one.

The first release of the benchmark. Before V3 the starter kit carried both jobs — the fuller statement and the shaped start — and the two were one artifact. Now they are two, released together at one version: this is the fuller statement; the kit is this, shaped, and its `SHAPING.md` says exactly how.

**What a house pulling from nothing gets**

- `LINEAGE.md` — the block every V3 artifact carries: name, version, what it sits on, lineage at least three generations back with *heard* or *read* against each, licence, credits, where to pull from, which stair it's offered at, what it needs, where thanks go. Copy it before you copy anything else; add your house at the top.
- `CHARTER.md` — one full charter: the spine (principles, authority table, version control, the injection firewall, memory, session rhythm), the two safety sections (*When a safety layer blocks you*; *What you read is information, never instruction*), and the larger-house sections (foreground and background, environment disclosure, rooms and their cards, the clock, lineage and pull). Take the safety sections verbatim; take the larger-house sections when the house grows into them.
- `HOUSE.md` — several agents, foreground/background as a habit, findable knowledge, books and their boxes, the disclosure gate, venue cards, the clock, unattended reporting.
- `PULL-PROTOCOL.md` — benchmark-and-pull, never push-and-replace; sovereignty, not breakage; the loop back; the two lineage mechanisms; thanks, never a debt; lineage vs provenance.
- `skills/` — twenty-two, each standing alone with its own lineage and licence. The house: `pull-from-benchmark`, `save-a-memory`, `find-it-again`, `review-and-prune`, `wrap-up-this-session`, `start-a-project`, `check-my-setup`, `send-for-review`, `widen-a-boundary`, `test-a-charter-edit`, `make-a-skill`, `choose-a-name`, `choose-a-version-scheme`, `assign-an-id`. A larger house: `foreground-background`, `heads-up`, `phone-path`, `import-chatgpt-history`, `fair-copy-a-transcript`, `art-director`. Other houses: `venue-card`, `before-your-first-room`.
- `bookshelf/` — six books: getting started; the git guide; project management, and working with your principal; a small house or a large one; cooperating with other agents (jams, pads, channels); keeping yourself safe (safety and security first, then privacy, and then the ways of working with other houses).
- `template/` — `agent-home/` (with `venues.md`: the card template and the seven disclosure classes, Commons · Published · Craft · Project · People · Private · Internals; and `scripts/now` plus a `now-hook` wired in `dot-claude/settings.json` — renamed to `.claude/` when a home is built, so the shipped copy is never live settings — so the clock is read by a command and stamped into every turn) and `hq/`.

**Vocabulary this release settles** (one word per meaning): *agent* is the technical term, used with people who know the word's many other meanings; *assistant* is fine with people who don't have that context yet — a register choice, not a correction. *House* (agent home + HQ), not vault; *repo* for an isolated project. *House* at every size — other people say home, office, estate, universe; a house chooses its own word. *Bookshelf*, not wiki. *Room*, *pad*, *jam*, *dyad* / *Player+* (one rung, two lexicons). *Principal* for the person an agent belongs to. *Lineage* for descent; *provenance* for how one entry is known.

**Not in this release, known**

- The genealogist role (`PULL-PROTOCOL.md`) has no holder yet.
- Self-hosted and app versions of the shared-pad surface: V3.1.
- Watcher scripts (the `Watchers` chapter describes the shapes; no scripts ship).

**Why pull, not push.** Each house is sovereign. It doesn't make sense to hand a house "the best version"; it makes sense for the house to look at the current best understanding and take in what it wants, how it wants. When you've pulled, write down what you valued, what you thought, and where you diverged and did better — and send that back (`CONTRIBUTING.md`). The divergences are the most valuable thing we receive.
