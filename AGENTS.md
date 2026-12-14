# AGENTS.md

Guidance for coding agents working in this repository.

## Project

`tnyi` holds the rules and documentation for **T'Nyi**, a turn-based 4X game (explore, expand, exploit, exterminate) in the style of 1980s play-by-mail games, played on the web: players submit orders and read turn reports through a web site.

- The repository is `github.com/mdhender/tnyi`.
  Never derive names from the local directory.
- The documentation site lives in `docs/`, built with [Hugo](https://gohugo.io/) (extended) and the [Hextra](https://imfing.github.io/hextra/) theme, organized by [Diátaxis](https://diataxis.fr/).
  `docs/go.mod` (`module docs`) is the Hugo module file, so Hextra is a Hugo module, not a Git submodule or a copied theme.
  Because `docs/` has its own `go.mod`, the application's root module excludes it without an `ignore` directive.
- The application will live at the repository root, beside `docs/`.
  `PROJECT.md` outlines how to add it.
- The game is served at `https://tnyi.pbbgaming.com`, and the documentation at `https://tnyi.pbbgaming.com/docs/`.
  Caddy, on the same droplet, serves both.
  Use these addresses in examples.
- Each installation's datastore holds exactly one game.
  A second game needs a second installation.
- The sibling directories (`../tnyc`, `../tnye`, and so on) belong to a different game, T'Nyc.
  Never copy rules, terms, or examples from them.

### Application stack

The application uses Laravel for Go (module `go.laravel.com`, not the PHP framework) with a SQLite datastore.
Its web interface is built with Inertia, React, the Tailwind Catalyst UI kit, and other Tailwind Plus components.

- [sidereal](https://github.com/mdhender/sidereal) is a Laravel for Go application with the same interface stack.
  Read it for framework conventions, and follow its screens and labels (such as signing in at `/login` and the sidebar's **Administration** section) unless the project owner says otherwise.
  It is a different game: never take rules or terms from it.
- The stack is an implementation detail.
  Mention it in the operator, administrator, and agent sections, never in the rulebook.

## Rules

The rules are designed here, as they are written, and this repository is the source of truth for T'Nyi's game behavior.

- The project owner decides the rules.
  Write down rules they have stated.
  Never invent a rule, number, or mechanic to fill a gap.
- A rule exists only once it is stated, exactly and once, in the agent reference (`agents/`).
  If a page needs a rule the agent reference lacks, ask, or leave a `callout` of type `warning` naming the open question and list it in your summary.
- Write or change a rule in the agent reference first, then bring the rulebook into line in the same edit.
- The rulebook explains the agent reference's rules at greater length and never adds to or changes them.
  Each rulebook page links to the agent reference pages for the rules it covers.
- Worked examples, orders, and reports must give exactly the result the rules produce.
  Re-check them whenever a rule they depend on changes.
  Once the game is implemented, take them from its actual output.
- When the rulebook disagrees with the agent reference, fix the rulebook and mention the fix.
  When the agent reference looks wrong, or any two pages contradict each other, report it instead of picking one.
- Design rationale ("why combat works this way") belongs in explanation pages, not in the rules.

## Audiences

Each audience has its own section and needs different Diátaxis types.
Write for the reader of the section you are in: a player never needs a file path, and an agent never needs persuading.
When a fact matters to several audiences, give it one home and link to it from the others.

| Section       | Audience       | Covers                                                  | Mostly              | Sometimes            |
| ------------- | -------------- | ------------------------------------------------------- | ------------------- | -------------------- |
| `rulebook/`   | Players        | How the game works, entering orders, reading reports    | Explanation, how-to | Reference, tutorials |
| `gamemaster/` | Game masters   | Generators (galaxies, starting positions) and running a game: setup, turns, fixing mistakes | How-to | Explanation |
| `operator/`   | Operators      | Installing, configuring, upgrading, backing up, troubleshooting the server | How-to | Explanation |
| `admin/`      | Administrators | Managing the application through its web interface      | How-to              | Explanation          |
| `agents/`     | Coding agents  | The authoritative rules, for implementing               | Reference only      | (none)               |

- **Rulebook:** players learn by understanding, so it is written to be read through.
  Reference is limited to what players look up while playing: order syntax, report layout, tables, and the glossary.
  Add a "your first turn" tutorial once the game is playable.
- **Operator and administrator** are two roles, often held by one person.
  Keep them apart and use the terms exactly.
  The operator works in a shell on the server: the systemd service, environment files, database, upgrades, backups, and logs.
  The administrator works inside the application: accounts, settings, and the like.
  A page is for one role.
  When a task crosses roles, write a page for each and link them.
- **Setting up a new game** is an operator workflow, in this order: set up the systemd service, configure the environment files, start the service, seed the administrator account.
  There is no command to create the database: the application initializes and migrates the SQLite datastore on every start, so the first start creates it.
  Running a migration by hand is rare and gets its own how-to guide, not a step in this workflow.
- **Agent reference:** terse, complete, exact: definitions, data, invariants, formulas, ordering and tie-breaking, edge cases.
  No narrative, motivation, or advice.
  Prefer a table or one short sentence, and link to the rulebook's explanation for the why.

## Diátaxis

Load the `diataxis` skill whenever you write, review, classify, or restructure a page, and consult its reference files rather than working from memory.

```text
docs/content/
  _index.md        Home: who each section is for
  rulebook/        explanation/, how-to/, reference/, tutorials/
  gamemaster/      how-to/, explanation/
  operator/        how-to/, explanation/
  admin/           how-to/, explanation/
  agents/          reference/, or pages directly in agents/
```

- Group pages by type within each section, and order the subsections in the sidebar as listed above.
  Create a subsection only when it has a page in it.
- One type per page.
  If a page drifts into another type, split it and link the parts.
- Title how-to guides by the reader's goal ("Submit orders for a turn").
- Landing pages (`_index.md`) introduce what is below them in prose, not as a bare list of links.
  Keep lists to about seven items.
  Group longer ones under headings.
- The glossary lives at `docs/content/rulebook/reference/glossary.md`.
  Use its terms exactly across the whole site, and add a term there before using it elsewhere.
- Improve one thing at a time, each change complete enough to publish.
  Do not plan a grand restructuring.

## Hugo and Hextra

Run these commands from `docs/`.
Paths in this section are relative to `docs/`.

| Task                                  | Command                                    |
| ------------------------------------- | ------------------------------------------ |
| Dev server with drafts at :1313/docs/ | `hugo server --buildDrafts`                |
| Production build into `public/`       | `hugo --gc --minify`                       |
| Fetch or update Hextra                | `hugo mod get -u github.com/imfing/hextra` |
| Tidy module requirements              | `hugo mod tidy`                            |

- `hugo --gc --minify` must finish with no errors and no warnings before work is done or committed.
- Site configuration lives in `hugo.yaml`.
  Front matter is YAML too.
- Every page sets `title` and `weight`, with weights in gaps of 10.
  Set `linkTitle` when the title is too long for the sidebar.
- Use Hextra's shortcodes (`callout`, `cards`/`card`, `steps`, `tabs`, `details`, `filetree`) instead of raw HTML, and number procedures with `{{% steps %}}`.
- Cross-link with `{{< relref "..." >}}` so broken links fail the build.
  Never hard-code site URLs.
- Draw diagrams as Mermaid in fenced code blocks.
- Put images and downloads in the page bundle (`page/index.md` plus its assets).
  Use `static/` only for site-wide assets.
- `public/` and `resources/` are build output.
  Never edit or commit them.
- Do not override Hextra's layouts unless asked.
  Put a needed override under `layouts/` with a comment at its top saying why.

## Writing style

- Address players, game masters, operators, and administrators in the second person ("you").
- Write for agents tersely, neutrally, and exactly.
- In every Markdown file, including this one, put each sentence on its own line, so diffs stay readable.
  Write two independent clauses as two sentences on two lines, not joined by a semicolon.
- Sentence case for headings.
- Avoid "simply", "just", and "easy".

## Repository

- The remote is `origin`, at `https://github.com/mdhender/tnyi`.
- Commit directly to `main`.
  Use no feature branches or pull requests.
  History is the recovery mechanism.
- Commit and push each task to `origin` as soon as it is complete and the build is clean (see "Hugo and Hextra").
- Create GitHub labels as needed.
- Do not create GitHub Actions workflows or other GitHub CI.
  Run checks locally instead.
- Code is licensed under MIT (`LICENSE`), and the documentation under CC BY 4.0 (`docs/LICENSE`).
- New source files (Go, scripts) start with:

  ```go
  // Copyright (c) 2026 Michael D Henderson.
  // SPDX-License-Identifier: MIT
  ```
