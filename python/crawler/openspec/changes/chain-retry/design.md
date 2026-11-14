# Design

## Context

The indexing DAG `warehouse_transform_index` (metadata-warehouse v1.10.0, `airflow/dags/transform_index.py`) indexes the harvest events of one closed harvest run, named in its conf (`harvest_run_id`). The harvest DAG `warehouse_harvest_and_index` starts it after each harvest (`TriggerDagRunOperator`, `wait_for_completion=True`). It runs `plan_batches`, then one mapped `run_transform_batch` and one mapped `run_filemeta_batch` per batch (each `retries=2`, so three tries), then `summarize_transform` and `summarize_filemeta`; `max_active_runs=1`. A failed batch leaves its records out of the index, and `modama-chain status`'s freshness time T stops before that harvest run (chain-trace, "The status states the freshness time"; `tests/test_rules.py`, the case h1 success, h2 failed, h3 success).

`modama-chain` already reads the runs of this DAG (`warehouse.index_runs`: `POST {MODAMA_CHAIN_AIRFLOW}/auth/token` with `MODAMA_CHAIN_AIRFLOW_USER` and `_PASSWORD`, then `GET /api/v2/dags/warehouse_transform_index/dagRuns?order_by=-start_date`, page by page), and `status` keeps the runs whose `harvest_run_id` is one of this endpoint's harvest runs (the warehouse database, the endpoint of `MODAMA_CHAIN_OAI_URL`).

The stack runs Airflow 3.3.2 (`prototypes/search-stack/warehouse-airflow.Dockerfile` builds on `search-stack-airflow-upstream:3.3.2`, upstream's `docker/airflow/Dockerfile`: `FROM apache/airflow:3.3.2`) with the FAB auth manager (`docker-compose.yml`, `AIRFLOW__CORE__AUTH_MANAGER`). The constraints of 3.3.2 pin `apache-airflow-providers-fab==3.9.0` (`constraints-3.3.2/constraints-3.12.txt` line 137, `constraints-3.13.txt` line 135).

## What Airflow 3.3.2 offers (read at tag `3.3.2` and `providers-fab/3.9.0`)

Paths below are under `airflow-core/src/airflow/` unless they say otherwise.

- **The page's "Clear Run" dialog** calls `DagRunService.clearDagRun` twice: on opening, with `dry_run: true` and `only_failed` from the "only failed" choice, to show the affected task instances (`ui/src/queries/useClearDagRunDryRun.ts` lines 42–46, `ui/src/components/Clear/Run/ClearRunDialog.tsx` lines 83–98); on "Confirm", with `dry_run: false, only_failed, only_new, run_on_latest_version, note` (`ClearRunDialog.tsx` lines 177–186). The button is disabled when the dry run lists nothing (`disabled={affectedTasks.total_entries === 0}`).
- **The endpoint**: `POST /api/v2/dags/{dag_id}/dagRuns/{dag_run_id}/clear` (`api_fastapi/core_api/routes/public/__init__.py` line 56, `public_router` with prefix `/api/v2`; `routes/public/dag_run.py` line 125, prefix `/dags/{dag_id}/dagRuns`, and lines 304–348, the route `/{dag_run_id}/clear`). It answers 404 for an unknown run (`services/public/dag_run.py` lines 76–94).
- **The body** (`api_fastapi/core_api/datamodels/dag_run.py` lines 118–145, `BaseDAGRunClear`, `DAGRunClearBody`): `dry_run: bool = True`, `only_failed: bool = False`, `only_new: bool = False`, `run_on_latest_version: bool | None = None`, `note: str | None` (at most 1000 characters); `only_new` and `only_failed` exclude each other. The model forbids any other field (`api_fastapi/core_api/base.py` lines 40–49, `StrictBaseModel`, `extra="forbid"`). There is no `reset_dag_runs` and no `dag_run_id` in this body: those belong to the other endpoint, below.
- **What it returns**: with `dry_run` true, `{"task_instances": [...], "total_entries": n}` (`ClearTaskInstanceCollectionResponse`, `datamodels/task_instances.py` lines 139–147), each a `TaskInstanceResponse` with, among others, `task_id`, `map_index` (−1 for a task that is not mapped), `state`, `try_number`, `max_tries`, `start_date`, `end_date` (same file, lines 51–90); with `dry_run` false, the run (`DAGRunResponse`, `datamodels/dag_run.py` from line 162: `dag_run_id`, `state`, `start_date`, …).
- **What "only failed" selects**: the dry run takes the run's task instances in state `failed` or `upstream_failed` (`services/public/dag_run.py` lines 127–130); the clear itself calls `dag.clear(run_id=…, only_failed=…)` (lines 134–160), which selects the same two states (`serialization/definitions/dag.py` lines 1297–1298) and calls `clear_task_instances` with the run's new state `queued` (the default `dag_run_state`, lines 1238–1347).
- **What a clear does to the run** (`models/taskinstance.py`, `clear_task_instances` from line 357): each cleared task instance gets its retries again (`ti.max_tries = ti.try_number + task.retries`, line 418); the run's `clear_number` goes up (line 459); a finished run becomes `queued` (lines 472–473) and its `start_date` is set to None (line 495), so the scheduler starts it again and sets a new start.
- **The other endpoint**, `POST /api/v2/dags/{dag_id}/clearTaskInstances` (`routes/public/task_instances.py` lines 843–1003, body `ClearTaskInstancesBody` in `datamodels/task_instances.py` lines 205–252: `dry_run` default True, `only_failed` default True, `reset_dag_runs` default True, `dag_run_id`, `task_ids`, `include_upstream`, `include_downstream`, `include_past`, `include_future`, …), does the same for a run when given `dag_run_id`, but needs other rights (below) and has more options than this command needs.
- **The rights, FAB auth manager 3.9.0** (`providers/fab/src/airflow/providers/fab/auth_manager/fab_auth_manager.py`): the run's clear needs `PUT` on the DAG's runs (`requires_access_dag(method="PUT", access_entity=DagAccessEntity.RUN)`, `dag_run.py` line 308). FAB grants it with `can_edit` on `DAG Run:<dag_id>` or on `DAG Runs`, and `can_edit` on `DAG:<dag_id>` or on `DAGs` (lines 435–492, `is_authorized_dag`; lines 782–805, `_is_authorized_dag`; `PUT` is `can_edit`, `providers/fab/src/airflow/providers/fab/www/utils.py` lines 40–47). `clearTaskInstances` needs `PUT` on `TASK_INSTANCE` (`task_instances.py` line 854), which FAB maps to `DAG Runs` and `Task Instances` (lines 127–141), so it cannot be limited to one DAG's runs.
- **Order of runs after a clear**: `order_by=-start_date` becomes a plain `ORDER BY start_date DESC` (`api_fastapi/common/parameters.py` lines 625–630, no NULLS clause), and Airflow's database is PostgreSQL (upstream's `docker-compose.yml` line 24), which sorts NULL first in descending order. So a cleared run, queued with no start, comes first in `index_runs`, and `status` shows it as `queued` (checked by the e2e test, task 4.1).

## Assumptions (leans for @weber, before the build)

Examples use tonight's run as R5, of harvest run H5; H6 is the next night's harvest run and R6 its indexing run. "This endpoint's runs" are the indexing runs `status` keeps.

### A1. Scope: the indexing DAG, this endpoint's runs

`retry` looks only at runs of `warehouse_transform_index` whose `harvest_run_id` is a harvest run of the crawler's endpoint, as `status` does. Reason: that is the case asked; the DAG belongs to the warehouse and indexes every endpoint it harvests, and another endpoint's failures are not ours to retry. The harvest DAG's failures are out of scope: `status` reads a failed harvest from the warehouse's table, and the next harvest starts where the last closed one ended (chain-trace, "A failed harvest"), so nothing is lost there. Retrying a harvest is a next step if a case asks for it. The harvest DAG's run that started a failed indexing run stays failed in Airflow after a retry; nothing of ours reads it.

### A2. Which run: the indexing run of the newest harvest run that has one

Take the newest harvest run of this endpoint (by its window's end) that has an indexing run. If one of its indexing runs succeeded or is queued or running, there is nothing to retry. Otherwise retry its newest failed indexing run. Examples:

| Runs (newest harvest first) | `retry` | Exit |
|---|---|---|
| H5: R5 failed (tonight) | lists R5's failed task instances; `--yes` clears them | 1; with `--yes` 0 |
| H6: R6 success; H5: R5 failed | leaves R5 alone and says why | 1 |
| H6: R6 queued or running; H5: R5 failed | the same: R5 would run after R6 | 1 |
| H5: R5 failed, then R5′ success (a manual re-run of H5) | nothing to retry | 0 |
| H6 closed, no indexing run yet; H5: R5 failed | retries R5 (R6, when it comes, runs after it) | as the first row |
| R5 retried, failed again | retries R5 again (the same run; Airflow counts the tries) | as the first row |
| no indexing run of this endpoint | nothing to retry, as `status`'s `missing` line | 0 |

Reason for leaving R5 alone once a later harvest's indexing has started: the warehouse writes a harvest event's version without comparing datestamps. The records row is an upsert that overwrites `raw_metadata`, `datacite_json` and `datestamp` (`src/transform/transform_core.py` lines 277–312 of metadata-warehouse at the submodule's commit `0b461ce`). The document is indexed by its URL with `_op_type: index` (`src/utils/embedding_utils.py` line 241). So R5's failed batches, run after R6, would put H5's versions over H6's for every record changed in both. The index would hold old versions, and T would still move forward. Against: T stays stuck until someone acts, and the realistic case is exactly this, R5 not retried before the next night. The safe way out (a check that no record of R5's failed batches has an event in a later harvest run, or re-running R6 after R5) is a next step for @weber to choose. It is left out until a run like this is seen.

### A3. A run still queued or running is left alone

When the newest harvest run's indexing run is queued or running, `retry` clears nothing, even if some of its batches have failed already. It says that the run has not ended. Reason: its failed batches are cleared when the run has failed, so there is no race with the scheduler. The command then works on what `status` shows, the run's state.

### A4. What "failed" covers: Airflow's own choice

The task instances listed and cleared are those Airflow selects with `only_failed`: states `failed` and `upstream_failed`, the page's "Clear only failed tasks" (checked, above). The list comes from Airflow's dry run of the same call, not from a filter of ours, so that what `retry` lists is what `--yes` clears. For tonight's run that is the failed `run_transform_batch` [183] and the downstream `summarize_transform` (upstream_failed). A failed run whose dry run lists nothing (for example a run marked failed by hand) is reported and not cleared, like the page's disabled button.

### A5. The call: the run's clear, as the page makes it

Without `--yes`: `POST /api/v2/dags/warehouse_transform_index/dagRuns/{run}/clear` with `{"dry_run": true, "only_failed": true}`. With `--yes`: that dry run first (for the list), then the same call with `{"dry_run": false, "only_failed": true}`. No `note`, no `run_on_latest_version`. Without it, Airflow falls back to the DAG's `rerun_with_latest_version`, then the configuration, then False, so the run is re-run on its own DAG version, as on the page without the box ticked. The token comes from `/auth/token`, as for `status`. Reason: it is the page's call (no new inventions). Its right can be limited to one DAG's runs, unlike `clearTaskInstances`. Its body has exactly the two fields needed. The dry run changes no run and no task. But Airflow records the request in its audit log, as it does when the page opens the dialog (`Depends(action_logging())`, `dag_run.py` line 309).

### A6. Output: what is retried on stdout, the verdict on stderr

stdout: the run's line in the form of `status`'s indexing line, with the Airflow run id appended (`run manual__…`). After it, when Airflow lists task instances, one line each: task id with the map index in brackets when it is mapped, the state, and the number of tries when there were any. stderr: one line with the verdict and the next command (`2 task instances would be cleared; to clear them: modama-chain retry --yes`, `cleared 2 task instances; the run is queued again; modama-chain status follows it`, `nothing to retry`, the reason a run is left alone). Errors start with `modama-chain:`, as now. With `--yes`, the clear is made before anything is written to stdout, so that a closed pipe (`retry --yes | head -1`, status 0 by the conventions) cannot skip it. Reason: the command-line conventions (data on stdout, diagnostics on stderr, both visible in a terminal without redirection). Example (illustrative; the shape, not recorded output):

```
$ modama-chain retry
indexing  failed   started 2026-11-14T01:46:33Z  ended 2026-11-14T04:02:10Z  harvest run 5b1f…  run manual__2026-11-14T01:46:32…
  run_transform_batch[183]  failed           3 tries
  summarize_transform       upstream_failed
2 task instances would be cleared; to clear them: modama-chain retry --yes
$ modama-chain retry --yes
(the same three lines)
cleared 2 task instances; the run is queued again; modama-chain status follows it
```

### A7. Exit statuses: whether a failed run is left uncleared

0: nothing to retry (no failed run of the newest harvest run with an indexing run, or its run still queued or running), or `--yes` cleared it. 1: a failed run is left as it was. That is the case without `--yes` when there is something to clear, when the run is left alone (A2), or when Airflow would clear nothing (A4). 2: Airflow or the warehouse database cannot be reached, or Airflow refuses the account (HTTP 401 or 403; stderr names the right that is missing, edit on the DAG `warehouse_transform_index` and its runs). A closed pipe gives 0 and Ctrl-C 130, as for the other subcommands. Reason: `trace` uses the same pattern (1 for "something is wrong", 2 for a store that cannot be reached). A script or the e2e test tells "something to retry" from "nothing" without reading the text. Against: some find a dry run that exits 1 unusual. `terraform plan -detailed-exitcode` does the same with 2.

### A8. Credentials: the same variables, one more role for the same account

`MODAMA_CHAIN_AIRFLOW`, `MODAMA_CHAIN_AIRFLOW_USER`, `MODAMA_CHAIN_AIRFLOW_PASSWORD`, read by `cli.stores_from_env` as now; no new variable. In the search stack, `init-airflow.sh` creates the role `index-retry`, in the pattern of `harvest-trigger`: `can_read` and `can_edit` on `DAG:warehouse_transform_index` and on `DAG Run:warehouse_transform_index`. It gives that role to the account `chain` in addition to Viewer, also to an existing account (staging's), without failing when the account has it already. With that role the account can clear, mark, pause and unpause that one DAG and its runs. It cannot start runs (no `can_create`) or touch another DAG. The service `browse` keeps the account blanked. Reason: the brief's "credentials and URL exactly as the existing Airflow calls get them"; one account, one secret. `status` and `trace` still need only the Viewer role. Against, and the alternative: requirements-pipeline 2.4 says "a Viewer for status and trace". After this change, the account those commands run with may change the indexing DAG, and the e2e test's "Read-only accounts suffice" no longer shows that a Viewer alone suffices for Airflow. A second account with its own variables (`MODAMA_CHAIN_AIRFLOW_RETRY_USER`, `_PASSWORD`) would keep both, at the cost of a second secret file and account.

### A9. The status's phrase, only on a failed indexing line

`status`'s indexing line gets `; to retry: modama-chain retry` when the run it shows failed, and nothing otherwise. Reason: the person reads the command where the failure shows (hint-following, as `review`'s `--all lists them`). The phrase does not repeat A2's choice: `retry` explains it itself when it leaves a run alone.

### A10. Tests: a fake Airflow for the rules, the real one in the e2e test

Unit tests (`python/search-chain/tests/`): the choice of the run (A2, A3) on canned harvest runs and indexing runs, one test per row of the table, as `test_rules.py` tests T. The Airflow calls against a fake Airflow server, a standard-library HTTP server in a thread that records the requests: paths, the bodies exactly as in A5, no second call without `--yes`, no clear when the dry run lists nothing, 403 to exit 2. The output and exit statuses of the command with the fake and canned harvest runs. The e2e test (`prototypes/search-stack/test_e2e.py`, real Airflow 3.3.2, real clients, the commands typed as the README shows them) adds a failed indexing run, before the failed harvest, which stays last:

1. Set `index.blocks.write` on the index and run an incremental harvest with a changed file. Its indexing run fails, as on staging, when OpenSearch refuses the batch's writes (about two minutes: two retries one minute apart).
2. Check `status`'s phrase, and `modama-chain retry`: exit 1, and the listed task instances equal Airflow's `failed` and `upstream_failed` ones of that run, read separately.
3. Run `retry` with the crawler's account (role `harvest-trigger`, edit on the harvest DAG only): exit 2, and stderr names the right.
4. Remove the block and run `modama-chain retry --yes`: exit 0, and `status` shows the run `queued` or `running`. The run then succeeds, T moves past the harvest, and a second `retry` says `nothing to retry` with exit 0.

The block is removed in a `finally`. Step 1 is smoke-tested on its own first (one scenario end to end): that a write block makes `run_transform_batch` fail.

## Not now

The next steps named in the proposal's "Out of scope". `-y`, a prompt that asks for confirmation, a choice of the run by id. A JSON output.
