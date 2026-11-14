## Purpose

Retrying the crawler endpoint's failed indexing run from the command line, as Airflow's page does with "Clear only failed tasks", so that an admin needs neither a tunnel nor Airflow's page to bring a failed night's records into the search (@weber, 362).

## ADDED Requirements

### Requirement: Retry takes the indexing run of the newest harvest run that has one
`modama-chain retry` SHALL consider the indexing runs `status` reads (those of the crawler endpoint's harvest runs) and SHALL take the newest harvest run that has an indexing run. If none of that harvest run's indexing runs succeeded or is queued or running, it SHALL work on its newest failed one; otherwise there is nothing to retry (design A1 to A3).

#### Scenario: Tonight's failed run
- **WHEN** the newest harvest run with an indexing run is H5 and its only indexing run R5 failed
- **THEN** `modama-chain retry` works on R5

#### Scenario: A run of the harvest run succeeded
- **WHEN** H5's indexing run R5 failed and a later indexing run of H5 succeeded
- **THEN** stderr says `nothing to retry` and the exit status is 0

#### Scenario: The run has not ended
- **WHEN** H5's indexing run R5 is queued or running, some of its batches failed already
- **THEN** nothing is cleared, stderr says that the run has not ended, and the exit status is 0

#### Scenario: A harvest run without an indexing run yet
- **WHEN** H6 closed and has no indexing run yet, and H5's indexing run R5 failed
- **THEN** `modama-chain retry` works on R5

#### Scenario: No indexing run
- **WHEN** no indexing run belongs to the endpoint's harvest runs
- **THEN** stdout has the line `indexing  missing  no indexing run of this endpoint's harvests` as in `status`, stderr says `nothing to retry`, and the exit status is 0

### Requirement: A failed run is left alone once a later harvest's indexing has started
`modama-chain retry` SHALL NOT clear a failed indexing run when an indexing run of a later harvest run of the endpoint has started or is queued, since the warehouse would then write the older harvest's versions over newer ones; it SHALL say so on stderr and name the later run (design A2).

#### Scenario: The next night's run succeeded
- **WHEN** H5's indexing run R5 failed and H6's indexing run R6 succeeded
- **THEN** stdout shows R6's and R5's lines, nothing is cleared, even with `--yes`, stderr says why R5 is left alone, and the exit status is 1

#### Scenario: The next night's run is queued
- **WHEN** H5's indexing run R5 failed and H6's indexing run R6 is queued
- **THEN** nothing is cleared, even with `--yes`, and the exit status is 1

### Requirement: Retry lists what Airflow would clear
`modama-chain retry` SHALL print on stdout the run's line, in the form of `status`'s indexing line with the Airflow run id, and one line per task instance that Airflow's clear of that run with only failed tasks would take (states `failed` and `upstream_failed`): task id, map index of a mapped task, state, tries. Without `--yes` it SHALL change no run and no task instance (design A4 to A6).

#### Scenario: A failed batch
- **WHEN** R5's `run_transform_batch` with map index 183 failed after three tries and `summarize_transform` is `upstream_failed`, and `modama-chain retry` runs
- **THEN** stdout has R5's line and the lines `run_transform_batch[183]  failed  3 tries` and `summarize_transform  upstream_failed`, stderr says `2 task instances would be cleared; to clear them: modama-chain retry --yes`, nothing in Airflow changes state, and the exit status is 1

#### Scenario: The list is Airflow's
- **WHEN** an indexing run failed with task instances in the states `failed`, `upstream_failed`, `success` and `skipped`
- **THEN** the listed task instances are exactly the run's `failed` and `upstream_failed` ones, as Airflow's API lists them

#### Scenario: A failed run with nothing to clear
- **WHEN** R5 failed but none of its task instances is `failed` or `upstream_failed`
- **THEN** stderr says that Airflow would clear nothing, nothing is cleared, even with `--yes`, and the exit status is 1

### Requirement: Retry with --yes clears the failed task instances
`modama-chain retry --yes` SHALL clear the listed task instances of the run through Airflow's REST API, as Airflow's page does with "Clear only failed tasks", so that Airflow queues the run again, and SHALL say on stderr how many it cleared (design A5).

#### Scenario: Clearing tonight's run
- **WHEN** R5 failed with a failed batch and `modama-chain retry --yes` runs
- **THEN** the batch and the task instances downstream of it are no longer `failed` or `upstream_failed`, R5 is `queued` or `running`, `modama-chain status` shows it so, stderr says `cleared 2 task instances; the run is queued again; modama-chain status follows it`, and the exit status is 0

#### Scenario: Retrying again
- **WHEN** R5 was cleared and is running, and `modama-chain retry --yes` runs again
- **THEN** nothing is cleared and the exit status is 0

### Requirement: Retry's exit status says whether a failed run is left
`modama-chain retry` SHALL exit with status 0 when no failed run is left to retry or `--yes` cleared it, with 1 when a failed run is left as it was, and with 2 when Airflow or the warehouse database cannot be reached or Airflow refuses the account, naming on stderr the store, or the right that is missing (design A7).

#### Scenario: An account without the right
- **WHEN** `modama-chain retry` runs with an Airflow account that may not edit the indexing DAG's runs
- **THEN** stderr names the right that is missing (edit on the DAG `warehouse_transform_index` and its runs) and the exit status is 2

#### Scenario: Airflow unreachable
- **WHEN** `MODAMA_CHAIN_AIRFLOW` points at an address where nothing answers
- **THEN** stderr names Airflow as unreachable and the exit status is 2

#### Scenario: A closed pipe
- **WHEN** the output of `modama-chain retry --yes` for tonight's failed run is piped into `head -1`
- **THEN** the run is cleared all the same, and the command ends with status 0 and without a traceback
