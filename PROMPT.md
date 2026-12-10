I want you to build me two connected systems for my AI coding agents (Claude
Code, Codex, Gemini CLI, Devin, Cursor and so on), across every machine I own.

1. A SHARED BRAIN: the rules and skills that every agent loads at the start of
   every session, so they all behave the same way.
2. A WIKIPEDIA: my own living knowledge base. Agents update it whenever
   anything significant happens and read it whenever they need to know about
   my projects, tools, people or past decisions.

Today each tool keeps its own instructions file and forgets everything between
sessions, so I repeat myself and the tools drift apart. The Shared Brain fixes
the behaviour problem and the Wikipedia fixes the memory problem. GitHub is the
single source of truth for both. Anything stored on a machine is a cache or a
checkout that can be deleted and rebuilt.

BEFORE YOU BUILD
Ask me for: my GitHub username, which AI tools I use, which machines I use and
what each is for, and whether I already have rules files or notes to import.
Then look at what each tool already has in my home directory and show me what
you would replace. Do not replace anything until I agree.

PART 1: THE SHARED BRAIN (a private GitHub repository)
What is in it:
- AGENTS.md: a short rules file that every session loads. Keep it under about
  12 KB, because every session of every tool pays for it. It holds only what
  applies to every task: how I want agents to work, what needs my approval
  (spending, publishing, deploying, merging, deleting), git habits, and a
  routing table of the form "for this kind of task, read this playbook first".
- playbooks/: longer documents, one per topic, read only when a task needs them.
- skills/: reusable skill packages in the standard SKILL.md format.
- catalog.json: an index of every playbook and skill, with an id, a one-line
  description, keywords, and the source and revision it comes from.
- A small command-line tool called "brain" (Python, standard library only) with
  these commands: install, sync, doctor, search, resolve, validate.
- A bootstrap script, so one command sets up a new machine.
- A remote-start file: a short message I can paste into a cloud or phone agent
  that cannot run the installer, telling it to read the rules and the
  Wikipedia straight from GitHub.
- Unit tests for the tool.

How it works on each machine:
- "brain sync" downloads the approved main branch (and any skill repositories
  named in the catalog) into a cache folder, builds a complete snapshot,
  validates it, and only then switches a "current" pointer to it in one step.
  If the download or validation fails, keep the previous snapshot and mark it
  stale. A stale session must say so and must not claim to be current.
- "brain install" links each tool's global instructions file (CLAUDE.md,
  AGENTS.md, GEMINI.md and so on) to the one rules file in the current
  snapshot. It backs up whatever was there and records every link in a ledger
  so the install can be undone.
- Put small launcher scripts ahead of the real tools on PATH. Each one checks
  freshness (at most once a minute, so many sessions starting together do not
  all hit GitHub), syncs if needed, then starts the real tool with its
  arguments untouched. Where a tool supports a session-start hook, add one that
  prints the rules revision in use, so I can see every session is current.
- "brain search <words>" returns a short ranked list from the catalog, and
  "brain resolve <id>" returns the path of one package. Agents read only that
  package, never the whole library.
- "brain doctor" reports the revision in use, whether it is fresh, and whether
  each tool's rules file is linked.

PART 2: THE WIKIPEDIA (a second private GitHub repository)
What it is for: a record that keeps growing for as long as I work. It is not
loaded into every session. Agents open it when a task touches something I have
worked on before, and they write to it at the end of any task where something
worth remembering happened.

What counts as significant:
- A decision I made and why.
- Something shipped, deployed, merged, released or retired, with the version,
  branch or link.
- Where something lives: repositories, folders, services, accounts, ports.
- How a hard problem was fixed, and what was tried that did not work.
- A preference or standing permission I stated.
- A change to my machines or tools.
Routine chatter, half-finished guesses and anything unverified stay out.

What is in it:
- Plain markdown pages, one per project, tool, person or decision. Each page
  starts with YAML frontmatter (title, created, updated, type, tags, sources)
  and links to related pages with [[wikilinks]].
- index.md: one line per page with a short summary. Agents read this first and
  open only the pages they need.
- log.md: one dated line per change, saying which agent and model made it.
- SCHEMA.md: these conventions, written down.
- A lint script that checks frontmatter, links and the index. It must print OK
  before any change is committed.
- A raw/ folder for untouched source material that is never edited.

Rules for writing to it:
- Date every fact. When a new fact contradicts an old one, keep both with
  their dates, say which is current, and note the contradiction in the log.
- Update the page, the index and the log in the same change, run the lint,
  then push.
- No secrets. Record where a credential is kept, never its value.
- A session that cannot push (a phone or cloud agent) files a short suggestion
  instead, and the next session that can push applies it.
- Old notes are history, not proof. Agents check the live state of a machine,
  repository or service before relying on what a page says.

HOW THE TWO CONNECT
The Wikipedia is cloned to a fixed folder in my home directory on each machine.
The Shared Brain's AGENTS.md is what makes agents use it, so it must contain
two rules: read the Wikipedia's index.md before guessing about my projects or
past decisions, and at the end of every task write any significant facts into
the right page. Without those two rules the Wikipedia will not stay alive.

HOW CHANGES GET MADE
Rules, playbooks and skills are edited in a normal checkout on a branch, never
in the cache. Run the tests and "brain validate", push, and open a pull
request. Assume agents may merge nothing in the Shared Brain without asking.
For the Wikipedia, ask me once whether agents may write and merge facts
without my review. Write each standing permission I grant into AGENTS.md with
its date.

CONSTRAINTS
- Do not touch credentials, login state, MCP server settings, model choices or
  permission settings.
- Run a secret scanner on every change before pushing to either repository.
- Only the short rules file is always loaded. Playbooks, skills and Wikipedia
  pages are read on demand.
- Keep one real copy of each skill. If several tools need the same skill in
  their own folders, link to the one copy instead of copying it: some tools
  list every copy at session start and I pay for each one.
- Test the installer in a temporary home directory before running it on my
  real one.
- Do not restart or interfere with sessions that are already running. Changes
  apply to sessions started afterwards.

BUILD IN STAGES AND SHOW ME EACH ONE
1. Both repositories created, with a draft AGENTS.md for me to review.
2. The brain tool and its tests.
3. The Shared Brain installed on this machine.
4. The Wikipedia, with its schema, index, log and lint, and first pages for
   this system and for whatever I told you about my projects and machines.
5. Instructions for a second machine and for cloud or phone agents.

DONE MEANS
- "brain doctor" on this machine shows a verified-fresh revision and every
  tool's rules file linked.
- A new session in each tool I use shows the shared rules and the revision.
- A change merged to main in the Shared Brain shows up in a new session.
- A new session, asked about something recorded in the Wikipedia, finds it
  through index.md without my help.
- A new session that finishes a task adds a dated fact to the Wikipedia, with
  the index and log updated and the lint printing OK.
- I can enrol a second machine in five commands or fewer.
- You tell me which of these you confirmed by running them and which you only
  configured.
