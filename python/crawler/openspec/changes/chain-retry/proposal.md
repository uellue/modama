# Proposal

## Why

On 2026-11-14 the night's indexing on staging failed: in the indexing DAG's run `manual__2026-11-14T01:46:32…`, batch 183 of `run_transform_batch` failed its three tries with HTTP 429, because OpenSearch ran out of heap. To retry it, @weber needed Airflow's web page: an SSH tunnel to port 18081, a login, a German interface, Dags → the DAG → Läufe → the run → "Dag Lauf zurücksetzen" → "Nur fehlgeschlagene Tasks bereinigen". @weber (item 362 of the open-items page, 2026-11-14): "we should have a command line tool for that"; on the shape below: "Your proposal sounds good!"

I read the request as the general rule "an admin retries a failed indexing run from the command line, and finds the command from `modama-chain status`", with tonight's run as its first example. The harvest DAG's failures are not part of it (out of scope, below).

## What Changes

- **`modama-chain retry`**: takes the failed indexing run of this endpoint's newest harvest run that has one (the same runs `status` reads), and lists on stdout the task instances that Airflow would clear: failed and upstream_failed, as the page's "Clear only failed tasks" does. Without `--yes` it changes nothing. With `--yes` it clears them through Airflow's REST API, by the call the page makes, and the run is queued again. It leaves the run alone if an indexing run of a later harvest is queued or has started (an older harvest's versions would overwrite newer ones), or if it is still queued or running. Exit status 0: nothing left to retry, or cleared now; 1: a failed run was listed but not cleared; 2: Airflow or the warehouse database cannot be reached, or Airflow refused the account.
- **`modama-chain status`** names the command on its line for a failed indexing run (`…  harvest run …; to retry: modama-chain retry`), so the next person finds it in the output.
- **The chain tool only reads, except `retry --yes`**: the requirement changes for this one call. The Airflow account that `modama-chain` already uses (`MODAMA_CHAIN_AIRFLOW_USER`, `_PASSWORD`, in the Viewer role) gets a second role in the search stack: `index-retry`, which may edit the indexing DAG and its runs and nothing else (design A8).
- Request recorded as scenario E in `design/requirements-pipeline.md` 2.1. Its accounts line in 2.4 changes: the Viewer account may also retry indexing runs. The README of `modama-chain`, the search stack's README and `init-airflow.sh` (the role), and the staging runbook (the command instead of the web page) change with it, and so does the backlog.

Behaviour towards the user: one new subcommand, `modama-chain retry`, which with `--yes` is the first `modama-chain` call that changes something (task instances of one run of the indexing DAG, in Airflow). `status` gets one more phrase on its indexing line when that run failed. Nothing changes for the crawl, the records, the harvest, the index or the search. The staging and test stacks' account `chain` gets the role `index-retry`. The e2e test gets one more fault, a failed indexing run, retried by the command (about 3 minutes longer).

The leans I took as assumptions, each with examples and its reason, are in `design.md` (A1 to A10). @weber reads them before the build.

Out of scope (next steps, in the backlog): failed runs of the harvest DAG (`warehouse_harvest_and_index`; @weber asked about indexing, tonight's case). Retrying a failed run when a later harvest's indexing has already started (A2; for example with a check that no record of the failed run has a newer harvest event). Telling the transformation branch from the file-metadata branch (the backlog's item on `status`). A note on the cleared run in Airflow. Re-running on the DAG's latest version. Retrying several runs in one call. Production (`deploy/`).

Serves: @weber's request 362 (2026-11-14); `design/requirements-pipeline.md` 1.3 (admin time) and 1.4 (admins find the command from what they see, as with the scripts in `deploy/`); 2.4 "The operator stays in control" ("easy way to influence what is happening"); 2.5, the freshness time T, which stops at a harvest without a successful indexing run until that run is retried.

## Capabilities

### New Capabilities
- `chain-retry`: retrying the failed indexing run of the crawler's endpoint from the command line: which run, what is listed, what is cleared, the exit statuses.

### Modified Capabilities
- `chain-trace`: the status names `modama-chain retry` on a failed indexing line; "The chain tool only reads" gets its one exception, `retry --yes`.

## Impact

- `python/search-chain/`: `src/modama_chain/warehouse.py` (the indexing run's Airflow id in `IndexRun`, the clear call of one run), `chain.py` (the choice of the run, the status's phrase), `cli.py` (`retry`, `--yes`), `tests/` (the choice of the run with canned runs; the Airflow calls against a fake Airflow server; output and exit statuses), `README.md`.
- `prototypes/search-stack/`: `init-airflow.sh` (the role `index-retry`, given to the account `chain`, also to an existing one), `docker-compose.yml` (its comment), `test_e2e.py` (a failed indexing run, retried), `README.md` (accounts).
- `python/crawler/`: `design/requirements-pipeline.md` (scenario E, the accounts line), `design/field-tests/search-stack-staging-runbook.md`, `BACKLOG.md`.
- No new dependency: the Airflow calls use the standard library, like `status`'s.
