## ADDED Requirements

### Requirement: The status names the retry on a failed indexing line
When the indexing run `modama-chain status` shows has failed, its indexing line SHALL end with `; to retry: modama-chain retry`; on any other indexing line the phrase SHALL NOT appear (change `chain-retry`, design A9).

#### Scenario: A failed indexing run
- **WHEN** the newest indexing run of the endpoint's harvests failed
- **THEN** the status's indexing line shows `failed` with its times and harvest run, and ends with `; to retry: modama-chain retry`

#### Scenario: A successful indexing run
- **WHEN** the newest indexing run of the endpoint's harvests succeeded
- **THEN** the status's indexing line does not name `modama-chain retry`

## MODIFIED Requirements

### Requirement: The chain tool only reads
`modama-chain` SHALL NOT write to the data tree, the crawler's database, the warehouse's database, the index, or Airflow, and SHALL NOT trigger anything, with one exception: `modama-chain retry --yes` clears the failed task instances of one indexing run in Airflow (capability `chain-retry`). It SHALL take every address and credential from its environment, not from its code.

#### Scenario: Read-only accounts suffice
- **WHEN** the chain tool runs with a read-only warehouse database account and an Airflow account in the Viewer role
- **THEN** `trace` and `status` produce their full output

#### Scenario: Only retry --yes changes Airflow
- **WHEN** `trace`, `status`, `review` and `retry` without `--yes` have run against a failed indexing run
- **THEN** no run or task instance in Airflow has changed state
