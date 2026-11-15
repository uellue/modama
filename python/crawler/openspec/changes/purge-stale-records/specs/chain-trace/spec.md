## MODIFIED Requirements

### Requirement: The chain tool only reads
`modama-chain` SHALL NOT write to the data tree, the crawler's database, the warehouse's database, the index, or Airflow, and SHALL NOT trigger anything, with one exception: `modama-chain purge --delete` deletes stale index documents, warehouse records and harvest events (capability `chain-purge`). It SHALL take every address and credential from its environment, not from its code.

#### Scenario: Read-only accounts suffice
- **WHEN** the chain tool runs with a read-only warehouse database account and an Airflow account in the Viewer role
- **THEN** `trace` and `status` produce their full output

#### Scenario: The dry run reads only
- **WHEN** `modama-chain purge` runs without `--delete` and without the purge's account
- **THEN** it produces its full listing with the read-only accounts
