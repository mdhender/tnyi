# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working in this repository.

## Project

`tnyi` holds the rules and documentation for **T'Nyi**, a turn-based 4X game (explore, expand, exploit, exterminate) in the style of the play-by-mail games of the 1980s.
Unlike those games, T'Nyi is played on the web: players submit orders and read turn reports through a web site, not by post or email.

The site is built with [Hugo](https://gohugo.io/) (extended) and the [Hextra](https://imfing.github.io/hextra/) theme, and organized by the [Diátaxis](https://diataxis.fr/) framework.

The module is `github.com/mdhender/tnyi`; never derive names from the local directory.
`go.mod` doubles as the Hugo module file, so Hextra is pulled in as a Hugo module, not as a Git submodule or a copied theme.

The application is built with Laravel for Go (Laravel's Go backend, module `go.laravel.com`; not the PHP framework) with a SQLite datastore.
The game is served at `https://tnyi.pbbgaming.com`; use that address in examples, not a placeholder.
The web interface is built with Inertia, React, and the Tailwind Catalyst UI kit (plus other Tailwind Plus components), the same as esv1, and follows esv1's screens and labels (such as signing in at `/login` and the sidebar's **Administration** section) unless the project owner says otherwise.
`~/Software/mdhender/ec/esv1` is an example of a Laravel for Go application; read it to learn the framework's conventions, but it is a different game, so never take rules or terms from it.
That is an implementation detail: it belongs in the operator handbook and the agent reference, never in the rulebook.
Each installation's datastore holds exactly one game; running a second game means a second installation.

The directories next to this one (`../tnyc`, `../tnye`, and so on) belong to a different game, T'Nyc.
They are not sources for T'Nyi; do not copy rules, terms, or examples from them.

## Writing the rules

The rules are being designed here, as they are written.
This repository is the source of truth for T'Nyi's game behavior.

- The project owner decides the rules.
  Write down rules they have stated; never invent a rule, number, or mechanic to fill a gap.
- When a page needs a rule that has not been decided, stop and ask, or leave a `callout` of type `warning` naming the open question, and list it in your summary.
- The agent reference is the authoritative statement of every rule; see "Where a rule lives".
- When two pages contradict each other, report it rather than picking one, even when one of them is the agent reference.
- Design rationale ("why combat works this way") belongs in explanation pages, not mixed into the rules themselves.

## Audiences

The site serves five audiences, each with its own section.
Each audience leans on different Diátaxis types; write the kinds of page the audience needs, not all four everywhere.

| Section       | Audience       | Focus                                          | Mostly                   | Sometimes   |
| ------------- | -------------- | ---------------------------------------------- | ------------------------ | ----------- |
| `rulebook/`   | Players        | The rules, entering orders, reading reports    | Explanation, how-to      | Reference, tutorials |
| `gamemaster/` | Game masters   | Generators and the workflows for running games | How-to                   | Explanation |
| `operator/`   | Operators      | Installing and running the application on a server | How-to               | Explanation |
| `admin/`      | Administrators | Managing the application from within it        | How-to                   | Explanation |
| `agents/`     | Coding agents  | A terse reference manual for implementing      | Reference                | (none)      |

Write for the reader of the section you are in.
A player never needs to know a file path; an agent never needs to be persuaded.
When the same fact matters to several audiences, give it one home and link to it from the others rather than restating it.

### Players (`rulebook/`)

Players learn the game by understanding it, so the rulebook is explanation-heavy: how each part of the game works and why, written to be read through.
How-to guides cover entering orders and reading reports ("Order a fleet to move", "Find your new colonies in a report").
Reference is limited to what players look up while playing: order syntax, report layout, tables, and the glossary.
A short tutorial ("your first turn") is welcome once the game is playable.

### Game masters (`gamemaster/`)

Mostly how-to guides, organized around the generators (galaxies, starting positions, and so on) and the workflows of running a game: setting it up, running a turn, fixing a mistake.
Explanation covers what a generator's settings do to a game and why the workflows are shaped the way they are.

### Operators and administrators

These are two roles, often held by the same person.
Keep them apart in the docs and use the terms exactly:

- The **operator** installs and runs the application on the server: the systemd service, the environment files, the database, upgrades, backups, and logs.
  The operator works in a shell, not in the application.
- The **administrator** manages the application from within it, through its web interface: accounts, settings, and the like.

A page is for one role.
When a task crosses roles, give each role its own page and link them.

### Operators (`operator/`)

Mostly how-to guides for installing, configuring, upgrading, backing up, and troubleshooting.
Explanation covers the architecture and the reasons behind operational choices.

Setting up a new game is an operator workflow, in this order:

1. Set up the systemd service.
2. Configure the environment files.
3. Initialize the database by starting the service.
4. Seed the administrator account.

There is no separate command to create the database.
The application initializes and migrates the SQLite datastore every time it starts, so the first start creates it.
On very rare occasions the operator must run a migration by hand; document that as its own how-to guide, not as a step in the normal workflow.

### Administrators (`admin/`)

Mostly how-to guides for tasks done inside the application.
Explanation covers what the settings do and why.

### Coding agents (`agents/`)

A reference manual, and only that.
Terse, complete, and exact: definitions, data, invariants, formulas, ordering and tie-breaking, edge cases.
No narrative, motivation, or advice; one short sentence or a table beats a paragraph.
Link to the rulebook's explanation for the why instead of including it.
This section is the authoritative statement of the rules.

### Where a rule lives

The agent reference is the authoritative source for every rule.
Each rule is stated there once, exactly; if it is not in the agent reference, it is not yet a rule.

The rulebook gives players the same rules at greater length, with explanation and worked examples.
It follows the agent reference and never adds to it or changes it:

- Write or change a rule in the agent reference first, then bring the rulebook into line in the same edit.
- A rulebook page links to the agent reference pages for the rules it covers.
- Worked examples must give exactly the result the agent reference's rule produces.
- If the rulebook and the agent reference disagree, the agent reference wins. Fix the rulebook and mention the fix; if the agent reference looks wrong, report it rather than changing it.
- If a player-facing page needs a rule the agent reference lacks, that rule is undecided: ask (see "Writing the rules").

## Diátaxis

**Use the `diataxis` skill whenever you write, review, classify, or restructure a page.** Consult its reference files rather than working from memory.

Within each audience section, pages are grouped by type:

```text
content/
  _index.md                 Home: who each section is for
  rulebook/
    _index.md               Overview of the player documentation
    explanation/            How the game works and why: the rules, strategy, background
    how-to/                 Entering orders, reading reports
    reference/              Order syntax, report layout, tables, glossary
    tutorials/              "Your first turn" (later)
  gamemaster/
    how-to/                 Generators and game-running workflows
    explanation/
  operator/
    how-to/
    explanation/
  admin/
    how-to/
    explanation/
  agents/
    reference/              Everything; the section may hold pages directly instead
```

Create a subsection only when it has a page in it; an empty "Tutorials" is worse than none.
Order subsections in the sidebar by how much the audience uses them (the order above).

Rules for every page:

- **One type per page.** Classify with the compass (action or cognition, acquisition or application). If a page drifts into another type, split it and link the parts.
- **Tutorials** must work exactly as written; a learner who follows them must never get stuck. Show the result early; link to explanation rather than including it.
- **How-to guides** are titled by the reader's goal ("Submit orders for a turn"), assume competence, and contain only the steps.
- **Reference** describes and only describes. Mirror the structure of the thing (one page per order, per entity type, per command). Keep a consistent pattern across sibling pages. No opinions or advice.
- **Explanation** gives the why, history, trade-offs, and alternatives. It never contains procedures.
- **Landing pages** (`_index.md`) read as an overview that introduces what is below them, not a bare list of links. Keep lists to about seven items; group longer ones under headings.
- Work iteratively: one improvement at a time, each complete enough to publish. Do not plan a grand restructuring.

The glossary is reference and lives at `rulebook/reference/glossary.md`; other sections link to it. Use its terms exactly and consistently across the whole site, and add a term there before using it elsewhere.

## Hugo and Hextra

Commands (run from the repository root):

| Task                                     | Command                           |
| ---------------------------------------- | --------------------------------- |
| Dev server with drafts at :1313          | `hugo server --buildDrafts`       |
| Production build into `public/`          | `hugo --gc --minify`              |
| Fetch or update Hextra                   | `hugo mod get -u github.com/imfing/hextra` |
| Tidy module requirements                 | `hugo mod tidy`                   |

Hugo extended is installed via Homebrew. A build must finish with no errors and no warnings before work is done.

Conventions:

- Site configuration lives in `hugo.yaml`. Use YAML for front matter too.
- Every page sets `title` and `weight`; weights order the sidebar, so leave gaps (10, 20, 30) to make insertion easy. Set `linkTitle` when the title is too long for the sidebar.
- Use Hextra's shortcodes (`callout`, `cards`/`card`, `steps`, `tabs`, `details`, `filetree`) rather than raw HTML. Number procedures in how-to guides and tutorials with `{{% steps %}}`.
- Cross-link with `{{< relref "..." >}}` so broken links fail the build; never hard-code site URLs.
- Diagrams are Mermaid in fenced code blocks, which Hextra renders.
- Images and downloadable files go in the page bundle (`page/index.md` plus its assets), not in `static/`, unless shared site-wide.
- `public/` and `resources/` are build output; never commit or edit them.
- Do not override Hextra's layouts unless asked. If an override is needed, put it under `layouts/` and say why in a comment at its top.

## Writing style

- Plain, direct English. Second person ("you") for players, game masters, and administrators; terse, neutral, and exact for agents.
- One sentence per line in Markdown source, so diffs stay readable.
- Sentence case for headings.
- Examples of orders and reports must follow the rules exactly as written. Re-check them whenever a rule they depend on changes. Once the game is implemented, examples come from its actual output.
- Avoid "simply", "just", and "easy".

## Repository

The default branch is `main`.
The remote is `origin`, at `https://github.com/mdhender/tnyi`; push only when asked.
Before committing, `hugo --gc --minify` must build with no errors or warnings.
Do not commit build output (see `.gitignore`).
New source files (Go, scripts) start with:

```go
// Copyright (c) 2026 Michael D Henderson.
// SPDX-License-Identifier: MIT
```
