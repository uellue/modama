# Tasks

Implementation starts after @weber's answers to Q1 to Q5 (proposal). The tasks follow the leans. With Q1 (b), only groups 1 and 2 (the listing) remain, and the deletion goes to the change `deleted-records`.

## 1. The account and the service (search stack)

- [ ] 1.1 Add `testconf/secrets/purge.env` (`MODAMA_CHAIN_PURGE_DB=host=postgres dbname=datasetdb user=chain_purger password=…`, throwaway) and the role in `init-warehouse.sh` (D6: `SELECT` and `DELETE` on `records` and `harvest_events`, nothing else, no `ALTER DEFAULT PRIVILEGES`). Give `warehouse-init` the file. Verify with the scenario "The delete account's rights" as an e2e test: `has_table_privilege` for SELECT, DELETE, INSERT and UPDATE on `records`, `harvest_events`, `harvest_runs` and `endpoints`, for `chain_purger` and `chain_reader`.
- [ ] 1.2 Add the service `purge` to `docker-compose.yml` (D7: profile `tools`, no volumes, `read_only`). Verify with `docker compose config` that it has no volume and that `docker compose up` does not start it, and with `docker compose run --rm purge --help`.
- [ ] 1.3 Search stack README: the account in "Secrets as files", the command beside `trace` and `status`. Verify by running the documented commands in the test deployment as written.

## 2. The listing (dry run)

- [ ] 2.1 `warehouse.py`: the endpoint's warehouse rows (`id`, `record_identifier`, `url`), the endpoint's index ids (scroll, `_source` off, term on `_harvest_url`), and the queued or running runs of both DAGs. `crawler.py`: the published URLs, and the store lock key repeated from the crawler, with a test that compares it with `modama_crawler.store.STORE_LOCK`, like the key rules' test. Verify with unit tests on canned answers (`test_warehouse.py`'s pattern).
- [ ] 2.2 `purge.py`: the stale paths by URL (D1, D2: index and warehouse read before the crawler; a URL without a path printed as it is), sorted, lines and counts (D8: per store, the whole index, the number of paths, the share, the ten folders), the warnings of D5, the exit status 0/1/2. `cli.py`: the subcommand, the dry run with the read-only accounts. Verify with unit tests of the rules ("Stale is what the crawler does not publish now", "The purge lists before it deletes", "A path held by one store only", "Nothing stale", "The dry run shows how the stale paths are spread", "The purge's exit status") and by measuring time and memory of the listing on a crawler database of the staging size (1.3 million records, built by the crawler's own `store` from a synthetic result) with `/usr/bin/time -v`. Write the numbers into design D1.
- [ ] 2.3 e2e: in `test_e2e.py` after `test_a_renamed_file`, the dry run lists the renamed file's old path with `index warehouse` and exits 1. It runs as the e2e tests run `modama-chain` (in the crawler container, with `chain.env`). Verify with `./runtest.sh e2e`.
- [ ] 2.4 search-chain README: the section "purge" (the dry run, the output, the exit status), and "What it reads" (the store lock, the index scroll). Verify that the README's commands run as written in the test deployment.

## 3. The deletion

- [ ] 3.1 `--delete N` (spec "Deleting needs the count"), the refusals (D5; spec "The purge refuses to delete while the chain works") and `MODAMA_CHAIN_PURGE_DB` (D6). Verify with unit tests of the refusal rules on canned runs, and of the count check.
- [ ] 3.2 The batches (D3): the recheck under the shared store lock, by the crawler's `identifier` rebuilt from each path, then compared by URL. The warehouse deletion goes over a connection of its own with `MODAMA_CHAIN_PURGE_DB`, not `chain.connect()`. Then the `_bulk` delete with its per-item check, the warehouse transaction, progress, the final `_refresh`. Verify with a test on a throwaway crawler database (pytest-postgresql, as `test_review.py`) that a batch whose entry the crawler publishes again keeps that entry. Also check that the store lock is not free to a writer while the batch holds it, and that the shared lock can be taken in a read-only transaction.
- [ ] 3.3 Interruption (D4; spec "Deletion goes from the index to the warehouse, batch by batch"): verify in the e2e stack by deleting one entry's index document by hand (as the `faults` fixture does) and running the dry run. It lists the entry with `warehouse` only, and `--delete 1` removes the row.
- [ ] 3.4 e2e (spec "A purged entry leaves the whole chain", "A purged dataset that comes back reaches the search again", "More stale paths than confirmed"): `--delete` with one less than the dry run's count refuses with status 2. `--delete` with the count deletes. The old path's trace exits 0 with every stage `missing`, the search's hits for it lack its URL, and a second dry run says `nothing stale`. Then a new file is written, crawled, removed, crawled, purged, put back and crawled: its trace is `ok` everywhere. All of this runs before `test_a_failed_harvest`, which must stay last. Verify with `./runtest.sh e2e` and give its time against the last run's (two more crawls with harvest, about 2 to 3 minutes expected).
- [ ] 3.5 Review by an agent that did not write the code (standing rule: code that changes data on its own), given the code, the specs and requirements-pipeline 2.3, 2.5 and 2.11. Verify its findings before acting on them.

## 4. Records

- [ ] 4.1 `BACKLOG.md`: "Purge of stale entries" points to this change. "Deleted records" and the upstream list get the warehouse's `doi` bug in the deletion branch (`transform_core.py:110`, column dropped by `0005_remove_doi`), state *found*, with a reproduction as a unit test against the migrated schema. A new entry next to "Networks and authentication" of the search stack: two gaps against requirements-pipeline 2.3 and 2.11 (delete rights only for the purge) that exist without the purge. Any container can delete from OpenSearch, which has no security, and `crawler-db` trusts every connection. Verify with `git diff`.
- [ ] 4.2 Decision log: the answers to Q1 to Q5, with @weber's words. Verify with `git diff design/architecture.md`.
- [ ] 4.3 `uvx pre-commit run --all-files` from the repository root after `git add` of new files, the search-chain suite, `./runtest.sh e2e`. Verify by giving each command's summary line and the number of skipped tests.

## Workflow follow-up

- On staging, after @weber's go: the dry run, a look at the counts and a sample together, `--delete <count>`, the dry run again, one trace (design, Migration Plan). Record it in `design/field-tests/`.
- Archive the change after review; then propose `deleted-records` (Q1 c).
