# Tasks

Written with the leans of the brief of 2026-11-14 (@weber 362, "Your proposal sounds good!") as assumptions A1 to A10 in `design.md`, to be confirmed by @weber before the build. Every spec scenario is cited by the task that tests it.

## 1. Requirements

- [ ] 1.1 Scenario E in `design/requirements-pipeline.md` 2.1, with @weber's words of item 362 verbatim and how I read them (the general rule, tonight's run as its example); the accounts line of 2.4 as A8 settles it. Verify: `git diff` shows both; the quotes match the proposal's.

## 2. modama-chain

- [ ] 2.1 The choice of the run (A2, A3) in `chain.py`, a function of the endpoint's harvest runs and indexing runs; `IndexRun` gets the Airflow run id (`dag_run_id`). Verify: `tests/test_retry.py`, one test per scenario of "Retry takes the indexing run of the newest harvest run that has one" (Tonight's failed run, A run of the harvest run succeeded, The run has not ended, A harvest run without an indexing run yet, No indexing run) and of "A failed run is left alone once a later harvest's indexing has started" (The next night's run succeeded, The next night's run is queued), each on canned runs, as `test_rules.py` tests T; each fails before the code.
- [ ] 2.2 The clear call in `warehouse.py` (A5): `POST /api/v2/dags/warehouse_transform_index/dagRuns/{run}/clear`, the run id percent-encoded, body `{"dry_run": true, "only_failed": true}` or `{"dry_run": false, "only_failed": true}`, with the token from `/auth/token`; HTTP 401 and 403 told apart from an unreachable Airflow. Verify: tests against a fake Airflow server (`http.server` in a thread, recording requests): the paths and bodies exactly; a run id with `+` and `:` (`manual__2026-11-14T01:46:32.517000+00:00`) reaches the server unchanged; 403 raises the error that names the missing right.
- [ ] 2.3 `modama-chain retry [--yes]` in `cli.py` (A6, A7): stdout and stderr as in design A6, the clear before stdout is written, exit statuses 0, 1, 2. Verify: tests with the fake Airflow and canned harvest runs for "A failed batch", "The list is Airflow's", "A failed run with nothing to clear" (no clear request sent, also with `--yes`), "Clearing tonight's run" (one dry run, then one clear), "Retrying again", "An account without the right", "Airflow unreachable", "A closed pipe" (the clear request recorded, status 0); the commands typed as the README shows them.
- [ ] 2.4 `status`'s phrase (A9) in `chain.py`. Verify: tests of "A failed indexing run" and "A successful indexing run" (chain-trace) on canned runs; each fails before the code.
- [ ] 2.5 `python/search-chain/README.md`: the opening sentence ("It only reads", except `retry --yes`), a section `retry` (which run, what it lists, `--yes`, the exit statuses, the example of design A6), "Configuration" (the Airflow account: Viewer for `status`, plus the role `index-retry` for `retry`), "What it reads" (the clear call), "Tests". Verify: read against the specs; the commands in it are those the tests type.

## 3. Search stack

- [ ] 3.1 `init-airflow.sh`: the role `index-retry` (`can_read`, `can_edit` on `DAG:warehouse_transform_index` and `DAG Run:warehouse_transform_index`), given to the account `chain` in addition to Viewer, also when the account exists already, and without failing when it has the role (check what FAB's `airflow users add-role` does then); the comment in `docker-compose.yml` and `README.md` ("Secrets as files", the accounts). Verify: `./uptest.sh` twice on the same volumes (a new and an existing account), then the account's roles through `airflow users list` in `airflow-api-server`; `docker compose config --quiet` of the test deployment and of staging (with a fake `staging.env`).
- [ ] 3.2 Staging runbook (`design/field-tests/search-stack-staging-runbook.md`): retrying a failed indexing run with `docker compose exec crawler modama-chain retry`, then `--yes`, instead of the web page; the role reaches staging's existing account `chain` with the next `./upstaging.sh`. Verify: the test stack's equivalent runs as written (task 4.1); staging is not reachable from the VM, so the staging commands only as `docker compose config` with a fake `staging.env`.

## 4. End-to-end

- [ ] 4.1 `test_e2e.py`, a failed indexing run before `test_a_failed_harvest` (design A10): first the smoke test alone, a write block on the index makes `run_transform_batch` fail; then "Tonight's failed run" and "A failed batch" against the real Airflow (exit 1, the list equal to Airflow's `failed` and `upstream_failed` task instances of the run), "The list is Airflow's", "An account without the right" with the crawler's account, "A failed indexing run" (the status's phrase), "Clearing tonight's run" after the block is removed (status shows `queued` or `running`, then the run succeeds and T moves past the harvest), "Retrying again" and "Only retry --yes changes Airflow" (task instance states read before and after `trace`, `status`, `review` and `retry` without `--yes`); the block removed in a `finally`. Verify: `./downtest.sh --reset && ./uptest.sh && ./runtest.sh e2e` passes, with the number of skips and the run's duration (about 3 minutes more expected); only with the main session's OK for the stack and image builds.

## 5. Checks

- [ ] 5.1 Review of the code by an agent that did not write it (`retry --yes` changes data in Airflow: standing rule), given the code, the specs and `design.md`, not the author's conclusions. Verify: findings verified and addressed or listed in the hand-over.
- [ ] 5.2 `uvx pre-commit run --all-files` from the repository root after `git add` of new files; `modama-chain`'s suite (`pytest python/search-chain/tests`) with the number of skipped tests. Verify: both outputs in the hand-over.
- [ ] 5.3 `BACKLOG.md`: the line for `modama-chain retry`, and the next steps of the proposal's "Out of scope" (the harvest DAG's failures; a failed run once a later harvest's indexing has started, with the overlap check as one way). Verify: `git diff`.

## Workflow follow-up

- @weber reads the assumptions A1 to A10 in `design.md` before the build (the propose, review, apply order of `python/crawler/AGENTS.md`, "OpenSpec").
- After the merge and the next `./upstaging.sh`: @weber retries the next failed indexing run on staging with the command, or tries `modama-chain retry` once on a healthy stack (`nothing to retry`, exit 0).
- Archive after @weber's review.
