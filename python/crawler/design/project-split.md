# Splitting the work into projects: stakeholders, options, upstream, alternatives

Status: **draft**, not reviewed by a person. Author: Claude (coding agent), 2026-11-15, for a discussion with @weber after the demo of 2026-11-17. Every option below is a proposal; nothing here is decided. Request (@weber, 2026-11-15): "I think we should separate what we worked on as several projects in e.g. modama-rdm to make things reusable by different people in different contexts, and also distribute development and maintenance a bit. modama then just pulls everything together. Can you figure out different potential stakeholders that would use different parts in different ways? What can we upstream to which projects, e.g. improved XDG matching rules and new formats? [...] just prepare proposals and options. Also feel free to do some background research on upstream projects, alternatives available to users and developers, etc." Additions the same day: "...also refs the bit about preparing this as series of easy to review PRs with clear history" (section 3) and "...and the bigger question on how to organize such work between agents and humans" (section 4).

I read "projects" as separate Git repositories in the GitHub organisation modama-rdm, each with its own issues, releases and maintainers, and "modama" as the top-level repository, which deploys them together. "Stakeholder" here means anyone who would install, run, contribute to or depend on one part, a wider sense than the three personas of `stakeholders.md` (operator, maintainer, search user), which stay as they are.

Marks used: **[evidence]** with its source in this repository or on the web; **[assumed]** where nobody has asked for it yet. Web facts were checked on 2026-11-15; what could not be checked says so.

## For people (one screen)

**What we have** is one repository with six parts that different people could use on their own: the crawler (a file tree published over OAI-PMH, with dataset recognition and extraction), two format collections (common formats; electron microscopy), the chain tool `modama-chain` (trace, status, review, browse), the composition of the EOSC Data Commons search stack with our patches, and the NFS crawl benchmark. The `crawler` branch holds 917 commits not on `master`, 643 of them in the crawler and the format collections.

**Leans, one per section:**

- **Stakeholders (1).** Seven groups outside ER-C could use a part on its own (S2 to S8); the strongest evidence is for the EOSC Data Commons community (our patches and findings are theirs) and for electron microscopy software users (the formats-em collection rests on RosettaSciIO and LiberTEM's knowledge). Other institutes' RDM teams are plausible but nobody has asked yet; the demo audience is the first place to ask.
- **Split (2).** Option B, *four repositories by audience*: `modama-crawler` (core plus the common formats and the benchmark), `modama-formats-em`, `modama-search-stack` (composition, patches, `modama-chain`, embedding service, field-test and perf scripts), and `modama` itself. Staged: formats-em first, since decision 241 already plans it and it has its own community. Strongest argument against: one person maintains all four today, so the split adds release work before it brings anyone in.
- **Series (3).** Keep the full history in the private working repository, and give each public repository a curated series built from the final tree: one logical change per pull request, in dependency order, each green in CI, each linking the decision-log rows it implements. The migrations keep their revision ids (staging's database has them).
- **People and agents (4).** Keep today's way (one principal, coding agents in worktrees, a private tracker) and move a repository to a maintainer of its own as soon as someone takes it, formats-em first. Agents see staging through the drop box now and a read-only MCP server later (MA2). A person pushes and opens every upstream pull request.
- **Upstream (5).** First the small, measured ones: the EOSC harvester's deletion bug together with a warehouse bug it hides (the deletion path still selects `records.doi`, a column a migration dropped; found for this document), the warehouse's one validator and embedding threads, the search's keyword fields, RosettaSciIO's Merlin encoding and blockfile import. shared-mime-info: offer HDF5's IANA type, the NumPy type and AppleDouble's magic, which fit its rules; keep the EM types in our collection until a name is in use elsewhere. EOSC Data Commons has an AI policy (disclose model and prompts, PRs under 2,000 lines and 10 files, no unsupervised agents): our series must follow it.
- **Alternatives (6).** Nothing else does the whole of it (file tree to a searchable index with domain formats); the closest are NOMAD Oasis (EM parsing and search, but by upload) and Diskover or FSCrawler (a file tree indexed in place, but without formats or OAI-PMH). Our distinctive parts are dataset recognition of multi-file acquisitions and the EM extractors. One to look at for the core: the maintained `oaipmh` library (4.0.0, 2026-10) has a server part that could replace our own.
- **Open questions (7)**, ten of them, each with options and a lean; three decide the rest: how many repositories and when (P1), who builds and composes the images staging runs (P2), and how history is kept (P4).

---

## 1. Stakeholders: who would use which part, and how

The parts, as they are in the repository today:

| Part | Where now | What it is |
|---|---|---|
| Crawler core | `python/crawler/` (`modama-crawler`) | walk, recognition framework, MIME type per file (vendored `freedesktop.org.xml` and our curation `formats/core/er-c.xml`), collapse and Zarr collections, extraction pool with time limits, extractor identity, PostgreSQL store with Alembic migrations, OAI-PMH server, `records` command, pytest plugin for collections |
| Common formats | `python/modama-formats-common/` | images, Python data science (NumPy, HDF5, NeXus, HyperSpy, MATLAB, pickles, notebooks, Zarr), office, text, structured data |
| EM formats | `python/modama-formats-em/` | DM3/DM4 and workspaces, Merlin, K2IS, EMPAD, block files, MRC, Direct Electron, Hitachi; readers RosettaSciIO and mrcfile |
| Chain tool | `python/search-chain/` (`modama-chain`) | trace, status, review, browse across crawler, harvester, warehouse and OpenSearch; reads the crawler's tables as an interface |
| Search stack | `prototypes/search-stack/` | compose files for the EOSC Data Commons stack (harvester in the warehouse's Airflow, warehouse, OpenSearch, search API, matchmaker), 10 patches, embedding service for the GPU server, field-test and perf scripts, the end-to-end test |
| Benchmark | `python/crawler/benchmark/` | the crawl measured over NFS with production's mount options; "works for any implementation" (its README) |
| modama | the rest of the repository | Nextcloud, WebDAV, SMB ingest, permissions, management interface, the Rust agent |

| # | Stakeholder | Part and use | Example: what they install and run | Basis |
|---|---|---|---|---|
| S1 | ER-C: operator, maintainer, search user | all of it, as one deployment | `./upstaging.sh --build`; `modama-chain status`; AI mode in matchmaker | **[evidence]** `stakeholders.md`, five days of staging |
| S2 | RDM team of another institute that wants a search over its own file store | crawler, common formats, search stack; a domain collection of theirs | `pip install modama-crawler modama-formats-common`, `MODAMA_DATA_ROOT=/data modama-crawler crawl`, `modama-crawler serve`, then the search stack's compose file pointed at that endpoint | **[assumed]**; the demo's audience (RDM experts, `stakeholders.md`, search user) is where to ask. Nothing else indexes a file tree in place with domain formats and publishes it over OAI-PMH (section 6) |
| S3 | Developer who needs only file-type identification with shared-mime-info's rules done right | `mime.py`'s checking order (longest glob, magic priorities, ties to the common ancestor) | today: nothing installable on its own; better: pyxdg with our fixes (section 5) and `xdg.Mime.get_type2(path)` | **[evidence]** for the gap: pyxdg lacks the longest-pattern rule and checks magic in the wrong order (`BACKLOG.md`, pyxdg); **[assumed]** that others need it |
| S4 | Developer or facility who needs one format collection: which files in a tree are Merlin, K2IS or EMPAD acquisitions, with their header values | `modama-formats-em` with the crawler's `records` command, no database | `pip install modama-formats-em`, `modama-crawler records /mnt/acquisitions --verbose` | **[evidence]** for the use: the `records` command works without a database (`README.md`); decision 241 (EM collection, "a separate repository later"); **[assumed]** for demand outside ER-C |
| S5 | EOSC Data Commons community (developers and operators of harvester, warehouse, search, matchmaker) | our patches and findings; the search stack as a reference deployment of a file-store source; `modama-chain` as a pipeline debugger | they merge a patch; they run `docker compose up` of our composition to reproduce a finding; `modama-chain trace /path` | **[evidence]** metadata-warehouse#151 holds our findings; `BACKLOG.md`, "Sync with upstream", the EOSC items; the discussion of AI mode without login with an EOSC developer (`BACKLOG.md`, matchmaker) |
| S6 | Users of EM software (RosettaSciIO, HyperSpy, LiberTEM) and those projects' maintainers | fixes to the readers; the formats-em collection's fixtures and units findings; recognition of multi-file acquisitions | a RosettaSciIO maintainer merges the Merlin `latin-1` fix; a LiberTEM user runs `modama-crawler records` to find all K2IS captures before analysis | **[evidence]** for the fixes (`BACKLOG.md`, RosettaSciIO); **[assumed]** for the LiberTEM user |
| S7 | Operators of OAI-PMH aggregators (OpenAIRE, B2FIND, a national portal) | the crawler's endpoint, as a source to harvest | nothing installed; they harvest `https://<host>/oai?verb=ListRecords&metadataPrefix=oai_dc` and check it with their validator | **[assumed]**; our endpoint is tested with sickle, oaipmh and oaipmh-scythe (`AGENTS.md`, "Real clients"), not yet with an aggregator's validator |
| S8 | Storage and HPC engineers who want to know what a crawl costs their NFS server | the benchmark | `sudo ./nfs-up.sh`, `./run.sh <shape>` with their own crawler | **[assumed]**; the benchmark measures from outside and "works for any implementation" (`benchmark/README.md`) |
| S9 | modama colleagues (ingest, permissions, management interface) | the crawler as one more service of the deployment | the crawler image in `deploy/docker-compose.yml` | **[evidence]** top-level `AGENTS.md`; the crawler is not yet in `deploy/` |

Not a stakeholder of this split: people who use the kaizen plugin, which already lives in its own repository (`/docs/working-with-claude.md`).

## 2. Options for the split

What already holds, whichever option: collections are pip packages with the entry point `modama.formats` (decision E-a, `architecture.md`; R2: "Handlers can be developed in separate repositories by separate teams"); decision of 2026-10-16: "the split is a move, not a redesign". The crawler image is built today from four folders of the same checkout (`prototypes/search-stack/crawler.Dockerfile`, `additional_contexts` `em`, `common`, `chain`), and staging builds from the shared checkout (`AGENTS.md`, "The shared checkout and staging").

Three things cost the same in every option and are listed once here:

- **The extractor identity across repositories.** It is a digest of the installation: Python version, name and version of every installed distribution, and the source of format-providing packages and of anything installed from a path (`identity.py`, docstring). It does not care which repository a package came from, so a split does not break it. The one cost: the first deployment from released packages instead of editable installs changes every distribution's version (`0.0.1.dev0` to a release), so the next crawl extracts everything again; `modama-crawler runs` says how much and how long beforehand (decisions 260, 275).
- **The crawler's tables as an interface.** `modama-chain` reads the tables `datasets`, `members`, `directories`, `records` and `crawl_runs` (`python/search-chain/src/modama_chain/crawler.py`) and imports `modama_crawler` in `crawler.py`, `live.py` and `cli.py` for browse's live views. In separate repositories it needs a declared compatible range, for example `modama-crawler>=0.3,<0.4` and the schema's Alembic head checked at start (`schema.py` already does this for the crawler's own commands).
- **Staging's build.** Docker Compose takes a Git URL with a ref and a subfolder as a build context and as an additional context ("`build: https://github.com/mycompany/example.git#branch_or_tag:subdirectory`", [Compose build reference](https://docs.docker.com/reference/compose-file/build/)). So staging can build from pinned refs of several repositories without a shared checkout; or each repository publishes an image and staging pulls tags.

### Option A: one repository, several published packages

Everything stays in `modama-rdm/modama`; each Python folder is released to PyPI on its own tag (`crawler-v0.3.0`, `formats-em-v0.2.0`).

```
modama/
  python/crawler/              -> modama-crawler on PyPI
  python/modama-formats-common -> modama-formats-common
  python/modama-formats-em     -> modama-formats-em
  python/search-chain          -> modama-chain
  prototypes/search-stack/     (not released; the deployment)
  deploy/, modama-rs/, ...
```

- Depends: as today; the crawler image keeps its four contexts.
- Maintainers: @weber for all; colleagues by area through CODEOWNERS.
- Cost: lowest. One CI with path filters; tag-per-package releases; no cross-repository version matrix.
- **Strongest argument against:** it does not distribute anything. An EM software developer who wants to fix the Merlin reader faces a repository with Nextcloud, Rust and Samba in it, and an issue tracker where their topic is one of hundreds; the request's goal ("reusable by different people in different contexts, and also distribute development and maintenance") is missed.

### Option B: four repositories by audience (lean)

```
modama-rdm/modama-crawler        crawler core, core collections, modama-formats-common,
                                 benchmark/; two distributions from one repository
modama-rdm/modama-formats-em     the EM collection; fixtures (RosettaSciIO's under their licence)
modama-rdm/modama-search-stack   compose files, patches/, embedding-service/, field-test/, perf/,
                                 python/search-chain (modama-chain), the end-to-end test;
                                 builds the crawler image from released packages
modama-rdm/modama                deploy/ includes the search stack's compose file at a tag
```

- Depends: `modama-formats-em` → `modama-crawler`, `modama-formats-common` (Hitachi reads TIFFs with common's image area, `pyproject.toml`); `modama-chain` → `modama-crawler` (a range); the search stack's crawler image → all three by version; `modama` → the search stack by tag.
- Maintainers: crawler and common formats, @weber; formats-em, an EM software developer as co-maintainer when found **[assumed]**; search stack, @weber with the colleague who develops the warehouse's interface (`stakeholders.md`, maintainer) **[assumed]**.
- Cost: three more CIs (the crawler's suite needs PostgreSQL; formats-em's needs RosettaSciIO's test files); releases on PyPI with trusted publishing; one version bump in the search stack per release; issues triaged in four places. The common formats stay with the core, because R21 asks for "a core collection of common formats [that] ships with the framework" and every crawler test run uses them.
- **Strongest argument against:** one maintainer today; four release processes before a second maintainer exists is overhead without the payoff. Answer: stage it (formats-em first, the search stack when the EOSC patches are offered upstream), and keep Option A's layout for the rest until someone asks.

### Option C: one repository per package

```
modama-rdm/modama-crawler, modama-formats-common, modama-formats-em, modama-chain,
modama-search-stack, modama-crawl-benchmark, modama-embedding-service, modama
```

- Depends: as B, with formats-common, the chain tool, the benchmark and the embedding service on their own.
- Maintainers: one per repository in principle; in practice the same people as B.
- Cost: highest. Seven CIs; the crawler's tests use the common formats (the MIME database of all installed collections, `testing.py`), so formats-common's release gates the crawler's CI or the crawler pins a version of a package that depends on it (a cycle in development); the embedding service is a few files whose only user is the search stack.
- **Strongest argument against:** it splits along package lines nobody has asked for; each split adds a version to coordinate and a place to look, for parts (the benchmark, the embedding service) that have no user outside the search stack today.

**Lean: B, staged** (P1). Order: formats-em out first (decision 241; its own community; its fixtures are RosettaSciIO's and its licence question is RosettaSciIO's relicensing, section 5); then the search stack, when the first EOSC patches are offered, so that EOSC developers find a repository with only their topic; the crawler last, from what remains. The benchmark stays a folder of the crawler until someone outside wants it.

## 3. Turning the `crawler` branch into reviewable series

Context: after the demo, work moves to a private working repository with issues on the institute's GitLab, and the public repositories get curated series: "one logical change per merge request, rebuilt from the final tree (like kernel subsystem maintainers, but on GitHub/GitLab)" (`kaizen.md`, notes of 2026-11-14, items 378–381). The kernel's rule: "Separate each logical change into a separate patch. [...] each patch should make an easily understood change that can be verified by reviewers. Each patch should be justifiable on its own merits." ([Submitting patches](https://docs.kernel.org/process/submitting-patches.html)).

What the branch holds (`git rev-list --count master..crawler`, 2026-11-15): 917 commits; 643 touch the crawler or the format collections, 77 formats-em, 88 the search stack, 46 the chain tool, 119 `modama-rs` or `deploy` (the agent work, which belongs to modama, not to this split). The first crawler commit is `d23a0dc4` "WIP crawling" (2026-06-19).

### Three ways to keep or rebuild history

| Way | How | Good | Bad |
|---|---|---|---|
| H1 Filtered full history | `git filter-repo --path python/modama-formats-em/ --path-rename python/modama-formats-em/:` into the new repository (git's own docs recommend filter-repo over filter-branch, [git-filter-branch](https://git-scm.com/docs/git-filter-branch)) | `git blame` and every reason in place; cheap | publishes the inner monologue @weber does not want public ("too many commits to publish", item 378); WIP commits that do not pass CI; messages refer to files left behind; needs a scrub for host names |
| H2 Fresh series from the final tree | write N commits/PRs that each add a slice of today's tree, in dependency order; the old history stays private | each PR reviewable and green; the story told in the order a reader needs | effort; `git blame` starts at the series; the first PRs are large |
| H3 Both (lean) | H1 into the private working repository (an archive, tagged `history-2026-11`), H2 for the public one; each PR's description links the decision-log rows and the specs it implements | reviewable public history; the full why stays available to maintainers | two histories to keep apart; later fixes go to the public repository first and back into the private one |

Rules for the series, whichever repository (the lean for P4):

- One logical change per PR, a few hundred lines of code plus its tests and spec; vendored or generated files in a commit of their own (a 45,000-line `freedesktop.org.xml` is one commit with its upstream tag, never mixed with code).
- Every PR passes CI on its own; the series is ordered so that each PR uses only what earlier ones added.
- The description starts from the PR's own diff, grouped by area (standing rule), with the decision-log rows (`architecture.md`) and the spec (`openspec/specs/<capability>/`) it implements; the long reasons stay in those documents, not in the PR.
- The Alembic migrations keep their revision ids and files (`0001_baseline` to `0004_crawl_runs_listing_errors`): staging's database is at the head, and a squashed baseline would make `modama-crawler migrate` fail there. They arrive in the PR that adds the store, all four at once.
- The fixtures' recorded results (`expected/`) come with the format they test, never in a bulk PR.
- For EOSC Data Commons repositories their AI policy adds: one scope, under 2,000 changed lines and 10 files, the model, its version and the prompts disclosed, no agent's plan in the PR, and a person who can explain the change (section 5). Our own series can take the same limits, so that one way of preparing serves both.

### Worked example: the crawler core, first three PRs

| PR | Contents (today's files) | Size, roughly | Reviewable on its own because |
|---|---|---|---|
| 1 MIME type of one file | commit 1: `formats/core/freedesktop.org.xml` and its licence notice, unchanged from the upstream tag; commit 2: `pyproject.toml` (MIT, entry point `core`), `mime.py`, `mimedb.py`, `formats/core/er-c.xml`, `test_mime.py`, `test_mimedb.py`, spec `mime-database` | 320 lines of code plus tests | one function, `type of path`, testable without a database or a walk; the er-c.xml curation (`*.raw`, AppleDouble) is visible as data |
| 2 Recognition over a tree, no database | `formats/__init__.py` (Entry, Directory, Dataset, Result, Format, Collection, runner), `walk.py`, `selection.py`, `formats/collapse/`, `formats/zarr/`, `records.py`, `render.py`, `records` in `cli.py`, `testing.py`; specs `recognition`, `crawl` (walk part), `format-selection`, `records-cli`, `formats-testing` | about 2,300 lines plus tests; could split into 2a (framework and walk) and 2b (selection and collapse) | output a reviewer can run: `modama-crawler records <folder>` |
| 3 Store and OAI-PMH server | `store.py`, `schema.py`, `migrate.py`, `migrations/` with the four revisions, `server.py`, `crawl`, `serve`, `migrate`, `runs` in `cli.py`; `test_server.py`, `test_clients.py` (sickle, oaipmh, oaipmh-scythe), `test_migrations.py`, `test_locks.py`; specs `records`, `crawl-runs` | about 1,300 lines plus tests | a harvester can harvest it; the real-client tests are the acceptance |

Then: 4 extraction pool, time limits and CPU budget (`extraction.py`, `cpus.py`); 5 extractor identity and the spot check (`identity.py`, migration 0002 already in 3); 6 harvest trigger and timer (`harvest.py`); 7 subtree crawl, once merged. The common formats follow as one PR per area (image, pydata, office, text, structured), in the order of their OpenSpec changes.

Per option: in A the series goes to `modama-rdm/modama` under `python/`, one series per folder, and the same PR order holds. In B and C each new repository starts with its own series: formats-em's first PR adds the package skeleton and one format (MRC: one file, one magic, mrcfile; the smallest whole example), the next ones one format each with its fixtures; the search stack's first PR is the compose file with no patches, then one PR per patch with its measurement, so that each patch can be compared with its upstream issue. In C the extra repositories (benchmark, embedding service) get one PR each, as they are small.

Trade-offs: H3 costs one to two days of an agent's work per repository plus the review of each PR by a person **[assumed, not measured]**; reviews by people outside the project only happen if PRs are small. A series rebuilt from the final tree describes what is, not how it came about, which is what a reviewer needs; the how stays private and in the decision log.

## 4. Organising the work between people and coding agents

Sources: `kaizen.md` notes of 2026-11-12 to 15, `/docs/working-with-claude.md` (Goal 3), `AGENTS.md` ("Parallel coding agents", "The shared checkout and staging"), `requirements-operations.md` (MA2, MA7).

What works today **[evidence]**: one principal (@weber) briefs a main session, which briefs coding agents, one worktree and one venv each, and merges into `crawler`; a reviewer agent that did not write the code checks changes over a few hundred lines; the open-items page is the tracker for questions and answers; agents never push; staging is reached through @weber's terminal, the drop box `.claude/field-tests/` and browse snapshots. What hurts **[evidence]**: every look at staging goes through one person (note of 2026-11-14); the page "is in effect an issue tracker" with too much inner monologue for a public record (items 378–381); agent memory is per user and checkout, so team knowledge must be in the repository (`working-with-claude.md`, Goal 3).

Roles, whichever option: the **principal** sets priorities and decides; a **maintainer** per repository merges and releases; **reviewers** (people) read PRs in their area; **coding agents** write code, prepare series and review each other's work before a person does.

### W1: one principal, agents per task, a private working repository (today's way, moved to GitLab)

- Briefs: the principal or the main session. Review: a reviewer agent, then the principal. Issues and decisions: GitLab issues in the private working repository; decisions in each part's `design/architecture.md`. Staging: drop box now, read-only subtrees next (`requirements-operations.md` Q4: "the two named, through a read-only mount, before the MCP server"). Curated series: an agent prepares them in a worktree from the public repository's `master`; the principal reads, pushes and opens the PR.
- A week: Monday the principal triages last week's staging review into issues; three agents take one issue each in worktrees; Wednesday a reviewer agent checks two changes; Thursday staging rebuilds and the review shows the fixes; Friday an agent prepares a three-PR series for formats-em, the principal pushes it.
- **Strongest argument against:** it scales with one person's attention; that is what the split is meant to change. **[evidence]** for how it works; **[assumed]** for the GitLab part, not yet set up.

### W2: a maintainer per repository, the principal integrates (lean as the target)

- Briefs: each maintainer, for their repository, with their own agents. Review: a reviewer agent, then the repository's maintainer; the principal reviews only what changes an interface (the crawler's tables, the entry point, the image's contents). Issues: in each public repository; decisions: in each repository's `design/`; cross-repository decisions in modama's. Staging: the integration repository (modama or the search stack) owns staging; maintainers and their agents see it through the MCP server with limits the server and file system enforce (MA2, items 372, 373). Series: each maintainer signs off their own; the principal signs off the version bumps in modama.
- A week: the formats-em maintainer's agent fixes a DM tag error from Monday's review and releases `modama-formats-em 0.4.1`; Tuesday the search-stack maintainer bumps it and rebuilds staging; Wednesday the principal looks at the review with both, by "files and events of interest" (note of 2026-11-14); Thursday an EOSC developer comments on a warehouse patch PR, the search-stack maintainer answers.
- **Strongest argument against:** there is no second maintainer yet; until there is, W2 is W1 with more ceremony. **[assumed]** throughout.

### W3: agents as contributors with their own accounts

- An agent persona per role (builder, reviewer, format author) with its own bot account, a token with the Developer role, protected branches, MR-only merges, branches `agent/<name>/...` (proposal in `working-with-claude.md`, Goal 3, "Agent persona and powers"). Agents open draft PRs themselves; people review and merge.
- A week: the review agent runs nightly on staging's review and opens issues; a builder agent takes issues labelled `agent-ok`, opens draft PRs; the maintainer reviews in the morning.
- **Strongest argument against:** EOSC Data Commons' AI policy says "Fully unsupervised agentic tools [...] are NOT ALLOWED" (section 5), so agent-opened PRs would be refused where many of our upstream changes go; and agents opening issues and PRs in public repositories is posting on someone's behalf, which the project forbids today (`AGENTS.md`, "Issue tracker": "Post nothing [...] unless @weber asks"); and content from staging (file names, headers) would flow into public trackers without a person in between ("Media competency for agents", `working-with-claude.md`). **[assumed]**; nothing of it built.

**Lean:** W1 now, W2 per repository as soon as someone takes one (formats-em first), W3's bot account only inside the private working repository, never with public posting rights. Common to all: decisions prepared with examples (MA7); a person pushes and signs off every PR that leaves the private repository.

## 5. Upstream candidates

The list of record is `BACKLOG.md`, "Sync with upstream", with each item's state (found, worked around here, drafted, posted, merged, released, moved) and its evidence; this section adds each upstream's contribution route and what exists there on the topic, checked on 2026-11-15 by a research agent (links below; the agent downloaded sources where it says "on main"). Nothing has been posted; posting is @weber's (`AGENTS.md`, "Issue tracker"). Effort: S under a day with its test, M a few days, L more.

**Before anything goes to EOSC Data Commons:** the organisation has an [AI policy](https://github.com/EOSC-Data-Commons/ai-policy) for all its repositories (read by the author, 2026-11-15): "You MUST disclose if AL/LLMs were used to generate or review the code", with the model, its version and the prompts; "Fully unsupervised agentic tools like OpenClaw are NOT ALLOWED"; "The AI generated plans from coding agents SHOULD NOT be included in the pull request"; "pull requests MUST have a single, clear scope", "SHOULD NOT have more than 2,000 lines of code change" and "SHOULD NOT have more than 10 files of changes"; "any AI/LLMs generated contribution may be rejected if not within them". Our patches are all within the size limits; the disclosure (model and prompts) and a person who can explain each change are what the series in section 3 must add for them.

### freedesktop.org shared-mime-info

Route (research agent; a second fetch by the author was stopped by the site's bot check, so the quotes are the agent's): merge requests on [gitlab.freedesktop.org/xdg/shared-mime-info](https://gitlab.freedesktop.org/xdg/shared-mime-info), rules in [CONTRIBUTING.md](https://gitlab.freedesktop.org/xdg/shared-mime-info/-/blob/master/CONTRIBUTING.md): formats internal to one application don't belong, but "a file type which is visible to end users but only used by one application is still useful to have in a shared database"; "Mime-types used should be IANA registered mime-types when possible", the old name kept as an alias; small magic offsets; "Merge requests are required for new mime-types and should include one or more test files" (`tests/mime-detection/list`). GPL-2.0. Latest release 2.5.1 (2026-06-29); we vendor 2.4 (`formats/core/LICENSE.freedesktop.org.xml`). Domain types are merged: FITS (MR [!173](https://gitlab.freedesktop.org/xdg/shared-mime-info/-/merge_requests/173), 2022), SageMath (MR !87); MR [!440](https://gitlab.freedesktop.org/xdg/shared-mime-info/-/merge_requests/440) (`image/fits`) open since 2026-10-10. No issue or MR found on HDF5's registered type, NumPy, MRC, NeXus, Gatan DM or AppleDouble.

| Candidate | Our change | Evidence it helps | Effort | Fit with their rules |
|---|---|---|---|---|
| HDF5's IANA type | `application/vnd.hdfgroup.hdf5` as a subclass of `application/x-hdf`, magic at 0 and 512, alias `application/x-hdf5` (`modama-formats-common/.../pydata/pydata.xml`) | upstream gives HDF4 and HDF5 one type, so an HDF5 file cannot be told from HDF4 by type; MATLAB 7.3 files have the signature at 512 | S | good: an IANA-registered type (registered 2026-03-17, per our XML's comment; the IANA entry not re-checked here), the old name as alias, as their rules ask |
| NumPy `.npy` | `application/x-npy`, magic `\x93NUMPY`, aliases `application/x-numpy-data` (file(1)) and `image/x-silx-numpy` (silx) (`pydata.xml`) | names in use by file(1), PRONOM fmt/2112 and silx's desktop file (Debian list, decision 308) | S | good: visible to users, used by more than one application |
| AppleDouble magic | `multipart/appledouble` gets RFC 1740's magic `0x00051607` at 0 (`formats/core/er-c.xml`, decision 371) | 3,306 `._*.npy` files on staging failed extraction as NumPy (er-c.xml's comment) | S | good for the magic; **not** our `._*` glob with weight 90, which overrides every extension and is a site decision |
| `*.raw` demotion | `*.raw` also on `application/octet-stream` (er-c.xml) | ER-C: almost every `.raw` is detector data | — | not upstream: a site's policy, stays in our curation |
| EM types (DM3/DM4, MRC, Merlin, K2IS, block file, EMPAD, DE) | magic rules in `modama-formats-em/*/*.xml` under `application/x.` names | they work on staging | M each (test files under a free licence) | weak today: no name is in use anywhere (our comments: Debian list, shared-mime-info, none); [RFC 6838](https://www.rfc-editor.org/rfc/rfc6838.html#section-3.4), 3.4: "x." names are "intended exclusively for use in private, local environments" and "cannot be registered"; first a name agreed with RosettaSciIO or the vendors. Exception: MRC, where Debian's media-types maps `*.mrc` to library records (`application/marc`), a clash worth an issue on its own |

The Debian page @weber mentioned, [MimeTypesSupport/PackageList](https://wiki.debian.org/MimeTypesSupport/PackageList), lists per MIME type the packages whose desktop files claim it, "as reported by AppStream", data "from Sid 2024-08-18": a report of names in use (we used it to choose names, decision 308), not a place to register types. A second route is Debian's [media-types](https://salsa.debian.org/debian/media-types) (`/etc/mime.types`), which takes IANA-registered types through [reportbug](https://bugs.debian.org/media-types); it fits HDF5's registered type, not our `x.` names.

### pyxdg

Route: merge requests on [gitlab.freedesktop.org/xdg/pyxdg](https://gitlab.freedesktop.org/xdg/pyxdg); no CONTRIBUTING; LGPL-2. Last release 0.28 (2022-06-05), last commit 2025-05-31, 8 merge requests open, among them !19 (tests for shared-mime-info 2.5, 2026-07-19). No issue on the longest-glob rule or the magic order.

| Candidate | Our change | Evidence | Effort | State |
|---|---|---|---|---|
| Longest glob first in `get_type2`; magic checked from the highest priority in `MagicDB.match_data(possible=...)`; `GlobDB.all_matches()` returning patterns and keeping every literal match; `_is_text` public | `mime.py` works around all four (`BACKLOG.md`, pyxdg; review D10) | `a.tar.gz` becomes `application/gzip`; an SVG becomes `application/xml` | M | *found*. Maintenance is minimal, so a merge may take long; the work-around stays either way. Lean: one issue with the two wrong results as tests, then a merge request if a maintainer answers |

### RosettaSciIO

Route: [CONTRIBUTING.rst](https://github.com/hyperspy/rosettasciio/blob/main/CONTRIBUTING.rst): issues with a minimal example and traceback; pull requests to `main`, reviewed by "at least one other member of the development team"; small test files in the pooch registry; ruff and codespell. GPL-3.0-or-later; relicensing to BSD-3-Clause in [#51](https://github.com/hyperspy/rosettasciio/issues/51) (open, last activity 2026-11-10) and draft PR [#555](https://github.com/hyperspy/rosettasciio/pull/555). Release 0.15.0 (2026-10-06); commits to 2026-11-13.

| Candidate | Our change or finding | Evidence | Effort | On their side |
|---|---|---|---|---|
| Merlin header in Latin-1 | `merlin.read_header` (formats-em) reads it in Latin-1 | staging run 3: 97 of 104 failed Merlin headers, `UnicodeDecodeError` on 0xB5 ("µA") | S | none found; `f.read(384).decode()` still on main (`rsciio/quantumdetector/_api.py`) |
| Lazy import of scikit-image in blockfile | none (we keep the extra) | 173 MB of dependencies for the reader, image 345 to 561 MB | S | `import skimage` at top level on main; PR #527 removed only a vendored function |
| Readers on file handles | we pass our own handle with a 64 KiB buffer (branch `dm-handle`) | DM reads 8.7× the bytes it needs with NFS's 1 MiB `st_blksize` | — | PR [#375](https://github.com/hyperspy/rosettasciio/pull/375) "Add file handle API" open since 2025-03-07, issues #302, #331: support it with our measurement rather than a new PR |
| Block file camera length (×10⁻¹, not ×10⁻⁴) and MAGIC 259 (16-bit) | our description keeps the header's value; fixture `stingray` | mm against m beside tia and Velox | S | none found; PR #562 (blockfile axes) open since 2026-11-09, worth a comment |
| Merlin Quad from bytes; DM lazy RGBA; hspy lazy metadata signals; DE mapping (scales set to 1, gain key, errors) | worked around (`BACKLOG.md`) | reproductions in `BACKLOG.md` | S–M each | none found for the first three; DE PR #557 open since 2026-10-24 |
| Time zone of block files' `Acquisition_time` | `serial_date_to_datetime` without conversion | the same file gives another time under another `TZ` | S | not searched |

### LiberTEM

Route: [contributing.rst](https://github.com/LiberTEM/LiberTEM/blob/master/docs/source/contributing.rst): pull requests from forks, one issue per PR, with tests; MIT. Release 0.16.0 (2026-05-19).

| Candidate | Our change | Evidence | Effort | On their side |
|---|---|---|---|---|
| CPU count in containers: `min(physical cores, dask.system.cpu_count())` instead of `psutil.cpu_count(logical=False)` (`utils/devices.py`) | we count CPUs ourselves (`cpus.py`, change `cpu-budget`) | oversubscription in a CPU-limited container | S | no issue on cgroups; PR [#995](https://github.com/LiberTEM/LiberTEM/pull/995) "Set CPU scheduling affinity" open (WIP) since 2021 names containers. *Drafted*, fire and forget (`BACKLOG.md`) |

### EOSC Data Commons

No CONTRIBUTING in the four repositories; access for project members through the project's chat ([organisation profile](https://github.com/EOSC-Data-Commons/.github/blob/main/profile/README.md)); the AI policy above applies. Our findings are parked on [metadata-warehouse#151](https://github.com/EOSC-Data-Commons/metadata-warehouse/issues/151) ("Instructions for first local test deployment", open since 2026-07-15).

| Project (licence, release) | Candidate | Evidence | Effort | On their side |
|---|---|---|---|---|
| metadata-crawlers, the harvester (Apache-2.0, v1.3.0 of 2026-11-04) | deletions: `getattr(record.header, "status", None) == "deleted"`, where oaipmh-scythe's `Header` has `deleted` | line 157 in our pin `9c120f5`, verified by the author; line 170 in v1.3.0 (agent); its test mocks `header.status` | S | only mentioned in #151 |
| metadata-warehouse (Apache-2.0, v1.10.0 of 2026-11-02) | the deletion branch `SELECT id, doi, url FROM records` (`src/transform/transform_core.py:111`) after `0005_remove_doi` dropped `records.doi` (`op.drop_column('records', 'doi')`, PR #190, 2026-10-08) | verified by the author in our pin `0b461ce`; on main and `development` too (agent). Hidden today because the harvester never reports a deletion: fix the two together, or the harvester's fix turns into failing batches | S | no issue found |
| metadata-warehouse | harvester on `POST /harvest_event_bulk` (exists since PR #85) | about 8× for the harvest (estimate); staging: 1.45 million records in 5 h 14 min | M (two repositories) | no issue found |
| metadata-warehouse | one `jsonschema` validator per process | patch `warehouse/0001`, 21 ms against 0.18 ms per record, 2.5× per batch | S | no issue found |
| metadata-warehouse | pooled database connections | about 3× for the harvest (estimate) | M | issues #19, #154 ask for SQLAlchemy, nothing on pooling |
| metadata-warehouse | `EMBEDDING_THREADS`, embedding in order of length | patch `warehouse/0002`: 194 against 118 texts/s; 7× on mixed batches, identical vectors | S | no issue found |
| metadata-warehouse | setup scripts that fail silently, scheduler health check, search API settings, first index, `records_harvested`, paused triggered DAG, Alembic variable names | reproductions in `BACKLOG.md` | S each | in #151 only |
| data-commons-search (MIT, v0.10.2) | keyword leg on the root copies `_title`, `_description`, `_subject` | patch `search-api/0001`; the nested fields never match | S | issue #9 (wildcards on nested `creators`) closed 2025-11-28; worth reading before the PR |
| data-commons-search | `EMBEDDING_THREADS` for uvicorn workers; `UnboundLocalError` on the chat's error path | `cpu-budget` review M5; staging 2026-11-12 | S | no issue found |
| data-commons-search | prompts and tools of the chat, tailored to a file store | `requirements-operations.md` (AI mode tailored to the site) | L | not searched; a conversation before code |
| matchmaker (MIT, v0.14.0 of 2026-11-05) | AI mode without login as a setting; model from the search API; links with brackets; process count instead of `-i max` | patches `matchmaker/0001`–`0003`; decision 112 | S each | no issues found; upstream is discussing AI mode for anonymous users (`BACKLOG.md`) |

### Others, each from `BACKLOG.md`

| Project | Candidate | On their side (agent) | Lean |
|---|---|---|---|
| mrcfile | NumPy 2.5's `newbyteorder` deprecation | issue [#75](https://github.com/ccpem/mrcfile/issues/75) and PR #76 open, no maintainer answer; last commit 2026-03-02 | watch; a thumbs-up with our NumPy version at most |
| zarr-python | a group listing fails as a whole on one unknown codec | [#4453](https://github.com/zarr-developers/zarr-python/issues/4453) open, related PR #4551 | not reported (@weber, 323); a comment on #4453 if wanted |
| Celery | `consumer_timeout` | [#6760](https://github.com/celery/celery/issues/6760) open, milestone 5.8.0 | stands: our stack runs Airflow's `CeleryExecutor` with RabbitMQ (`docker-compose.yml`, `broker.conf`); the agent reports that the warehouse moved its own tasks from Celery to Airflow (PR #192), which does not change that; the broker setting stays ours, an upstream note in the warehouse's README at most |
| pypdf | recovery reads whole files | PR [#4431](https://github.com/py-pdf/pypdf/pull/4431) ("Scan the file once", for issue #4428) open since 2026-11-14 | add our measurement (50.8 GB read for a 50 MB file) to it |
| olefile | code page read as signed | issue [#144](https://github.com/decalage2/olefile/issues/144) open since 2021, maintainer agreed, no PR | a PR with `& 0xFFFF` and a test, S |
| Pillow | `getexif()` on PNG decodes the image | none found | fire and forget, S |
| python-docx, python-pptx, odfpy, openpyxl | read every part on open | not searched | an issue each with the byte counts, fire and forget |

**Lean for the order:** first the pairs that are small and measured: the harvester's and the warehouse's deletion bugs together, the warehouse's one validator, RosettaSciIO's Merlin encoding and blockfile import, olefile's code page; then the embedding threads and the search's keyword fields; then shared-mime-info's HDF5 and NumPy types and AppleDouble's magic as one issue first ("are scientific types welcome?"); the larger EOSC items (bulk harvest, pooling, prompts) as conversations before code.

## 6. Alternatives users and developers have today

Checked on 2026-11-15 by a research agent (PyPI JSON, GitHub releases and pages, the freedesktop GitLab API, Maven Central, project pages); not run, so "better" and "worse" are read from each project's own description, against our approach (shared-mime-info rules plus Python readers plus OAI-PMH over a file tree). Dates are of the latest release.

**In short:** none combines indexing in place, metadata of domain formats and OAI-PMH output. The closest are NOMAD Oasis (EM parsing, schemas and search, but by upload) and Diskover or FSCrawler (a file tree indexed in place, but without format semantics or OAI-PMH). Siegfried is the one tool that gives PRONOM identifiers next to freedesktop MIME types. EOSC Data Commons has its own type lookup, `mimedb`, built from jshttp's mime-db and Galaxy's datatypes, not from shared-mime-info: a place where our format names and theirs should meet (P6).

### Format identification

| Tool | Latest release | Licence | Better or worse than ours |
|---|---|---|---|
| [shared-mime-info](https://gitlab.freedesktop.org/xdg/shared-mime-info/-/releases) | 2.5.1, 2026-06-29; commits to 2026-11-09 | GPL-2.0-or-later | our base (we vendor 2.4, from Debian); few scientific formats, so our rules stay |
| [pyxdg](https://pypi.org/project/pyxdg/) | 0.28, 2022-06-05; last commit 2025-05-31 ([GitLab](https://gitlab.freedesktop.org/xdg/pyxdg)) | LGPL-2.0 | what `mime.py` builds on; no release in three years, and the two checking-order bugs (section 5) |
| [Apache Tika](https://tika.apache.org/) detection | 4.2.0 ([Maven Central](https://repo1.maven.org/maven2/org/apache/tika/tika-core/), staged 2026-10-25) | Apache-2.0 | better: looks inside ZIP and OLE2 containers, reads freedesktop-format magic; worse: a JVM or a server |
| [Siegfried](https://www.itforarchivists.com/siegfried/) | [v1.11.9](https://github.com/richardlehane/siegfried/releases), 2026-09-27 | Apache-2.0 | better: PRONOM identifiers with format versions and freedesktop data in one tool, with a basis per match; worse: a Go binary, identification only |
| [DROID](https://github.com/digital-preservation/droid/releases) | 6.9.14, 2026-09-17 | BSD-3-Clause | the reference of digital preservation; Java, batch reports |
| [fido](https://pypi.org/project/opf-fido/) | opf-fido 1.6.1, 2022-12-22; commits to 2026-09-16 | Apache-2.0 | Python and PRONOM; no release in three years |
| [file / libmagic](https://www.darwinsys.com/file/) | 5.48, tag 2026-06-07 ([GitHub](https://github.com/file/file)) | BSD-style | larger magic database; no hierarchy, no glob logic, text output instead of a stable identifier |
| [python-magic](https://pypi.org/project/python-magic/) | 0.4.27, 2022-06-07 | MIT | a thin libmagic wrapper |
| [Magika](https://github.com/google/magika) | Python [1.0.3](https://pypi.org/project/magika/), 2026-05-04 | Apache-2.0 | better on text and code; a fixed set of types, EM formats not seen (its type list not checked) |

### Metadata extraction

| Tool | Latest release | Licence | Better or worse than ours |
|---|---|---|---|
| [Apache Tika](https://tika.apache.org/) parsers | 4.2.0 | Apache-2.0 | better: breadth for office and PDF, parsing in forked processes; worse: nothing for EM formats; a JVM |
| [ExifTool](https://exiftool.org/history.html) | 13.63, 2026-11-10 | Perl's terms | better: the most complete EXIF and TIFF tags, some microscope tags; worse: a Perl subprocess |
| [RosettaSciIO](https://pypi.org/project/rosettasciio/), HyperSpy | 0.15.0 and 2.5.0, both 2026-10-06 | GPL-3.0-or-later | the EM reference, which we use; reads whole files in places (section 5) |
| [nexusformat](https://pypi.org/project/nexusformat/) | 2.1.0, 2026-10-05 | BSD | NeXus semantics over plain h5py |
| [pynxtools](https://pypi.org/project/pynxtools/), [pynxtools-em](https://pypi.org/project/pynxtools-em/) | 0.16.0, 2026-10-02; 0.4.6, 2026-06-26 | Apache-2.0, LGPL-3.0-or-later, MIT | better: maps vendor formats to a community schema (NXem), used in NOMAD; worse: converts files rather than describing them, heavier |
| [Bio-Formats](https://github.com/ome/bioformats/releases) | 8.5.0, 2026-03-18 | GPL-2.0 | better: light microscopy and OME-XML; worse: a JVM, thinner on EM |
| [MarkItDown](https://pypi.org/project/markitdown/) | 0.1.9, 2026-10-21 | MIT | text for embeddings, little structured metadata |
| [Docling](https://github.com/docling-project/docling/releases) | 2.150.1, 2026-11-14 | MIT | better: PDF layout and tables for AI search; worse: heavy ML dependencies |
| [mammoth](https://pypi.org/project/mammoth/) | 1.13.0, 2026-09-26 | BSD-2-Clause | narrow and light; we use it |
| [Unstructured](https://pypi.org/project/unstructured/) | 0.27.37, 2026-11-06 | Apache-2.0 | like Docling, heavy |

### OAI-PMH servers and file-system-to-repository tools

| Tool | Latest release | Licence | Better or worse than ours |
|---|---|---|---|
| [pyoai](https://pypi.org/project/pyoai/) | 2.5.1, 2022-03-08 | BSD | client and server framework; unmaintained |
| [oaipmh](https://pypi.org/project/oaipmh/) ([eth-library](https://github.com/eth-library/oaipmh)) | 4.0.0, 2026-10-12 | BSD-3-Clause | the maintained fork of pyoai, client and server; we use its client in tests. Its server part could replace our werkzeug server (`server.py`, 312 lines): a question for the core's review, not checked |
| [oai_repo](https://pypi.org/project/oai-repo/) | 0.5.2, 2026-05-08 | Apache-2.0 | an OAI-PMH repository over any backend |
| [InvenioRDM](https://inveniordm.docs.cern.ch/releases/v14/version-v14.0/) with invenio-oaiserver | v14.0, 2026-08-07; [invenio-app-rdm](https://pypi.org/project/invenio-app-rdm/) 14.0.7, 2026-11-13 | MIT | better: DOIs, curation, access control; worse: files are deposited, not indexed in place |
| [DSpace](https://github.com/DSpace/DSpace/releases/tag/dspace-10.1) | 10.1, 2026-09-14 | BSD-3-Clause | as Invenio |
| [Dataverse](https://github.com/IQSS/dataverse/releases) | 6.12.1, 2026-10-08 | Apache-2.0 | better: a dataset model, extraction for tabular and FITS files; worse: deposit-based |
| [iRODS](https://github.com/irods/irods/releases) | 5.1.0, 2026-10-15; [indexing plugin](https://github.com/irods/irods_capability_indexing/releases) 5.0.2 | BSD-3-Clause | better: a catalogue in place with policies; worse: the data must live under iRODS; an OAI-PMH server not found (not verified) |
| [DataLad](https://pypi.org/project/datalad/) | 1.8.0, 2026-11-03; [datalad-catalog](https://github.com/datalad/datalad-catalog) 1.1.1, 2024-01-22 | MIT | better: provenance; worse: the tree must become DataLad datasets; catalogue and metalad quiet since 2024 |
| [OpenAIRE Graph](https://graph.openaire.eu/), [validator](https://www.openaire.eu/validator-registration-guide) | hosted | — | a target for our endpoint, not an alternative: a repository registers its base URL after validating against the [OpenAIRE Guidelines](https://guidelines.openaire.eu/en/latest/) (S7) |
| [Kadi4Mat](https://pypi.org/project/kadi/) | 1.14.0, 2026-11-03 | Apache-2.0 | better: lab notebook and workflows; worse: records uploaded, not indexed |
| [NOMAD Oasis](https://nomad-lab.eu/nomad-lab/nomad-oasis.html) | [nomad-lab](https://pypi.org/project/nomad-lab/) 2.0.1, 2026-11-02 | Apache-2.0 | the closest: parsers (EM through pynxtools-em), schemas and search in one product; worse: upload-based, a large stack |
| [Diskover](https://github.com/diskoverdata/diskover-community) community edition | v2.3.5, 2026-02-19 | Apache-2.0 | better: indexes a file tree in place into Elasticsearch with a search interface; worse: file attributes only, no formats, no OAI-PMH |
| [Starfish Storage](https://www.starfishstorage.com/) | commercial, no version found | proprietary | a file catalogue at scale with tags and instrument workflows; no OAI-PMH mentioned |

### Research-data search

| Service | State | Better or worse than ours |
|---|---|---|
| [EOSC Data Commons](https://www.eosc-data-commons.eu/) ([repositories](https://github.com/orgs/EOSC-Data-Commons/repositories)) | active (commits 2026-11-06 to 13), no tagged releases seen by the agent | what we compose; natural-language search with `/chat` and an MCP endpoint ([data-commons-search](https://github.com/EOSC-Data-Commons/data-commons-search)); its [mimedb](https://github.com/EOSC-Data-Commons/mimedb) overlaps with our format names |
| [B2FIND](https://www.eudat.eu/services/b2find) (EUDAT) | hosted, CKAN-based | harvests OAI-PMH and maps to EUDAT Core; our endpoint could feed it (S7) |
| [Onedata](https://onedata.org/) | 25.2, MIT | a data fabric over storage, not a catalogue of an existing NFS tree |
| [OpenAIRE Explore](https://explore.openaire.eu/), [DataCite Commons](https://commons.datacite.org/) | hosted | search over published, mostly DOI-bearing records; not an institute's internal store |
| [Google Dataset Search](https://datasetsearch.research.google.com/help) | hosted | public pages with schema.org markup only |
| [re3data](https://www.re3data.org/) | registry | where to register once a repository is public, not a search |
| [FSCrawler](https://github.com/dadoonet/fscrawler/releases) | 3.0, 2026-08-26 | the nearest "search our own file store" tool: Tika into Elasticsearch, full text, no EM semantics; licence not seen |

Not verified: release dates of the hosted services; whether iRODS, Kadi4Mat or NOMAD Oasis serve OAI-PMH; the licences of FSCrawler and EOSC's mimedb; Magika's full type list; whether the 4.x Tika detection page differs from the 3.2.3 one the agent read.

## 7. Open questions for @weber

Numbered P1 to P10 (P for "project split", apart from the Q numbers of the requirements). Each has options with an example, a lean, and, where it is a research question, the ways to find the answer.

- **P1 How many repositories, and when?** (a) A, one repository with packages: `pip install modama-formats-em` works, issues stay in `modama-rdm/modama`. (b) B staged: `modama-rdm/modama-formats-em` in December, `modama-search-stack` with the first EOSC PR, the crawler from what remains. (c) C: seven repositories at once. [lean: (b)] Ways to find out: ask the demo's audience which part they would install (S2); ask one EM software developer whether they would co-maintain formats-em (S6); count after three months which repository got outside issues.
- **P2 Who builds the crawler image, and what does staging run?** (a) The search stack builds it from released packages (`pip install modama-crawler==0.3.0 modama-formats-common==0.3.0 modama-formats-em==0.4.1`), staging pulls the search stack at a tag. (b) Each repository publishes an image to its GitHub registry; the search stack composes by image tag. (c) Staging builds from Git refs, `build: https://github.com/modama-rdm/modama-crawler.git#v0.3.0:python/crawler` (Compose supports it, section 2). [lean: (a) for releases, (c) for trying a branch on staging before a release, which replaces today's "staging builds from the shared checkout"] Way to find out: one staging build with (c) from a branch, measuring the build time against today's.
- **P3 Where are packages published?** (a) PyPI (`modama-crawler` is free: `https://pypi.org/pypi/modama-crawler/json` answered 404 on 2026-11-15). (b) Git URLs only (`pip install git+https://github.com/modama-rdm/modama-crawler@v0.3.0`). [lean: (a) from the first release, with trusted publishing from GitHub Actions, because S2 and S4 install with `pip install` and a Git URL dependency cannot be published on PyPI] Way to find out: check the other names (`modama-formats-common`, `modama-formats-em`, `modama-chain`) before the first release.
- **P4 How is history kept?** (a) H1, filtered full history public. (b) H2, a fresh series, the old history dropped. (c) H3, the full history in the private repository, a series in public. [lean: (c)] Way to find out: run H1 on formats-em into a scratch repository and read its log as an outsider would (an agent's hallway test of `git log`), half a day.
- **P5 Names: keep the `modama-` prefix?** (a) Keep: `modama-crawler`, `modama-formats-em`; the organisation is modama-rdm, the names say where they belong. (b) A neutral name for the reusable parts, for example `filetree-oai` for the crawler, so that S2 does not read it as "ER-C's system". [lean: (a); renaming later costs a PyPI redirect package] Way to find out: ask two people outside ER-C what they expect from each name.
- **P6 Where do our MIME definitions go?** (a) Upstream to shared-mime-info, type by type, where a name is in use (HDF5's IANA type, NumPy's). (b) A package of our own with scientific definitions for anyone using shared-mime-info (`modama-mime-science`, the XML only). (c) Apache Tika's `tika-mimetypes.xml`, which already names several of ours (MATLAB, pickle, INI). (d) Keep them in each collection, as now. [lean: (a) for the types with names in use, (d) for the EM types, whose `application/x.` names nobody else uses yet; not (b), which would be a registry nobody asked for] Way to find out: an issue in shared-mime-info asking whether scientific types are welcome, with HDF5 as the first case (section 5).
- **P7 Who maintains which repository?** (a) @weber all, colleagues review by area. (b) A co-maintainer per repository: formats-em someone from the EM software community, the search stack the colleague who develops the warehouse's interface. [lean: (b) as the aim, (a) until each is found] Ways to find out: ask in person; offer formats-em on the RosettaSciIO and LiberTEM channels once it has a README for outsiders.
- **P8 The EOSC patches: carry, fork or upstream?** (a) Patches in the search stack, applied at build time, as now (`patches/`, 10 of them). (b) Forks in modama-rdm with our commits on branches. (c) Upstream first, patches only until a release has them (`BACKLOG.md`'s states, "moved" closes an item). [lean: (c) with (a) as the means; no forks, which would need rebasing for every upstream release] Way to find out: offer the two smallest (harvester deletions, the one-validator patch) and see how fast they are reviewed.
- **P9 Work organisation.** W1, W2 or W3 (section 4). [lean: W1 now, W2 per repository with each co-maintainer, W3 only inside the private repository]
- **P10 Licence of formats-em while RosettaSciIO is GPL-3.0-or-later.** (a) Stay MIT and wait for RosettaSciIO's relicensing (decision 242). (b) GPL-3.0-or-later for formats-em. [lean: (a), checked again before the first release, as decision 242 says] Way to find out: the state of hyperspy/rosettasciio#51 before the first release (section 5).

## How this was made

Read: `AGENTS.md` (top level and crawler), `CONTEXT.md`, `BACKLOG.md` ("Sync with upstream"), `design/stakeholders.md`, `design/prior-art.md`, `design/architecture.md` (decisions E-a, 2026-10-16, 241, 242, 253–260), `design/requirements.md` (R1, R2, R21), `design/requirements-operations.md` (MA2, MA7, Q4), `design/kaizen.md` (notes of 2026-11-10 to 15), `/docs/working-with-claude.md`, the four `pyproject.toml`, the MIME definitions of every collection, `identity.py`, `crawler.Dockerfile`, `docker-compose.yml` of the search stack, `.gitmodules`. Counted with `git rev-list --count master..crawler [-- <path>]` after merging `crawler` (head `9dd4099b`). Web research by two research agents and the author on 2026-11-15; each web fact has its link. Re-checked by the author: the EOSC AI policy, RFC 6838 3.4, the Compose build reference, git's filter-branch warning, the kernel's "Separate your changes", the modama-rdm repository list and `modama-crawler` missing on PyPI; the harvester's and the warehouse's deletion code in our pinned submodules (`metadata-crawlers` `9c120f5`, `metadata-warehouse` `0b461ce`). Not re-checked: shared-mime-info's CONTRIBUTING (the site's bot check refused the author's fetch; the quotes are the research agent's), and the issue and PR states, which the agent read through GitHub's search API and pages.
