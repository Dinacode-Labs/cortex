# Changelog

Notable changes to Cortex. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning [SemVer](https://semver.org/).

While we are on `0.x`, a **minor** release may bring breaking changes and a **patch** only
fixes things.

## [Unreleased]

### Added
- **A project can let the nightly pass merge on its own what its agent finds to be one memo.** Off
  by default; whoever manages the project switches it on under *Merging in Review* in its
  Settings, or with `autoMerge` in `PATCH /projects/:slug`, and a child project keeps its own
  setting. Switched on, the groups the agent judges to say the same thing, or to hold parts of one
  memo, are merged by the consolidation agent instead of waiting in Review: the merged memo
  replaces them and waits in *Not checked yet*, as an agent's memo, never verified. A
  contradiction, a group with a memo a person verified, and anything the merger fails on still
  wait for a person, and without a model nothing is merged. Migration
  `0039_project_auto_merge.sql` ([ADR-0103](docs/decisions.md#adr-0103)).
- **`/admin/agents` says which model each agent runs on, and an admin can change it there.** Under
  each role, the model, its provider and where it comes from (saved on the page, `CORTEX_MODEL_<ROLE>`,
  `LLM_MODEL`, or the default in the code), and a field to save another: `model`, or
  `provider:model` to send that role elsewhere. A model saved on the page wins over the environment
  from the next call on, in every process, with no restart; an empty field gives the role back to
  the environment. The keys stay in the environment: a provider with none on the server is
  refused, and if a saved model's provider later loses its key the role falls back to the
  environment and the page says so. Migration `0038_agent_models.sql`
  ([ADR-0101](docs/decisions.md#adr-0101)).
- **`/admin/agents` opens with every agent, its model and what is left of that model's quota.** One
  table: the agent, the model it runs on, a bar with what is left of the model's quota as the
  provider counts it — the whole account, not only what Cortex spent — and a link to the field
  that changes the model. An endpoint that reports its usage at `/usage` is measured against the
  quota in `CORTEX_MODEL_QUOTAS_JSON` (`{"model": {"tokens": 3000000000}}`, with `resetDay` for a
  plan billed from another day than the 1st, or `null` for a model the plan does not count); a role
  on OpenRouter shows its key's credit. A model with no quota on file, or a provider that does not
  answer, says so instead of drawing a bar ([ADR-0102](docs/decisions.md#adr-0102)).
- **Every night, a second pass looks for the duplicates a save missed.** The worker sets each memo
  saved since the night before against the whole project, closer to more memos than a save looks
  at, and a new agent, the *judge*, says which of them belong together: they say the same thing,
  each holds part of one memo, or they disagree. Each group comes up in *Review* as **one** review,
  on its oldest memo, so three memos about one thing are merged in one go; what the agent said
  is shown beside each memo. It only proposes: nothing changes until a person decides, and a pair
  somebody already judged is not asked again. Contradictions come first. Without a model only the
  near duplicates are raised. A project's first pass looks back one day, never at the backlog.
  `CORTEX_SWEEP_FLOOR` (0.65), `CORTEX_SWEEP_NEIGHBOURS` (12) and `CORTEX_SWEEP_MAX_REVIEWS` (20
  per project and night) tune it, and `CORTEX_MODEL_JUDGE` picks the agent's model. Migration
  `0035_review_sweep.sql` ([ADR-0098](docs/decisions.md#adr-0098)).
- **The same pass suggests how to rewrite, or to reject, the memos waiting to be checked.** Another
  new agent, the *editor*, reads the next memos of *Not checked yet* and proposes a rewrite — a
  title that says what it holds, what holds rather than how it was found, "yesterday" turned into a
  date, nothing invented — or that it be rejected, as task progress or what the project never
  keeps. Review shows it beside the memo and *Rewrite it* opens with the agent's version. Nothing
  changes until you save it. A rewrite in Review can now change the title as well.
  `CORTEX_SWEEP_MAX_SUGGESTIONS` (30 per project and night) and `CORTEX_MODEL_EDITOR`. Migration
  `0036_memo_suggestions.sql` ([ADR-0099](docs/decisions.md#adr-0099)).
- **`cortex connect-memory` brings Claude Code's own memory of a repository into its project.**
  Run it in a linked repository. It reads the notes Claude Code keeps for that repository and
  sends one memo per note:
  - the title comes from the index, the summary is the note's description, and `[[links]]` become
    relations;
  - each memo enters with low confidence and waits in *Review* until someone checks it;
  - feedback notes go in as conventions;
  - the notes about you stay out unless you pass `--include-user`.

  Running it again sends only the notes that changed, `--dry-run` shows what would go, and
  nothing in Claude Code's folder changes ([ADR-0095](docs/decisions.md#adr-0095)).
- **`/capture/batch` takes a `summary` for each item.** It is kept, scrubbed, instead of a summary
  derived from the text. An older server ignores the field.
- **Review can merge two memos into one, and the agent proposes the merge ahead.** The worker has
  the consolidation agent draft, for the next reviews of each lane, one memo holding what the
  memos say, the newer one winning where they disagree; the review shows it next to them. *Merge
  them* (key `M`) opens it to edit — title, text and type — and saving it replaces them: the
  merged memo is yours and verified, and the ones it merges are superseded, out of both lanes.
  With several memos to merge in, you tick which; a draft not ready yet is asked for then.
  Without a model, the texts are put together for you to merge by hand. `CORTEX_MERGE_DRAFTS_AHEAD`
  (10) sets how many reviews per lane are drafted ahead. When the reconciler folds new information
  into a memo, the newer information now holds too. Migrations `0032_review_merged.sql` and
  `0033_merge_drafts.sql` ([ADR-0096](docs/decisions.md#adr-0096)).
- **A daily email when something new waits in Review, for the projects you switch it on in.** It
  is off by default: each person turns it on project by project, in the project's *Settings*,
  which now shows to everyone on its team and not only to whoever manages it. One email a day
  covers every project switched on, with how many memos wait in its two lanes and how many are
  new, each linked to its Review section. It only goes when something new came in after the
  previous email — and after the project was switched on, so the first one is not the whole
  backlog — and it never carries a memo's text. Each project in the email has its own link to
  turn it off. The worker sends it at `CORTEX_REVIEW_DIGEST_CRON` (`0 9 * * *` on its clock;
  empty turns it off), and `cortex-admin review-digest [--dry-run]` sends it by hand. It needs a
  real email provider. Migration `0034_review_digest.sql`
  ([ADR-0097](docs/decisions.md#adr-0097)).
- **Review also asks about the new memos.** Every memo saved from now on — by a session, an agent,
  a person or a connector — waits in a second lane of *Review*, *Not checked yet*, until someone on
  the project's team says whether it is right. It counts as true in the meantime. One memo at a
  time, with the same keys as the older lane: it is right (it becomes `verified`), reject it,
  rewrite it, or skip it. Decisions and constraints come first, as in the pack, and each memo is
  shown next to the older ones it put up for review. A verdict on the memo's page or in the other
  lane takes it out as well; an agent's verdict through MCP does not. Memos saved before this
  release are not added. Migration `0031_verification_queue.sql`
  ([ADR-0093](docs/decisions.md#adr-0093)).
- **Health settles what it finds.** A summary at the top says what is wrong and how badly. Each
  side of a contradiction or a duplicate offers "Keep this one, retire the other": the memo kept
  becomes verified, the other obsolete, and both verdicts are recorded as if given on their pages.
  An incident with no decision offers to record one. Only the project's team sees the buttons
  ([ADR-0092](docs/decisions.md#adr-0092)).
- **The web UI has a dark mode.** It follows the operating system's setting, with nothing to
  switch: every screen, the badges included, takes its colours from one palette with a light and
  a dark side. It is the first step of a redesign of the web UI around checking what agents wrote
  ([ADR-0092](docs/decisions.md#adr-0092)).
- **A Review section in every project, for the memos something newer is about.** When a memo is
  saved — by an agent, a session or a person — the older memos of its project about the same
  thing (similarity 0.75 or more, `CORTEX_REVIEW_THRESHOLD`) wait for review. The newer one
  counts at once. *Review* shows the older memos one at a time, next to what came in since, with
  four decisions: it still holds (it becomes `verified`), discard it, rewrite it, or skip it for
  now. Each one brings up the next; nobody has to pick what to look at. Bulk uploads raise them
  too — `connect-docs`, `connect-github`, any client of `/capture/batch` and `cortex-admin ingest` —
  once the batch is embedded, and within one upload the earlier memo is the older one. Migration
  `0030_review_queue.sql` ([ADR-0091](docs/decisions.md#adr-0091),
  [ADR-0094](docs/decisions.md#adr-0094)).
- **A person saying a memo holds now changes what agents are told.** "Yes, it holds" on a memo's
  page makes it `verified`, and the pack puts verified memos first; it used to change only the
  status, so a memo somebody had confirmed ranked below one nobody had read. Every verdict —
  validated, rejected, obsolete — is recorded with who gave it, from where and when, and the
  memo's page shows the history. An agent validating through MCP (`validate_context_entry`)
  records its verdict and leaves the confidence alone, and the tool says so. Migration
  `0029_memo_reviews.sql` ([ADR-0090](docs/decisions.md#adr-0090)).
- **What each agent is told can be changed, for the whole server and per project.** The seven
  agents — the ones that distil sessions, classify memos, draw the graph, rerank search, answer
  in Ask, and reconcile and merge memos — each judged by a text fixed in the code. An admin can
  now replace it for every project under *Admin → Agents*, and a project's managers can add to
  it under *Settings → What the agents are told*; a sub-project adds to its parent's and never
  takes it away. The format each agent answers in stays fixed, so a rewritten text cannot break
  what reads its answer. `PATCH /projects/:slug` accepts `agentPrompts`, `GET
  /projects/:slug/agent-prompts` reads them, and `GET`/`PATCH /agent-prompts` read and change
  the server's. Migration `0027_agent_prompts.sql` ([ADR-0088](docs/decisions.md#adr-0088)).
- **A whole day, week, month or year of memory, or a whole project, can be purged at once.** On
  a project's Memory screen grouped by date, each block heading has a box that takes the whole
  block, entries past the end of the page included, and "Purge the whole project…" takes
  everything — or everything matching the type and status filters, when one is on. The
  confirmation says how many go, per block and per type, and for the whole project asks for its
  slug typed back. From the terminal, `cortex mem purge --all` or
  `--from 2026-09-28 --to 2026-10-04` (whole UTC days), narrowed with `--type` and `--status`,
  shows the same count and asks for the slug; the API is `POST /projects/:slug/purge`, which
  only answers what it would purge until `confirm` carries the slug. Only the project's own
  entries go, never a child project's, and anything written after the count was shown is left
  alone ([ADR-0087](docs/decisions.md#adr-0087)).
- **Agents are told what the project keeps before they save anything.** When a project narrows
  what it keeps, the context pack says so at the top, in one line: the types it does not save,
  what counts as a type there, and what to always and never save. The pack on "What agents see"
  shows the same line, with a link to change it ([ADR-0084](docs/decisions.md#adr-0084)).
- **Each project says which knowledge it keeps.** Under Settings, *What this project keeps*: a
  manager unticks the types the project does not want (how-tos, meeting summaries…), writes what
  counts as a type there ("decisions: only those that change the public API") and lists what to
  always keep and never keep. The distiller follows it when it distils a session in that project.
  A sub-project starts from its parent's and can only narrow it. `PATCH /projects/:slug` accepts
  `criteria` too ([ADR-0084](docs/decisions.md#adr-0084)).
- **Search finds English memos by their inflections, as it does Spanish ones.** A memo is now
  indexed in the language it was written in, its project's at the time, and a search is matched
  in both languages. "workers restarting" finds "the workers restarted"; before, every memo was
  stemmed as Spanish and an English one only matched on the exact words. Existing memos stay
  indexed as Spanish. Migration `0025_memo_language.sql` rebuilds the full-text column, which on
  a large table takes a moment ([ADR-0082](docs/decisions.md#adr-0082)).
- **Each project chooses the language its memory is written in: Spanish or English.** Under
  Settings, a project's manager picks the language the agents write titles, summaries, distilled
  knowledge, merged entries and `ask` answers in. A project that picks none takes its parent's,
  and one at the top takes `CORTEX_DEFAULT_LANGUAGE` (Spanish unless set), so nothing changes
  until someone chooses. `PATCH /projects/:slug` accepts `language` too. Memos already saved
  keep the language they were written in ([ADR-0081](docs/decisions.md#adr-0081)).
- **Memos in English are understood as well as Spanish ones when no model is configured.**
  The heuristic classifier recognises each type in either language, modules such as
  *invoicing* or *authentication* are found, two English memos that pull opposite ways
  ("keep", "remove"; "self-hosted", "public cloud") are flagged as a possible contradiction,
  and English deictics such as "option C" or "step 3" no longer become graph entities
  ([ADR-0080](docs/decisions.md#adr-0080)).
- **Claude Code has Cortex's read tools from the first turn.** `search_project_context`,
  `ask_project_context`, `get_project_context_pack` and `list_project_decisions` now declare
  themselves always-loaded, so the agent no longer has to find them with `ToolSearch` before it can
  ask the memory anything. The write and maintenance tools stay deferred. It takes an updated
  server; the CLI needs no update, and other MCP clients ignore the marker
  ([ADR-0075](docs/decisions.md#adr-0075)).
- **The first question of a session asks the memory before the repository.** In Claude Code and
  Codex, a new plugin hook (`cortex hook-lookup`, on `UserPromptSubmit`) tells the agent, on the
  first prompt of each session in a linked project, to search the memory with your words before
  running any command or reading any file. If Claude Code has not loaded Cortex's tools, it also
  spells out the `ToolSearch` that loads the four read tools. Later prompts get nothing, folders with no linked project get nothing,
  and it needs no network. `cortex setup --no-plugin` installs it in `settings.json` too
  ([ADR-0074](docs/decisions.md#adr-0074)).
- **A project's memory can be ordered by when entries were added or last updated.** A row of pills
  under the type and status filters on `/p/<slug>` picks newest or oldest added, and most or least
  recently updated; each card shows the date it is ordered by, and the order survives a change of
  filter (and the filters a change of order). The URL carries it as `?sort=created|updated&dir=asc|desc`;
  without `sort` the page keeps its old order, newest added first. The order is applied in the
  query, so "oldest added" is the oldest in the project, not the oldest of the 60 that fit on the
  page. "Updated" means any write to the entry — validating it, recomputing its confidence or a
  reconciliation — not only an edit by a person.
- **An entry can be purged for good.** What should never have been remembered — a lab session
  distilled into a real project, entries about files that do not exist — no longer has to stay as
  `rejected`, still linked and still counted. Whoever manages the project purges it from the
  entry's page, with `cortex mem purge <id> [<id>…]` or with `POST /entries/purge`, and it is gone
  from search, the context pack, the map and Health, with no relation, source or entity left
  pointing at it. An entry it had superseded becomes current again and waits for review. Only who
  purged what and when is kept, never the text. Members who can read a project cannot purge from
  it, and agents cannot purge at all ([ADR-0072](docs/decisions.md#adr-0072)).
- **Memory sorted by date reads like a photo gallery.** Once the list is ordered by when entries
  were added or updated, it can be cut into blocks by day, week, month or year — or kept as one
  list — each headed with its date and how many entries it holds (`?group=week`). The choice
  survives the type, status and order filters. Weeks start on Monday and every boundary is taken
  in UTC, the same zone the cards print, so a block does not move with the server's clock. When
  the page limit cuts the last block in half the heading says so rather than counting what it
  shows as if it were all, and a **Show more** link brings the rest, up to 600 entries.
- **Several entries can be purged at once from a project's Memory screen.** Whoever manages the
  project ticks the cards (or "Select all visible"), presses "Purge selected…", sees the titles
  about to go and that it cannot be undone, and confirms. They are purged for good, and the list
  comes back with the same filters and how many went. Nobody else sees the boxes, a forged request
  is refused, and it works without JavaScript ([ADR-0073](docs/decisions.md#adr-0073)).
- **Updating a host is one reviewable command.** `./deploy/update.sh 0.2.0` takes a backup, pins
  `CORTEX_VERSION` in `deploy/.env`, pulls that exact image, brings everything up waiting for each
  service to report healthy, and then checks that the host really answers: `/api/health`,
  `/health` and a `401` from `/mcp`. It refuses `latest` and anything else that is not a version,
  it backs up **before** touching anything — migrations only move forward, so a backup taken after
  the new version has migrated the schema is a backup of the problem — and when a step fails it
  says the host may be halfway, where to look and that going back is not symmetric. It replaces
  the four commands `deploy/README.md` used to ask for, and the checklist that lived in the head
  of whoever was deploying.
- **What a comment is for, written down and loaded in every session.** `.claude/rules/comments.md`
  sets the bar at Clean Code's: a comment is an admission that the code failed to say it, so the
  better name, the smaller function or the named constant comes first, and only a why the code
  cannot carry — a hidden constraint, a workaround and its bug, a subtle invariant — earns one or
  two lines. It replaces the three bullets inside `typescript-style.md`, which only loaded when a
  `.ts` file was opened and so never reached a migration, a script or a skill
  ([ADR-0070](docs/decisions.md#adr-0070)).
- **Your agent now asks the memory instead of answering out of the repository.** The context pack
  injected at session start says, in its first two lines, how many of the project's entries it is
  showing (`Showing 38 of 349 entries`) and that the rest are one call away; each section that had
  to cut now ends in **+11 more** not shown (`type: "convention"`), which is the exact argument
  that reads them back, instead of the old footnote `…and 11 more here. Ask Cortex for the rest.`
  A new **`cortex-recall`** skill ships in the Claude Code plugin next to `cortex-capture`: it
  fires on questions about the project — how it does something, why it is that way, whether it was
  already decided or already broken — including when the repository looks like it already answers,
  which is when the memory is worth most. The query tools now say **when** to call them, not only
  what they do. Why, and what was taken from elsewhere and deliberately left:
  [ADR-0069](docs/decisions.md#adr-0069).
- **The distiller can be measured.** `cortex-admin eval-distill` runs the session distiller over
  a fixed set of eight transcript windows (`evals/distill/`) with an annotated expectation
  each, and reports expected recall, forbidden leaks, mistyped items, items per window and
  windows with nothing in them; `--verbose` prints every item it emitted, and
  `--windows` / `--gold` point it at another set. Half of the windows expect **nothing** —
  narration, an open discussion, a hiccup local to the session, acknowledgements — because
  recall is cheap to buy by keeping everything. It needs an LLM and refuses to run without one:
  the distiller *is* the model, so with no model every window comes back empty and the table
  would read as a perfect zero. What each window tests and what the numbers mean:
  `evals/README.md`.

  The eight cases exist **in English and in Spanish**, one directory per language
  (`distill/en/`, `distill/es/`), run separately and each with its own mark: mixed into one
  total, a gain in one language would hide a loss in the other. English is what `eval-distill`
  runs with no arguments and `--lang es` gets the other. Since the agents answer in Spanish
  whatever they are fed (`OUTPUT_LANGUAGE`), the English set measures whether the judgement
  survives a session that is not in the language of the corpus, and it is annotated only with
  keywords that survive translation.
- **The AI cost page splits the spend by project, by subscription and by day.** `/admin/usage`
  filters by period (7, 30 or 90 days), by project and by subscription — the host each call went
  to, so a flat-rate endpoint and a metered one no longer both read `openai-compatible` — and
  draws the tokens of each day as a chart, with the same figures as a table. Every agent call is
  charged to the project it served, and an embedding to the project of what it indexes or
  searches; what was recorded before shows as *No project*. Migration
  `0037_usage_by_project_and_endpoint.sql` ([ADR-0100](docs/decisions.md#adr-0100)).

### Changed
- **Rejecting a memo in *Not checked yet* reads "wrong, or not worth knowing".** A memo that is
  true but useless to an agent — a task's progress, an open question — was hard to reject under
  "it is wrong". It does the same as before: agents are no longer told it
  ([ADR-0093](docs/decisions.md#adr-0093)).
- **The projects page is a list, and says where verdicts wait.** One row per project — entries,
  memos waiting for your verdict, last health check, owner — with each client's projects
  indented under it, at every depth: a grandchild used to go unlisted. Above the list, how many
  older memos wait for you and a way into each project's Review. A client's own page lists its
  projects the same way ([ADR-0092](docs/decisions.md#adr-0092)).
- **Review sets the older memo beside what came in since**, with the decision under both, and
  after each decision the next screen says what was done. With JavaScript on, K keeps, D discards,
  S skips and R opens the rewrite. **An entry's page stays inside its project**: its verdict sits
  at the top of a side column next to its history, the text reads as prose, and it says when the
  memo waits in Review ([ADR-0092](docs/decisions.md#adr-0092)).
- **Memory lists one claim per row** instead of a grid of cards: type, source, status,
  confidence — now a four-step meter — and time line up down the page. The three rows of filter
  pills become a status control that says how many memos each status leaves, and folded menus for
  type, order and grouping that work without JavaScript. Status badges read `pending` rather than
  `pending_validation` ([ADR-0092](docs/decisions.md#adr-0092)).
- **A project's sections hang off a sidebar** instead of a row of tabs: what to check (Memory,
  Review, Health) above what to consult (Ask, What agents see, Map, Code), with Settings apart.
  Review shows how many memos wait, and Health warns when the last check found contradictions or
  duplicates. On a phone the sidebar becomes a row that scrolls
  ([ADR-0092](docs/decisions.md#adr-0092)).
- **The web UI is set in IBM Plex Sans and IBM Plex Mono**, instead of Inter and JetBrains Mono,
  with a deeper accent ([ADR-0092](docs/decisions.md#adr-0092)).
- **Only a project's team judges its memos in the web UI.** Validating, rejecting, editing and
  reviewing a memo takes being the project's owner, a member of it or of a parent, or an admin.
  It used to take only being able to read it, which in a public project is anyone signed in. The
  others still read everything ([ADR-0091](docs/decisions.md#adr-0091)).
- **Reconciliation no longer rewrites a memo a person verified.** A distilled memo somebody
  validated counts as curated: it is not merged into or superseded on its own any more — a
  contradiction is flagged for a person instead — and the maintenance dedup never drops it
  ([ADR-0090](docs/decisions.md#adr-0090)).
- **The agents are told what each memo type means.** The distiller and the classifier used to
  get the list of type names and nothing else; they now get one line per type saying what it is
  and what it is not (a proposal is not a `decision`, a local hiccup is not an `incident`).
  Classification and distillation should mistype less ([ADR-0083](docs/decisions.md#adr-0083)).
- **The type `module_note` is now `other`.** It is where Cortex puts a memo that fits no other
  type, and the old name made it look like a note about a module. Migration
  `0023_memo_type_other.sql` renames the stored memos, and the context pack's "Module notes"
  section is now "Other". Whatever still sends `module_note` keeps working, because the server
  reads it as `other`: an installed CLI, an agent, a saved link to `/p/<slug>?type=module_note`
  ([ADR-0079](docs/decisions.md#adr-0079)).
- **For operators: the `context_entries` table is now `memos`.** Migration `0022_memos.sql`
  renames it, `context_entry_entities` becomes `memo_entities` and the `context_entry_id` columns
  become `memo_id`; relations to a memo say `'memo'`. Nothing changes for the CLI, the MCP tools or
  the HTTP API, but any SQL script of your own that reads `context_entries` stops working and has
  to use the new names ([ADR-0077](docs/decisions.md#adr-0077)).
- **A clone no longer brings the agent rules.** `.claude/` is not versioned any more and is
  ignored in `.gitignore`: a contributor gets no `.claude/rules/` on clone, and the agent they run
  here works from `CLAUDE.md`, `CONTRIBUTING.md`, the ADRs and the tests. A `.claude/` of your own
  in the checkout is yours and never shows up as untracked. The skill and the command are no longer
  symlinked into the checkout; install the plugin to use them
  ([ADR-0071](docs/decisions.md#adr-0071)).
- **The lint's duplicates are duplicates again, and it says how many entries nobody has ever
  reviewed.** An ingested file becomes several overlapping chunks, each one its own entry; they
  resemble each other by construction ("Doc (1/4)" against "Doc (2/4)"), so they took the top of
  the report and pushed out the pairs worth acting on. Parts of one document no longer count as
  duplicates — pairs coming from different sources still do, and an entry with no source groups
  with nothing. The report also prints, under "Other", how many current entries no person has
  ever confirmed or corrected: it was computed and shown in the web UI, but neither `cortex-admin
  lint` nor the `lint_project_context` MCP tool ever printed it, and it is usually the biggest
  number there is.
- **The eval sets moved out of `tests/` and into `evals/`.** An eval is not a test: it marks a
  model, so it needs a real provider, costs money and is launched by hand, while everything
  under `tests/` runs on every commit and has to pass. The corpus and the questions are now in
  `evals/retrieval/`, the distillation windows in `evals/distill/<language>/`, and what the sets
  contain and what their baselines are is in `evals/README.md`. Both commands are run exactly
  as before, `--questions` / `--windows` / `--gold` still take a path of your own, and what
  guards the sets stays in `tests/`, where CI runs it.
- **Retrieval is marked by a function, not by the command.** recall@k and MRR came out of the
  middle of `eval`, where they could not be exercised without a Postgres and a real provider;
  they are now `apps/admin/src/eval/retrieval-score.ts`, beside the distiller's marker, and the
  table the command prints is the same one. What the numbers mean is tested with no database —
  that one piece of evidence out of three is a third and not a hit, that MRR follows the first
  one, that nothing past `--k` counts, and that the questions the corpus does not answer stay
  out of the averages — and so is the set itself: evidence citing an id nobody wrote used to be
  reported for ever as a miss and blamed on the search.
- **`commands/` holds commands and nothing else**, in both CLIs: what a command needs and is not
  one itself lives in a sibling directory. A module parked in there reads as a subcommand that
  cannot be invoked, and a command that never reaches the dispatcher exists without being
  reachable; `tests/cli-commands.test.ts` now checks both.
- **What a command is, written down.** `.claude/rules/cli.md` now answers without opening any
  code what a command is and why it is a layer of its own, what goes in its file (`run(args)`,
  its own flag parsing, its own usage line) and what does not (library code, side effects at
  import time, `process.exit`), how it reaches its dispatcher and why loading is lazy and by a
  literal path, what `managed: false` takes over, and where whatever is not a command belongs.
- **How to build an eval is written down**, in `.claude/rules/evals.md`: when a mark on a model
  replaces an assertion, how the marking key is written, why half the exam has to expect nothing,
  and why a set with no first run is worth nothing. The rules of thumb that are easy to get wrong
  in silence are tests now, not paragraphs (`tests/eval-distill-fixture.test.ts`).
- **Your agent now knows *when* to write to the memory, not just how.** The `cortex-capture` skill
  was a report-at-the-end skill — four occasions to save and "do not save noise" — and agents
  hardly ever called the tool, so the memory filled up from distilled sessions instead. It is now a
  **trigger list acted on mid-task**: a decision taken, a recommendation you confirmed ("go with
  that", "vale", "sí, así") or turned down ("no, mejor X"), a bug fixed with its root cause, a
  convention you corrected, a constraint that surfaced, a workaround. Plus a self-check to repeat
  after every task, an explicit list of what **not** to save — task progress, session-local
  hiccups, open questions, what the repository already documents, secrets — and one format:
  `title` as verb + object, `content` as What / Why / Where / Learned, written as facts rather than
  as orders. What you get is entries that keep the *why*, which is the part a summary written later
  has already lost.

  The same sentences now reach **every** agent from one place: the three-line header at session
  start, the MCP's instructions — declared by `cortex mcp` itself, so they arrive even with no
  session and with the server down, which is how Hermes and any plugin-less agent hear about this
  at all — the skill, OpenCode's `/cortex-save` and Pi's memory tool. `cortex setup` rewrites the
  generated files, so run it again to pick this up ([ADR-0066](docs/decisions.md#adr-0066)).

### Fixed
- **The local quick start builds from a full checkout.** All services share the same image.
  Enable the optional `maintenance` profile for nightly review. Saving and searching need no model.
- **An empty `OPENROUTER_MODEL` falls back to the default model**, as an empty `LLM_MODEL` already
  did, instead of asking OpenRouter for a model with no name.
- **Health stops listing a clash somebody already settled.** A memo marked obsolete, rejected or
  superseded still counted as a duplicate or as one side of a contradiction, in the web UI and in
  the MCP lint alike, because only an end date took a memo out of the lint
  ([ADR-0092](docs/decisions.md#adr-0092)).
- **Correcting a memo strips secrets, as saving one does.** An edit from the web UI or `PATCH
  /entries/:id` stored its text as typed, so a pasted log kept its tokens.
- **The web UI's validate form only takes a verdict.** It wrote whatever status the form carried,
  so a hand-made request could mark any memo its sender could read as `superseded` or `draft`.
- **The projects page opens at once, however large the projects.** Each card's health badge ran
  the whole lint of its project on every view, and the lint's duplicate search grows with the
  square of a project's memos: one of a couple of thousand took over ten seconds on its own, and
  the page, and on a small server everything else, waited for all of them. A card now shows what
  the last lint found, with the time on hover, and "not checked yet" for a project nobody has
  linted; opening Health, the MCP lint tool, `cortex-admin lint` and the scheduled maintenance
  bring it up to date. A client's page lists its repos the same way. Migration
  `0028_project_health.sql` ([ADR-0089](docs/decisions.md#adr-0089)).
- **A `supersedes` relation no longer makes maintenance fall over.** The bi-temporal pass that
  closes a superseded entry wrote `validity = 'superseded'`, a value the table does not accept
  (only `current`, `historical` and `unknown`), so the whole maintenance run aborted as soon as
  one `supersedes` relation existed. It writes `historical` now, the same as every other
  invalidation, and the path has a test it never had.
- **Confidence is earned by corroboration, not by having been touched.** Almost every
  distilled entry was reaching medium confidence on the first `maintain` run without anything
  ever having confirmed it: promotion went by "has this entry been written to since it was
  created", and maintenance itself rewrote each one minutes earlier while re-checking its type.
  Corroborations are now **counted** — one each time the same knowledge arrives and
  reconciliation has nothing to add or folds it in — and promotion, decay and the ordering of the
  context pack all follow that count.

  A migration undoes the promotions that were a side effect, so **most auto-captured entries go
  back to low**: the counter starts empty, and an entry earns medium again the next time that
  knowledge turns up. In the context pack this shows up straight away — what really has been
  corroborated comes first, and the rest falls back to most-recent-first instead of the flat
  block of medium it used to be. Decay can also fire again, so old material nothing ever
  corroborated will start leaving search (`obsolete`, and reversible). Nothing is deleted, and
  what a person validated or promoted by hand is left alone
  ([ADR-0067](docs/decisions.md#adr-0067)).
- **What your agent reads at the start of a session is a summary again, not the first 240
  characters of the entry.** Distilled entries and document chunks were stored with no summary of
  their own, so the pack showed a raw cut of the content: chopped mid-word and mid-Markdown, with
  table pipes and half a backtick left in it. Now the distiller writes a summary of its own, and
  the fallback used when there is no model takes the Markdown out first and stops at a sentence,
  never mid-word. **This works with no LLM configured**; with one, the summary the classifier
  already returns is kept instead of thrown away, so the entries your connectors ingested get a
  real summary on the next `cortex-admin maintain` ([ADR-0068](docs/decisions.md#adr-0068)).
- **The entries you already have can be fixed without re-ingesting anything.** `cortex-admin
  resummarize [--project "<slug-or-name>"] [--dry-run]` rebuilds the summary of every current entry
  whose summary is only a cut of its content, with the model when one is configured and with the
  heuristic when it is not, and prints how many changed. A summary you or the model wrote is never
  touched. Each rewrite moves that entry's `updated_at`, which no longer has any bearing on
  confidence, but `--dry-run` still tells you what would change before anything does.
- **The output cap each role asks for is in force again.** It was being sent at the top level of
  the Mastra call, where this version drops it with no warning: every generation ran with no
  ceiling, so a pathological window could cost an unbounded number of output tokens and the
  generation traces recorded no parameters at all. The caps now travel where Mastra reads them —
  60 tokens for the reconciler, 300 for the reranker, 700 for the merger, 900 for the retriever,
  1200 for the graph, 1500 for the distiller and 2000 for the classifier, all unchanged — and
  the roles that answer JSON generate at temperature 0, so the same window yields the same entry
  instead of a different one each run.

## [0.1.12] — 2026-09-18

### Added
- **Cortex has a mark.** "Relay": two pieces that change places and a centre that stays —
  sessions change, knowledge stays. One 8×8 drawing renders the web header (with a one-shot
  animation on sign-in and home), the favicon (`/favicon.svg`) and a splash in the CLI (`cortex`
  with no arguments and `cortex version`, on an interactive terminal only; never in CI, in hooks
  or in `cortex mcp`, and off under `NO_COLOR`). Operators with their own `CORTEX_BRAND_NAME` or
  logo see theirs and no Cortex mark. What it means and how it is built: `docs/brand/README.md`.

### Changed
- **The repository is in English, all of it.** Half of it already was — the README, the CLI, the
  MCP tools, the web UI — and the other half, deliberately, was not: code comments, the ADRs,
  the roadmap, the research notes, test names and the agents' prompts were the team's working
  record and stayed in Spanish. In a public repository that is a repo half of which nobody
  outside can read, and the half they cannot read is the one that explains *why* things are the
  way they are: a comment that saves someone an hour is worth nothing to a reader who cannot
  parse it. Roughly 2,800 lines of comments, 460 test names, the 14 documents under `docs/`, the
  CHANGELOG, the deployment files and the CI workflows were translated.

  Two things stay in Spanish on purpose, and both are **data rather than prose we wrote**: the
  patterns that match the corpus — the classification rules in `packages/core/src/text.ts`, the
  deictics in `domain.ts` and the eval fixtures, against which the recall@5 0.987 / MRR 0.928
  baseline was measured — and the **output language** of the LLM agents (`OUTPUT_LANGUAGE` in
  `packages/agents/src/mastra.ts`), whose prompts are now English but whose output is stored
  next to a corpus that is already Spanish. Values owned by an external system keep their own
  spelling too (Plane's `'Histórico'`, Notion's property names, the migration filenames, which
  are primary keys in `schema_migrations`). Each carries an English comment saying why.

  Being Spanish speakers, the two entry points are also kept in Spanish, `README.es.md` and
  `CONTRIBUTING.es.md`, with English as the version that must be current when they disagree.
  ADR-0064.

- **The rules this repo is worked by can now be read, and cited** (ADR-0065). `CLAUDE.md` was the
  only thing written for an agent, it had reached 11.6 KB, and it still left out most of what has
  to be got right: how a route, a command or a screen is written here, when to throw and when to
  return, what a comment is for. That now lives in `.claude/rules/`, one file per subject. Four
  load always, because they hold for any change — architecture, language, tests and documentation
  — and five carry a `paths:` header and only show up when you touch what they cover: TypeScript
  style, the HTTP API and MCP, the CLI, the web and the LLM layer. `CLAUDE.md` comes down to under
  7 KB and keeps what only it can say. What covers one corner of the tree no longer costs context
  until you open that corner, so the detail can be written where it used to be too expensive.

  Two conventions the repo had been following without stating them are settled along the way:
  there is no formatter and no linter, and the style is written down instead; and `any` is only
  valid at a boundary with a foreign format that has no schema, never crossing into the domain.
  And a test watches the rules themselves, as with the CLI's weight or the configuration template:
  it fails if a rule is imported twice into context, or if a `paths:` header points at a directory
  that no longer exists.

### Fixed
- **`/context-pack` answered 500 instead of 404 for a project that does not exist.** The route
  matched the error by the text of a message defined in `packages/core`, and the two had drifted
  apart. Found while translating.

## [0.1.11] — 2026-09-17

### Added
- **"Across this client": a parent project can now be read, not just opened.** Inheritance goes
  UP — a repo sees its client's knowledge, never a sibling's — and that leaves unanswered
  exactly the question a parent project exists for: what its repos share and where one decided
  the opposite of another. A project with children now has one more section, with three things:
  the **shared stack** (`technology`/`module`/`service`/`integration`/`vendor` entities linked
  from current entries in two or more children, and which ones; `client`, `project` and
  `repository` are left out, being extractor noise today), **contradictions across projects**
  (the `contradicts` relations whose two ends sit in different projects of the subtree — the
  lint is per project, so a clash between siblings showed up in neither one's report) and
  **searching downwards**: an "include child projects" checkbox that only appears on the parent,
  off by default, which says which repo each result comes from. Everything that crosses
  downwards filters by permissions before looking at anything. ADR-0063.
- **The CLI says when it is falling behind, and refuses to write when it falls too far behind**
  (ADR-0062). Everyone updates the CLI themselves from npm and an operator updates the server:
  two different clocks, and it showed this week, with three deployments in a row and people
  going days on an old CLI without noticing. The warning existed in `cortex doctor`, where
  nobody looks. Now:
  - Interactive commands query `/client-config` **once every 24 h** per server (cached in
    `~/.cortex/version-check.json`) and, when there is a newer version, drop **one line to
    stderr** on exit: `Cortex 0.1.9 → 0.1.12 · cortex upgrade`. Only with a terminal attached;
    in a script, in CI or in a pipe they say nothing. The hooks and `cortex mcp` **never go
    through it** (stdout is protocol), and there is a test that guarantees it.
  - If the CLI is **below `minClientVersion`**, the commands that write (`mem save`,
    `mem update`, `link --create`, `connect-*`) fail with a clear message instead of storing
    something half-formed. The reading ones keep working. It is the only number that blocks, and
    the operator raises it when something genuinely breaks (`CORTEX_MIN_CLIENT_VERSION`).
  - The opposite case, which was invisible: if the **CLI is newer than the server**, it says so
    and tells you to warn whoever operates it. That is the one that will happen to us: npm moves
    faster than a deployment.
  - `CORTEX_NO_VERSION_CHECK=1` turns all three off. Version comparison lives in one place and
    already tolerates `v` prefixes and prereleases; `doctor` and `version` reuse it.
- **A written rule for whoever adds an endpoint**: the CLI treats what it does not know as "that
  feature is not there", not as an error. A missing field or a 404 on a new endpoint is an old
  server and it degrades. It was already happening in several places; now it is stated in the
  ADR, in `CONTRIBUTING.md` and in the HTTP client's header.
- **The project hierarchy can be seen, not merely exist.** A client with several repos is a
  parent project with one child per repo (ADR-0037, ADR-0056), and context pack inheritance and
  permissions hang off that — but in the web it showed up on no screen at all. Now a project's
  header carries a **breadcrumb up to the root** (`Acme › Acme Portal`, every level linked), a
  parent lists **its repos** with the same cards as the home page, the **home page groups**
  children under their parent instead of laying them out as siblings, and **What agents see**
  marks each inherited entry with the project it comes from, which used to be silently mixed in.
  What crosses downwards filters by permissions: a private child you are not a member of does
  not appear just because you can see the parent.

### Changed
- **This repository stops versioning its `.cortex.json`.** Being public, a committed link turns
  *our* project into the one every clone in the world brings by default, and forces contributors
  to edit a versioned file to use their own. The general rule, which is what somebody adopting
  Cortex needs to know: **version it in a private organisation repo; ignore it in a public one.**
  See ADR-0059.
- **`.env.example` is a template again, not a document.** It had 336 lines of which **155 were
  prose**: explanations of why something was decided, what it used to be called and what gets
  retired in which version. That is ADR and CHANGELOG material, not material for a file you copy
  to `.env`. It is now 167 lines, one per variable with what it does and its default, and the
  deprecated names (`NAN_*`, `BREVO_SENDER*`) are no longer offered — they still work, with
  their warning, but a template is what you should be writing today.

### Fixed
- **A project's map paints again.** `/p/<slug>/map` stayed black on any deployment: it asked
  for its data at `/api/graph`, and that whole prefix is taken by the API server, which does not
  have that route. The endpoint moves to `/graph.json`. While there, the "Include entries"
  checkbox could not be ticked again — the form sends two values and the first one was being
  read — and with no entries the graph has not a single edge to paint.
- **The classifier no longer manufactures projects.** It offered `project` among the entity
  types, so any proper noun the LLM took for a project — tickets, branches, files,
  microservices — ended up in `entities` with `type='project'`: the same row as a real project,
  but with no slug and no owner, and it showed up in `cortex link` and in the UI mixed in with
  the real ones (in a real installation, 26 ghosts against 10 projects). Now a project is
  **created, not extracted**: `project` remains an entity type — it is the project's row — but
  it is not offered to any extractor, `core` discards whatever arrives with that type, and the
  database demands a slug from every `project`. Migration `0019` deletes the ghosts (only the
  ones with nothing hanging off them; no entry is touched) and adds the CHECK. ADR-0060. (#135)
- **The project slug works for reading, not just for writing.** The slug is the project's
  identity across the whole product (`cortex link`, `.cortex.json`, `/p/<slug>`, the API), but
  in the MCP tools `project` resolved by canonical name when reading and by slug when writing,
  and since normalisation leaves hyphens alone, `save_project_context` with `acme-portal` stored
  into Acme Portal and `get_project_context_pack` with that same value said "Project not found".
  There is now **one single** resolution for everything (slug first, canonical name after),
  which the permissions guard uses too — it also compared the exact name, so it rejected what
  the data operations did find — and the pack carries the project's real name. ADR-0061. (#136)
- **`search` and `ask` inside a child project now look at the parent's knowledge too.** The
  context pack inherited from its ancestors and search did not, so a client's cross-cutting
  knowledge — contracts, conventions, who to talk to — was stored once in the parent project and
  **could not be found from the child's repo**, which is exactly where it is needed. Going up is
  safe: access to the child already requires access to the whole chain, so inheritance exposes
  nothing that could not be seen directly. And it does not go down: from the parent you do not
  see a child's knowledge.
- **"You are not signed in" was a lie most of the time.** When the MCP could not authenticate it
  said that and sent you to repeat a `cortex auth login` you had already done. The real case is
  another one: the folder points — through its `.cortex.json` or through `CORTEX_SERVER_URL` —
  at a server there are no credentials for, while there are credentials for another. The message
  now says **which server** it looked for, which folder it resolved that from, and **which
  sessions do exist**. An error that misdirects costs more than one that stays quiet, because it
  looks like it knows.
- Seven environment variables the code reads that appeared in no template
  (`CORTEX_BIND_HOST`, `CORTEX_ENV_FILE`, `CORTEX_NPM_PACKAGE`, `CORTEX_OPENCODE_DB`,
  `CORTEX_PI_DIR`, `CORTEX_SEARCH_TYPE_BOOST`, `CORTEX_WORKER_HEARTBEAT_FILE`). They existed,
  they worked and nobody knew about them. There is a test that compares the two lists.

## [0.1.10] — 2026-09-16

### Added
- **`cortex connect-docs` is now in the CLI.** Ingesting a documentation folder used to require
  cloning the whole monorepo, because the connector lived only in `cortex-admin`, which is not
  published to npm — and it is one of the first things anyone wants to do. The CLI now reads
  Markdown and plain text, which is most of any team's documentation and everything Notion
  exports. What needs heavy dependencies (docx, pdf, xlsx, images, audio, video) is **not
  silently ignored**: it is counted by type and the command that handles it is named. See
  ADR-0058.

## [0.1.9] — 2026-09-16

### Added
- **An empty project can be deleted.** There was no way to delete a project in any interface, so
  a `cortex link --create` with a misspelled name was permanent: it could not be renamed, nor
  recreated — the slug was taken — nor removed. On a shared server that piles up ghost projects
  in everybody's list. Now its owner or an admin can delete it **if it has neither entries nor
  children**; with memory inside it answers 409 and nothing is touched. The line is drawn at the
  memory, not at permissions: invalidating is not deleting, and that cannot be one click away.
  See ADR-0057.

### Added
- **A project can be hung off a parent after it has been created.** The parent was only set at
  creation time, so whoever linked a repository in a hurry created a loose project with no way
  back: it could not be re-attached nor recreated, because the slug was already taken. For a
  client with several repos that are not a monorepo, that split its memory forever over a
  missing flag. It is now in `PATCH /projects/:slug` and in Settings, next to visibility and
  owner. Cycles are rejected: permissions and the pack walk up the ancestor chain, and a cycle
  would not be a wrong answer, it would be an infinite loop. See ADR-0056.

## [0.1.8] — 2026-09-16

### Fixed
- **The repeated title is stripped from summaries that were already stored, too.** The 0.1.7 fix
  acted when saving, so the existing memory — where nearly all the entries are — kept spending a
  quarter of each line of the pack repeating its own title. Migration `0018`, with the same rule
  as the code: it is only removed when the summary really does start with the title and what is
  left is a summary worth having.

## [0.1.7] — 2026-09-16

### Added
- **Reviewing the memory stops being invisible.** The health report says how many current
  entries a person has never confirmed or corrected — in a real project it was **348 out of
  348** — and links straight to that list. The Memory section gains a status filter, which is
  what turns "348 unreviewed" into somewhere to start. As long as nobody validates, status and
  confidence distinguish nothing and the pack cannot prioritise by reliability even though it
  knows how.

### Fixed
- **The health report was half full of noise, and the noise came from the graph.**
  `entities.type` accepted `decision` and `incident`, which are **entry** types, so the same
  decision was stored twice: once as an entry and once as a graph node with the whole sentence
  for a name. In a real installation, **222 nodes like that**, and the 18 contradictions
  detected were all between nodes and none between entries, with pairs as useless as "option C
  ⟷ option A". An entity is a **thing that gets named** again: the two types leave the enum,
  names are filtered by shape (no sentences, no deictics) and a migration cleans up the ones
  that were there. No entry is touched. See ADR-0055.

### Fixed
- **A long session always lost its ending, and nobody noticed.** Distillation slices the session
  into windows and keeps eight of them; on hitting the cap it cut off, so out of a 128,000
  character session the first 72,000 were distilled and the rest thrown away — and in a working
  session the conclusions are at the end. The capture also finished as `done` with its counters,
  identical to one that had fitted. Now, when it does not fit whole, the windows are spread
  across the entire session (first and last always included) and the capture records how many
  characters were left out.

### Fixed
- **Half the memory never reached an agent.** The context pack rendered five of the fourteen
  entry types, because they were five hand-written fields in one interface. Measured over a real
  project of 349 entries: **172 of 348 current ones (51%)** were of types the pack did not
  paint — among them 38 incidents, while the same project's health report warned about
  "incidents with no decision". Now everything that describes the project's **state** gets in:
  architecture, business rules, incidents, integrations, module notes and how-tos, on top of the
  five from before. The three that are a record of an event (meeting, PR, ticket) stay out on
  purpose, and a test forces that to remain a decision. See ADR-0054.
- **Every entry in the pack spent 23% repeating its own title.** The summary is taken from the
  first characters of the content, which starts with the title, so **355 of 355** summaries in
  that project began by repeating it. It is stripped on save.

### Changed
- The session context budget goes from 6,000 to **8,000 characters**: it was sized for a pack
  that covered a third of the memory. With the full pack, 8,000 is the point at which all eleven
  sections carry content — 25 entries instead of 13.
- The pack's sections are now **weighted**: what governs today's work (decisions, constraints,
  architecture) counts double what merely accompanies it.

## [0.1.6] — 2026-09-15

### Fixed
- **A deployed redesign could never reach the browser.** `/styles.css` was served with no
  `Cache-Control` and no `ETag` — only `Last-Modified` — so the browser kept the previous copy
  without asking: anyone who had been in before saw the new HTML with the old styles, half
  painted, which is indistinguishable from a broken deployment. The stylesheet now carries the
  version pinned to its URL.

### Changed
- **A full visual pass.** A coherent scale (one accent, five shades of ink, spacing in multiples
  of four, six text sizes) and a real component layer in `views/components.ts` that the screens
  **compose** instead of writing loose HTML — the same idea used to come out differently in
  every place. No CSS framework: what was missing was a scale, not a tool. See ADR-0053.
- A brand mark of our own instead of the word with its first letter in blue.

## [0.1.5] — 2026-09-15

### Changed
- **The web UI now revolves around the project.** It was eight flat links and every screen had
  its own selector, so moving from one section to another sent you back to the first project in
  the list. Now the home page is your projects and each one has its own address — `/p/<slug>` —
  with its sections hanging off it: Memory, Ask, **What agents see**, **Health**, Map, Code and
  Settings. The labels are written for whoever reads them, not for the system's insides. Every
  old address redirects. See ADR-0050.
- **What agents see and the health report now link out.** The context pack and every
  contradiction, gap or duplicate lead to the entries involved: showing a problem with no way to
  open it teaches people to ignore the warnings.
- **Entries can be corrected**, not only validated or rejected. Since an agent writes nearly all
  of it, being able to say "this is wrong" without being able to fix it left the memory with no
  way to improve.
- **AI cost moves to `/admin/usage` and only admins see it.** What the installation spends on
  inference is no business of every developer who drops in to review a decision.
- The UI is **in English** in what used to be generated on the fly too, and the product's name
  comes from `CORTEX_BRAND_NAME` in the buttons as well, not only in the header.
- The interface **works on a phone**.

### Fixed
- The knowledge map's checkbox could not be unticked from the interface.

### Added
- **A project can now be managed after it is created.** Until now visibility was set at creation
  time and there was no way to change it in any interface — no UI, no API, no CLI, not even a
  domain function — so a project born public was public forever. Now its **owner** (not just a
  global admin) can make it private or public, hand over ownership and manage members, from
  `PATCH /projects/:slug` and `POST`/`DELETE /projects/:slug/members`. See ADR-0051.
- **Every project has a slug.** A migration fills in the ones that were missing, and the
  projects a `save` creates go down the same path as `cortex link --create`: with a slug and
  with an owner. They used to be born with neither, impossible to link, to adopt or to close.

### Fixed
- **The UI's home page came up empty with hundreds of visible entries.** The 60 most recent
  entries across all projects were requested and then, in memory, the ones from projects with no
  access were discarded: it was enough for those 60 to belong to other people — or to have no
  project — for the product's first screen to show up blank. Measured against real data: 452
  accessible entries, 0 shown. The access filter moves inside the query, before ordering and
  limiting. See ADR-0052.

## [0.1.4] — 2026-09-15

### Fixed
- **Only the project's decisions reached the agent.** The context pack injected when a session
  opens was trimmed with a cut at the end, so in a large project — measured in a real one: 28,389
  characters — the 6,000 cap ate everything but part of the first section. Constraints, risks,
  technical debt and conventions **never arrived**, and nothing said so: an absent section reads
  as "there is none of that here". The server now does the trimming by splitting the budget
  across sections, each one says how many entries it left out, and the order inside each section
  goes by confidence rather than by creation date (which after a backfill orders nothing). See
  ADR-0049.

## [0.1.3] — 2026-09-15

### Fixed
- **`cortex ui` opened the browser at `localhost`.** It authenticated correctly against your
  server, asked for the single-use ticket, said "Opening the Cortex UI, already signed in"… and
  opened an address that does not exist. It is one of the most baffling failures there is,
  because the whole flow looks fine. The cause: the web's address came from a variable with a
  development default, and not from what the server itself publishes at `/client-config` — which
  exists for exactly this. The server is in charge now; `CORTEX_WEB_URL` can still force it and
  `localhost` is left as a last resort.

## [0.1.2] — 2026-09-15

### Fixed
- **`cortex auth login` went to the wrong server.** With a session already configured, running
  it without `--server` tried to authenticate against the default development server rather than
  yours — the only CLI command that did not respect what was already there. Now the commands
  that do not work inside a repository (`auth login`, `auth logout`, `ui`) follow one single
  rule: what you ask for by hand wins, then the environment, then whichever single session
  exists, and **with several it asks** instead of guessing. With nobody there — a script — it
  does not guess either: it says which ones exist and stops. The commands that do work in a
  repository keep taking it from the `.cortex.json` and never ask (ADR-0033).
- **Two connectors wrote to the wrong server.** `connect-sessions` and `connect-github` did not
  resolve the server from the folder, so with several Cortex instances configured they sent the
  knowledge to the default one. That is exactly what ADR-0033 exists to prevent.

### Changed
- **`cortex connect-sessions` no longer asks for what the folder already knows.** Run inside a
  linked repository it needs neither a slug nor a path: it takes them from the `.cortex.json`
  and from the directory. Asking for both was redundant and invited typing another project's
  slug. The explicit form still works for backfilling a different folder.

### Added
- **`GET /metrics` in Prometheus format** (ADR-0048), to find out what a health check does not
  see: the maintenance worker dying — it has no port, and it is what keeps the memory alive — or
  captures starting to fail while the service keeps answering quite happily. Standard format
  rather than a dashboard of our own: other people deploy this, they already have their own way
  of watching, and a dashboard has to be looked at. Off unless `CORTEX_METRICS_TOKEN` is
  defined; with no token it answers 404 rather than 403, so as not to announce what is there.
- The worker also beats in the database, not only to a file inside its container, which was why
  its death was invisible from outside.

## [0.1.1] — 2026-09-14

### Fixed
- **Long sessions were lost whole.** The server rejects anything over 150,000 characters with a
  413, and a working session with an agent goes well past that — measured, 154,035 in a single
  one. Long sessions are precisely the ones carrying the most knowledge, so the effect was
  losing the entire day's work. The client now trims before sending, and it does it **from the
  beginning**: a session ends in conclusions and starts in groping around, so if something has
  to be lost, let it be the groping. A marker is left so distillation does not read the cut as
  the start of the conversation.
- **`cortex doctor` raised a false alarm with several servers.** Any one of them being down
  produced "1 problem stopping Cortex from working" even if the one that folder uses was
  perfectly fine. It now only blocks on the server the folder actually uses — the one in
  `.cortex.json`, or the default; the rest is a warning, with the exact command to close that
  session if it is no longer needed. The first time somebody sees an alarm that is not true,
  they stop trusting the whole diagnosis.

### Changed
- **The decision log, revised top to bottom and in English.** It had twelve decisions **with no
  number**, hidden inside another one behind loose headings: two of them were already being
  cited by title because there was no number to point at. They are now ADR-0036 to ADR-0047,
  with their real date taken from the history. Seventeen were still marked "accepted (demo)" in
  a system deployed and in use. The ordering broke from 0024 onwards. And the new index tells
  the thread in phases — foundation, multi-user, architecture cleanup, accepted limits, product,
  real use — which is what was needed to see where this was going and why. The numbers do not
  change: 67 files cite them.

### Added
- **A per-IP limit on sending access codes.** There was already a per-email-address limit, which
  stops somebody being hammered; what it did not stop was asking for codes for many different
  addresses from a single IP, because each one got its own fresh budget. With email sending
  switched on those are real messages to real people, and a bill. Adjustable with
  `CORTEX_AUTH_IP_MAX` and `CORTEX_AUTH_IP_WINDOW_MIN`.

### Fixed
- **The installer says why it failed, instead of always blaming permissions.** It silenced
  `npm`'s output and, whatever happened, sent you off to reconfigure the npm prefix. If the
  package did not exist, if the registry did not answer or if there was a proxy in the way, the
  person went to fiddle with their configuration for nothing — and that is the first impression
  they get of Cortex. It now tells a 404, permissions and the network apart, and when it is none
  of the three it shows what npm said instead of inventing a cause.

### Changed
- **Search infers the type when the question names it.** "What technical debt is there around
  billing?" retrieved neither of the two correct entries: all five results were about billing and
  none was technical debt, because "technical debt" contributes far less to the embedding than
  "billing". That type is now nudged upwards, **without filtering** — filtering would lose the
  answer when it is stored under a different type. recall@5 0.961 → 0.987 and MRR 0.901 → 0.928
  on the eval, without moving the questions that already worked. The size of the nudge was
  chosen from the eval's curve (`CORTEX_SEARCH_TYPE_BOOST`, 0.15).

### Added
- **`cortex-admin eval`: retrieval is measured now.** 40 questions with annotated evidence
  against a fixed corpus that ships in the repo (`tests/fixtures/eval/`), with recall@5 and MRR
  broken down by kind of question — direct, paraphrased, split across several entries,
  reasoned — plus two questions whose answer is not there, to see whether the memory pretends to
  know what it does not. `--verbose` shows what came out when something fails, which is what
  tells you where to fix it. The corpus does not come from the real memory on purpose: an eval
  exists to compare runs, and the real memory changes every day.

## [0.1.0] — 2026-09-12

The first publishable release. Cortex stops being a repo you clone and becomes a server you
deploy and a CLI you install: `npm i -g @dinacodelabs/cortex`, `cortex auth login`,
`cortex setup --all`, and that laptop's agents already read from and write to the project's
memory, with no model keys and no local database.

### This release's changes, in reverse order of arrival

### Added
- **The context pack flags decisions that contradict each other** (ADR-0035). When two current
  entries clash, the pack still hands over both — which one is redundant cannot be judged
  automatically without risking deleting the good one — but it now says so **next to each of
  them**, and which was recorded first when that is known. Between entries the pair is named;
  when the contradiction is between graph entities — the frequent case — it only says that area
  is disputed, because asserting a specific pair there would be a lie. The pack used to hand
  them over as if nothing were wrong and the agent decided blind, and two different agents
  spotted it on their own and warned about it without being asked.
- **The memory, as agent tools in Pi** (ADR-0034). Cortex registers `cortex.mem_save`,
  `cortex.mem_search`, `cortex.mem_get_observation` and `cortex.mem_update`, which is what
  gentle-pi looks for to offer Cortex as the store for its working cycle. The prefix is not
  decorative: Pi keeps the first extension that registers a name and does it **silently**, so a
  bare `mem_save` would have left the tools of anyone with another memory installed
  unreachable. With the prefix they coexist, and gentle-pi recognises them just the same.
- **The API can read now.** It only wrote before: searching existed through MCP only, against
  the database, so neither the CLI nor any non-MCP integration could query the memory. There is
  now `GET /search` (with no `slug`, scoped to what you can see; with `slug`, to that project),
  `GET /entries/:id` and `PATCH /entries/:id` to correct a title and content.
- **`cortex mem`**: save, search, read and correct from the terminal, with `--json` for whoever
  calls it from code. It is also the bridge Pi's tools use, so that resolving the server and the
  token keeps living in one single place.

### Changed
- **The npm package is renamed `@dinacodelabs/cortex`.** The `@dinacode` scope is already taken
  on npm by an unrelated organisation, so the name the repo declared could not be published: the
  release would have failed with a 403 even with a correct token. The name changes everywhere —
  installer, plugin, workflows, `cortex upgrade` and docs; the command to install it becomes
  `npm i -g @dinacodelabs/cortex`. `CORTEX_NPM_PACKAGE` still works for pointing at another
  package. Since `0.1.0` never actually got published, there is nothing to redirect and nobody
  to warn.

### Fixed
- **The memory stopped filling up with echoes of itself.** When an agent saves a decision with
  the tool and, on closing the session, distillation saves it again in different words, the two
  entries arrive with different `sourceType` (`manual` and `agent_session`). The reconciliation
  branches require the same origin — so as not to rewrite curated knowledge — and the "I already
  know this" threshold sits at 0.95, so the pair went straight down the middle: measured on a
  project with several agents, that echo scores **0.86–0.88**. Now, between different origins
  and above the threshold, the reconciler is asked **only in order not to write**: nothing is
  ever modified or invalidated, and the worst that can happen is that something we already knew
  does not get added.
- **The lint sees those duplicates now.** The bar was 0.88 for everything; it now drops to 0.85
  between entries of the **same type**, which is where the echo falls, and stays put across
  different types, where looking very alike is legitimate (the incident that prompted a decision
  looks like the decision, and neither is redundant).
- **OpenCode capture stored nothing, silently.** OpenCode moved its sessions from JSON files
  (`storage/{session,message,part}`) to a SQLite database (`opencode.db`). The reader kept
  looking for the old layout, found nothing, and the hook, which is quiet by design, exited with
  0. It looked configured and stored not a single session. It now reads the database and, when
  that is not there, the file store: a laptop with an older OpenCode keeps working.
- **The bundled CLI lost `node:sqlite`, and with it OpenCode and Hermes capture.** esbuild
  rewrote `import("node:sqlite")` as `import("sqlite")` when bundling. That module does not
  exist, the import threw and the `catch` returned empty. It worked from the sources and did not
  work installed from npm, which is the worst way for something to be broken. There is a test
  that now looks at the bundle itself.
- A badly formed entry id reached Postgres and came back as a 500. It is user input: it now
  answers the same as an id that does not exist.
- **Pi receives context and captures on close now.** The hooks hung reading `stdin`: Claude Code
  writes its JSON and **closes** the pipe, but Pi calls the CLI with `execFile`, which leaves it
  open and mute. The `for await` over `process.stdin` never finished, the hook died on timeout
  and the agent started up knowing nothing about the project, silently. The read now has a time
  cap and is skipped entirely when the caller has already said everything through arguments
  (`--cwd`, `--session`). Pi's extension also closes the child's `stdin`, uses the session's
  `cwd` rather than the process's and **waits** for the context to arrive before injecting it.

### Added
- **Prompts so your agent installs it.** Two blocks in the README, ready to paste into Claude
  Code, Codex or whichever: one installs and configures the whole machine, the other connects
  one more repository. They are explicit about the one thing an agent cannot do for you, which
  is reading the code that arrives by email, and about stopping when something fails instead of
  improvising.
- **Several Cortex instances at once** (ADR-0033). The server is a property of the repository:
  `.cortex.json` accepts a `server` field and the credentials keep one session per server,
  reading the previous format without forcing anyone to sign in again. The hooks, the CLI and
  the MCP proxy resolve which one to talk to from the folder being worked in, and the token is
  looked up per server. With more than one session, `cortex link --create` demands you say which
  one: it is the only point where one client's project could be created on another's server.
  `cortex auth status` and `cortex doctor` check them all. New `cortex auth use <url>`.
- **Local mode, to try Cortex without deploying anything** (`deploy/local.yml`): a compose file
  that stands up Postgres, the API, the UI and the MCP on `127.0.0.1` with a single command, no
  domain, no TLS, no keys and without asking for a single environment variable. The data
  survives a restart, because a project memory only shows its worth once it has been
  accumulating for weeks. Before, the only way to see it working was to set up the whole
  production deployment.

### Changed
- The access code email, in English. It is the only product text that reaches somebody outside
  the application, and it had been left behind.
- **The web UI, in English.** With this, everything an outsider sees is: CLI, MCP tools, what
  they return, the plugin, the README and the web. The ADRs, the roadmap and the code comments
  stay in Spanish, being the team's working record. *(Superseded in [Unreleased]: the whole
  repository is in English now.)*
- **The text the MCP tools return, in English.** The previous pass translated the tools'
  descriptions but not what they return, which is exactly what the agent reads and often repeats
  to the user: the context pack, search results, the lint report and the confirmation on save.
  Each entry's content keeps the language it was written in; what gets translated is the
  scaffolding.
- **README in English and the internals guide as a page of its own**
  (`docs/how-it-works.md`, 498 lines). The README goes from 872 lines to 407 and keeps the
  practical part; the guide explaining embeddings, RAG, the graph and the seven agents from
  scratch is worth more as a linkable piece than buried at line 400 of a README. Seven claims
  that were no longer true were corrected, verified against the code: default models, providers,
  document slicing, embedding dimensions and configurable thresholds.
- Documentation consolidated for v0.1.0: the roadmap stops listing as pending what is already
  done and keeps what is genuinely missing; the README, `CLAUDE.md` and `CONTRIBUTING.md`
  describe the product that exists today, not the one you used to clone. There are tests
  watching the internal links, the ADRs cited and that no corporate material slips in.

### Added
- **A complete production deployment** (ADR-0027): a three-stage image with no devDependencies
  and no sources, running as the `node` user; Caddy in front with automatic TLS and a single
  domain (`/` the web, `/api` the API, `/mcp` the MCP, `/install.sh` the installer); Postgres
  with no published ports; a daily backup with 7d/4w/6m retention; `deploy/restore.sh` with a
  drill mode and `deploy/backup-now.sh`; and `deploy/README.md` with the procedures for
  updating, restoring and rotating credentials.
- **A real `/health`** in the API, the web and the MCP: it does `select 1` and returns 503 when
  the database does not answer. They used to say `ok` for as long as the process was alive,
  which is exactly what you must not tell an orchestrator. The worker, which listens on no port,
  leaves a heartbeat file the compose watches.
- Security headers on all three apps and `CORTEX_BIND_HOST` to pick which interface they listen
  on. Local only by default: facing the network is a decision for whoever deploys.
- **The CLI is published to npm as `@dinacodelabs/cortex`**: a single ~110 KB file with
  `@cortex/client` and `@cortex/shared` inside, and only three public dependencies outside (the
  MCP SDK, zod and yaml). Installed globally it takes 24 MB, against the ~235 MB of the monorepo
  clone it used to need.
- **`cortex version`** (and `--version`): the CLI's version, the server's, and the minimum client
  version the server demands. **`cortex upgrade`** installs the latest published one and reminds
  you to run `cortex setup --all` afterwards.
- **`cortex doctor`**: checks Node, the session, the server, the token, the MCP, this folder's
  link and each agent's integration in one go, and says which command fixes each failure. It
  exits with code 1 only when something genuinely stops Cortex from working.
- **`cortex toolbelt sync|doctor`**: installs your organisation's registry (third-party MCPs,
  skills and commands) into the detected agents. A dry run by default, `--apply` to write. An
  entry missing its environment variable is skipped with a warning: an MCP that is registered
  and broken is worse than one that is absent.
- **`cortex setup` covers all five agents**: Claude Code and Codex share the plugin (Codex reads
  the same marketplace; only its MCP is registered separately), OpenCode gets a JS plugin that
  injects the context and captures when the session goes idle, Pi an extension that injects the
  context as a session message and captures on close, and Hermes its hooks and its MCP in
  `config.yaml`. All of them with a backup, idempotence and `--remove`.
- **`cortex hook-capture --platform`** with automatic detection: since the plugin is the same
  for several agents, the hook works out which one from the transcript's path. It accepts
  `--session` (an id or a path) and `--cwd`, and on Codex, when the event carries neither, it
  uses that repo's most recent session.
- **Per-agent session readers**: Pi (new), and the "one single session" variants of Codex,
  OpenCode and Hermes that the hook needs. `cortex connect-sessions` accepts `pi` now.
- **`cortex setup <agent>|--all`**: installs Cortex's integration into your team's agents with
  each one's native mechanism. Idempotent, with a backup before touching anything, `--dry-run`,
  `--remove` and `--status`. Installing the CLI and configuring the agents become two different
  things: you can reconfigure without reinstalling (ADR-0032).
- **A Claude Code plugin** (`plugin/claude-code/`, the `dinacode-cortex` marketplace declared in
  this same repo): context and capture hooks, the `cortex mcp` MCP, the `cortex-capture` skill
  and `/cortex-save` in a single package the user sees and controls from `/plugin`. When it
  cannot be installed (a private repo with no access), `setup` falls back to hooks in
  `~/.claude/settings.json` and works just the same.
- **Migration from the previous installation**, inside `cortex setup` itself: the
  `pnpm -C <clone> cortex hook-*` hooks are replaced in place rather than duplicated, the MCP
  that pointed at the cloned repo is re-registered against the server, the symlinks into
  `config/` are withdrawn and the `~/.local/bin/cortex` shim is deleted. The clone in
  `~/.dinacode-cortex` is flagged but not touched: it may hold a `.env` with keys.
- **`cortex mcp`**: an MCP server over stdio that bridges to the server's HTTP MCP,
  authenticated with the token from `cortex auth login`. It is what gets registered in the
  agents (`claude mcp add cortex -- cortex mcp`): the local process never touches the database
  and the tools respect the user's permissions. With no session, or an expired token, the agent
  **still starts** (an empty tool list and a warning), rather than failing to initialise
  (ADR-0025).
- `CORTEX_HOME` replaces `~` when looking for `~/.cortex/credentials`, so a separate session can
  be used in tests without trampling the user's.
- **`cortex-admin`**: the operator commands (migrate, seed, ingest, maintain, enrich, lint, the
  heavy connectors and the services) leave the CLI for an app of their own, which lives in the
  deployment image. The `cortex` CLI keeps the developer side and stops depending on Postgres,
  Mastra and document extraction (ADR-0025).
- **Session distillation on the server** (`POST /capture/session`): the hooks send the condensed
  and scrubbed transcript, and the server distils it with its own key. No laptop needs LLM
  credentials any more. Idempotent per session — the hooks fire several times over the same
  one — and when the session has grown, only the new part is distilled (ADR-0025).
- **New API endpoints**: `GET /client-config` (public: the MCP's URL, the version and the
  minimum client version, so the CLI guesses nothing), `GET /version`, `GET /toolbelt.json`,
  `GET /projects/:slug` and `POST /projects`. With them, `cortex link` stops needing Postgres.
- **`@cortex/client`**: a new package with the whole client side (credentials, HTTP, the API's
  typed client, `.cortex.json`, transcripts). It depends on `@cortex/shared` alone, with no
  Postgres and no Mastra, which is what will allow the CLI to be distributed with `npm i -g`
  (ADR-0025). The API contracts move to `shared/api-contract.ts`, shared by server and client so
  they cannot drift apart.
- **A compiled build**: `pnpm build` (`tsc -b` with project references) generates a `dist/` in
  every package and server app, and Docker starts `node dist/...` instead of transpiling with
  `tsx` on every boot. Developing still needs no build, thanks to a `development` condition in
  the `exports` (ADR-0030).
- An `openai-compatible` provider for the LLM and for embeddings: it works for NaN, Ollama, vLLM
  or LM Studio with the same configuration. `CORTEX_MODEL_<ROLE>` accepts `provider:model` to
  send one single role to another provider (ADR-0024).
- A `CORTEX_LLM_CONCURRENCY` semaphore (default 4) shared by chat, vision, STT and embeddings:
  the provider's limit is per API key, not per endpoint.
- `CORTEX_PRICING_JSON` to correct or register model prices without deploying.
- Configurable branding: `CORTEX_BRAND_NAME` and a logo through `CORTEX_BRAND_LOGO_SVG` /
  `CORTEX_BRAND_LOGO_FILE` (ADR-0013 revised).
- Pluggable transactional email: `CORTEX_EMAIL_PROVIDER=log|brevo|smtp`, validated when the
  server starts (ADR-0028).
- Apache-2.0 licence, `NOTICE`, `SECURITY.md`, a code of conduct, issue/PR templates and
  Dependabot (ADR-0029).
- `docs/toolbelt-registry.md`: the registry's schema, so an organisation can declare its own
  toolbelt outside this repo.

### Removed
- **`cortex sync`**. It did two things at once: install Cortex and distribute the company's
  tools. They are now `cortex setup` and `cortex toolbelt sync`, and whoever types the old
  command gets a message explaining it. The `~/.local/bin` shim goes with it.

### Changed
- **The product surface moves to English**: the descriptions of the 8 MCP tools (a model that
  may be working in any language reads them), the CLI's messages, the `cortex-capture` skill,
  `/cortex-save` and the API errors the CLI consumes. The LLM agents' prompts stay in Spanish —
  the corpus is — and so do the ADRs, the roadmap and the code comments. The web UI gets
  translated later. *(Superseded in [Unreleased]: the whole repository is in English now.)*
- **`install.sh` no longer clones the repo**: it installs the CLI from npm, signs in and calls
  `cortex setup --all`. Node is not installed on its own initiative — pushing a version onto
  somebody behind their back breaks their other projects — it demands ≥ 20 and offers three ways
  to get it. The typical failures (npm without permissions, `cortex` outside the PATH) come with
  the exact command that fixes them.
- `cortex link` goes through the API instead of the database: it was the last CLI command that
  needed Postgres.
- `cortex hook-capture`, `connect-sessions` and `connect-meeting` no longer call the model: they
  only condense and send. The pipeline that distilled on the client disappears.
- The **internal process** documentation (the security audit, the refactor plan, the model
  strategy with costs and the ingestion research tied to one provider) leaves the repo: opening
  the code is not opening the process. The criterion for what gets published and what does not
  is in ADR-0031.
- `nan` becomes a **deprecated alias** for `openai-compatible` (it warns when used; it is
  withdrawn in 0.2.0). The same for `EMBEDDINGS_PROVIDER=nan`.
- `CORTEX_AUTH_DOMAIN` and `BREVO_SENDER` lose their default value: they depended on the domain
  of whoever wrote the product. With no `CORTEX_AUTH_DOMAIN` anybody can sign up, and the server
  warns about it at startup.
- The corporate toolbelt leaves the repo for a private one; `config/toolbelt.json` is left with
  the product's own (ADR-0014 revised, ADR-0026).
- Test fixtures moved to `example.com`; references to real clients neutralised.
- `xlsx` is installed from SheetJS's official CDN (0.20.3) instead of npm, whose version is
  abandoned with two unfixed CVEs.

### Fixed
- When the command Pi's extension runs fails, it now says so on stderr. It used to swallow it
  and the agent started with no context without anything indicating it.
- **The memory stopped recognising what it already knew when it came from somewhere else.** The
  reconciliation NOOP required `sourceType` to match, so an entry distilled from a session was
  never compared against the same information captured by hand. The effect, seen while testing
  with real agents: the agent repeats in its answer what the memory has just told it, capture
  distils that, and the memory fills up with echoes of itself. Recognising a near-identical no
  longer depends on the origin. Modifying curated knowledge still requires it, which is what
  actually needed protecting.
- **`cortex setup` no longer falls over a broken symlink** from the previous installation. When
  the skill and the command moved inside the plugin, the links `cortex sync` had left pointing
  at the cloned repo were left dangling, and writing through one fails with ENOENT. It brought
  down the whole `setup --all`. The link is now replaced by a real file, which also fixes the
  worst case: with a LIVE link you would be writing inside somebody else's repo. Found while
  migrating a real machine.
- **A rejected inference key no longer passes for "there was nothing to save".** The distiller
  swallowed any error from the window, so a 401 from the provider returned `saved: 0, failed: 0`
  and status `done`: all green, zero knowledge, and so on indefinitely. A rejection from the
  provider now surfaces and the capture is marked failed with its reason. The rest (invalid
  JSON, a window that yields nothing) is still skipped, which genuinely is recoverable. Found
  while deploying the production server.
- The three sign-up errors a user sees (a mistyped email, a domain that is not allowed, too many
  codes in a row) were still in Spanish. They were spotted on deployment: they are the first
  thing somebody reads when they try to get in and cannot.
- `cortex link` no longer blows up while listing when an old project has no slug. One piece of
  old data brought the whole command down instead of listing the rest.
- `scrub()` is applied on **every** capture path: until now only Claude's transcripts reached the
  model clean; those from Codex, OpenCode, Hermes and meetings went raw. The server also cleans
  what it receives again, without trusting the client.
- `resolveEntities` grouped by name ignoring the type, so it merged different entities and
  deleted the loser with no way back. The key now includes the type.
- Picking the canonical entity had no stable tie-break and depended on Postgres's row order; it
  was the cause of an intermittent integration test.
- `loadEnv` resolved the `.env` relative to its own source file, so it broke on compiling or on
  moving the package. It now looks by `CORTEX_ENV_FILE`, `INIT_CWD` and cwd.
- An environment variable declared but empty did not fall back to its default:
  `EMBEDDINGS_PROVIDER=` broke startup instead of using `local`, and an empty key cut the
  fallback chain short.
