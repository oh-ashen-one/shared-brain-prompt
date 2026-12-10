# shared brain prompt

one prompt that gets an ai coding agent to build you two things:

1. **a shared brain**: one set of rules and skills that claude code, codex, gemini cli, cursor and your other agents all load at the start of every session, so they all work the same way.
2. **a wikipedia**: your own living knowledge base. agents read it when they need to know about your projects, tools, people or past decisions, and add to it whenever something significant happens.

both live in private github repos, and github is the single source of truth. whatever sits on a machine is just a cache that can be deleted and rebuilt. so every agent, on every machine you own, follows the same rules and remembers the same things.

the prompt is in [`PROMPT.md`](PROMPT.md), unchanged.

## how to use

1. copy the contents of [`PROMPT.md`](PROMPT.md).
2. open claude code, codex, gemini cli or cursor in your home directory.
3. paste the prompt and let it run.

before it builds anything, it asks you for your github username, which ai tools you use, which machines you use and what each is for, and whether you already have rules files or notes to import. then it looks at what each tool already has and shows you what it would replace. it won't replace anything until you agree.

## what it builds

**the shared brain** (a private github repo)
- `AGENTS.md`: a short rules file (under about 12 kb) that every session loads, with a routing table saying which playbook to read for which kind of task
- `playbooks/`: longer documents, one per topic, read only when a task needs them
- `skills/`: reusable skills in the standard `SKILL.md` format
- `catalog.json`: an index of every playbook and skill
- a `brain` command-line tool (python, standard library only) with install, sync, doctor, search, resolve and validate
- a bootstrap script so one command sets up a new machine
- a short remote-start message for cloud or phone agents that can't run the installer

`brain sync` pulls the approved main branch into a cache and only switches over once the new copy is validated. `brain install` links each tool's global instructions file (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md` and so on) to that one rules file, and keeps a backup so it can be undone. small launcher scripts check for updates before starting each tool.

**the wikipedia** (a second private github repo)
- plain markdown pages, one per project, tool, person or decision, linked with `[[wikilinks]]`
- `index.md`: one line per page, so agents read it first and open only what they need
- `log.md`: one dated line per change, saying which agent and model made it
- `SCHEMA.md`: the conventions, written down
- a lint script that has to print OK before anything is committed
- a `raw/` folder for untouched source material

facts are dated. if a new fact contradicts an old one, both stay with their dates and the page says which is current. no secrets go in: it records where a credential is kept, never its value.

**how they connect**
the shared brain's `AGENTS.md` has two rules: read the wikipedia's `index.md` before guessing about your projects or past decisions, and write any significant facts into the right page at the end of every task.

**safety**
it doesn't touch credentials, login state, mcp server settings, model choices or permission settings. it runs a secret scanner before every push, tests the installer in a temporary home directory first, and doesn't disturb sessions that are already running.

it builds in stages and shows you each one.

## done means

- "brain doctor" on this machine shows a verified-fresh revision and every tool's rules file linked.
- a new session in each tool you use shows the shared rules and the revision.
- a change merged to main in the shared brain shows up in a new session.
- a new session, asked about something recorded in the wikipedia, finds it through index.md without your help.
- a new session that finishes a task adds a dated fact to the wikipedia, with the index and log updated and the lint printing OK.
- you can enrol a second machine in five commands or fewer.
- the agent tells you which of these it confirmed by running them and which it only configured.

## license

mit. take the prompt and use it.
