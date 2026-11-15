# Proposal

## Why

The search shows datasets that are gone. On staging (2026-11-15) the OpenSearch index `test_datacite` holds 1,452,360 documents while the crawler publishes 1,313,385 records: about 139,000 stale entries, mostly a deleted benchmark tree and the `._*` AppleDouble files excluded since 2026-11-14 (decision log, 382). The crawler deletes the records of datasets that disappeared but publishes no deletions (`deletedRecord` is `no`), and the harvester would drop them anyway (`BACKLOG.md`, "Deletions never detected"), so the warehouse and the index keep them for good.

This is decided, not reopened here: deletions don't work end to end, "until they do, our own purge stands in" (`design/requirements-pipeline.md` 2.2); the purge may delete warehouse rows and index documents with an account of its own and never gets write access to the data tree (2.3, 2.11; @weber, 2026-11-04: "Purge rights are OK, as long as it can't damage the file system data. Search index etc can always be recreated from the files if needed."); a re-index is too expensive (2.5); `BACKLOG.md`, "Purge of stale entries" (handover 4): the warehouse records and index documents of datasets the crawler no longer publishes, as the trace flags them `STALE`. Not urgent: @weber chose the purge as the fix for staging on 2026-11-15 ("Right now everything is healthy, and I don't think an odd stale entry will disrupt. Then we solve it properly").

Serves requirements-pipeline 2.2, 2.3, 2.5 (stale entries purged; a comparison across stages "if it runs quickly enough and produces actionable, interpretable results", @weber, 2026-11-04), 2.11, and the backlog items "Purge of stale entries" and, for its listing, "Comparison across stages". The dry run's counts (records published, warehouse records and index documents of the endpoint, and how many are stale) are part of OP3 of the draft `design/requirements-operations.md` (item 387). They are not the whole of it: the number of datasets and a line in `status` stay with OP3.

## What Changes

- **New command `modama-chain purge`**: lists every entry the crawler no longer publishes, in the index and in the warehouse, one path per line on stdout, with counts on stderr. Without options it deletes nothing (the dry run). With `--delete N` it deletes them, if there are at most N (Q3), in batches of 1,000: first the index documents, then, in one warehouse transaction per batch, the warehouse records and their harvest events (Q2). It prints what it deleted in the same form as the dry run.
- **Stale** means: an index document or warehouse record of the crawler's endpoint whose URL the crawler's `records` table does not hold now, which is what its OAI-PMH server serves. That is the trace's `STALE`. A dataset that comes back later is published with a new datestamp and harvested again, so the warehouse creates it anew. Subtree crawls need nothing special: the crawler's table is always the whole published set.
- **It refuses to delete** while a crawl, a harvest or an indexing run is running, or when the crawler publishes nothing. Each batch checks again that the crawler does not publish its entries now, holding the crawler's store lock shared, so that a crawl cannot publish one of them during the batch. The dry run lists anyway and warns.
- **Its own warehouse account** `chain_purger` (select, and delete on `records` and `harvest_events`), created by `init-warehouse.sh` from a new secret file `purge.env`. OpenSearch has no accounts in the search stack yet (its README, "Networks and authentication"). The command runs as a one-off compose service `purge` with no data tree mounted (Q4): `docker compose run --rm purge`.
- **The chain tool's "only reads" rule** now has one exception, `purge --delete`; `trace`, `status`, `browse` and `review` still only read.
- **An end-to-end scenario**: a removed file disappears from the search after the purge, and a file that comes back after the purge reaches the search again.

Behaviour towards the user: an admin gets `modama-chain purge` (the service `purge`), a new secret file and warehouse role at setup, and a README section. After a purge, a searcher no longer gets hits for removed datasets. `trace` of a purged path shows every stage `missing` and exits 0 (before: `STALE` at harvest, warehouse, index and search, exit 1). A harvester sees no change: OAI-PMH stays as it is. `status` does not change.

Out of scope: tombstones (`deletedRecord`) in the crawler and the harvester fix (Q1: the next change); scheduling the purge (an admin runs it after looking at the dry run; nothing asks for a schedule); a status line counting stale entries; OpenSearch accounts; documents of other endpoints; anything in the data tree or the crawler's database.

## Questions for @weber

Each with an example and my lean; the specs, design and tasks follow the leans.

- **Q1 Purge, tombstones, or both?** @weber asked on 2026-11-15 whether supporting deleted records in the OAI-PMH server would be the organic way.
  - *(a) The purge alone, as briefed.* `docker compose run --rm purge` lists the 138,975, then `docker compose run --rm purge --delete 138975` deletes them in a few minutes (not measured). Every later deletion waits for the next purge someone runs.
  - *(b) Tombstones instead.* The crawler keeps a deleted record as a header with `status="deleted"` and a new datestamp (`deletedRecord` `persistent` or `transient`). The next incremental harvest takes it, and the warehouse deletes the record row and the index document (`transform_core.py`, the branch for `is_deleted`). That needs three changes, not two. (1) The crawler: a schema migration, `store.py` marks instead of deleting, the server renders tombstones, real-client tests. (2) The harvester: `record.header.deleted` instead of `getattr(record.header, "status", None)` (`harvester_oaipmh.py:157`; oaipmh-scythe 0.17.0's `Header` has `deleted`, no `status`), as a patch of ours, offered upstream. (3) The warehouse, found while writing this: the deletion branch selects `doi` from `records` (`transform_core.py:110`), a column that migration `0005_remove_doi` dropped in the v1.10.0 we run (`init-warehouse.sh` runs `alembic upgrade head`). So a tombstone would make its whole indexing batch fail (read in the code, not run). The 139,000 records deleted before tombstones existed are unknown to the crawler. There are three ways to clean them up: (b1) a one-time purge, which is this change anyway; (b2) tombstones made from the warehouse's records minus the crawler's, imported once into the crawler (that list is this change's dry run); (b3) a fresh harvest and index of 1.3 million records with embeddings, which 2.5 calls too expensive.
  - *(c) Both, in turn (lean).* This change brings the purge now: it cleans up the 139,000, and its dry run is the check. The next change, `deleted-records`, brings tombstones with the harvester and warehouse patches as the normal path (2.2's end state). Then `modama-chain purge` without `--delete` is the check that nothing is stale ("nothing stale", exit 0), and `--delete` goes (Q5).
  - *Strongest argument against (c):* the half that deletes is a tool with delete rights in two upstream stores, built for one cleanup. (b2) would reach the same end state through upstream's own deletion path, with no delete rights at all, and only the read-only listing would be built. I still lean to (c). The purge is small, it doesn't wait for two upstream patches and a rebuilt Airflow image, and (b2) still needs the listing plus a new way to put records into the crawler's database that it never saw.
- **Q2 Also delete the purged records' harvest events?** After a purge that leaves them, the trace of `/benchmark/b1/f0001.bin` (a made-up path) still shows `> harvest STALE` and exits 1: the latest harvest event of a record the crawler doesn't publish counts as holding it (`chain.py`, `harvest_stage`).
  - *(a) Delete them too (lean).* The trace then shows every stage `missing` and exits 0, the same as a deletion through tombstones would show (an event with `is_deleted` is `missing`). And re-running an old indexing run can no longer re-create the record. Against: a third upstream table, while 2.5 names only `records` and the index (2.3 says "purge stale rows" of the warehouse database). Its rows are the harvest history of datasets that are gone, and nothing of ours or of upstream's reads them for our endpoint.
  - *(b) Keep them, and change the trace* so that a harvest event without a warehouse record downstream is `missing`, with the detail `harvested in run …, not in the warehouse`. Against: it changes a trace rule to hide the purge's leftovers.
- **Q3 How does the purge know the deletion is meant?**
  - *(a) `--delete`*, with no value: deletes whatever is stale at that moment.
  - *(b) `--delete N` (lean)*: deletes only if at most N entries are stale. Otherwise it changes nothing, says `139,212 stale, more than the 138,975 given; look at the list again` and exits 2. The dry run's last line names the option with its count. This is the safety exception of the standing rules: a tree that is half mounted when the crawl runs makes the crawler publish a fraction of its records, and a plain `--delete` would then empty the index, which takes days to rebuild (2.6).
  - *(c) A fixed limit*, for example refusing above 20 % of the index. Against: a number the operator maintains (2.4, "The operator stays in control").
- **Q4 Where does it run?**
  - *(a) A one-off service `purge` (lean)*: `docker compose run --rm purge --delete 138975`. The image is the crawler's (it has `modama-chain`), with the secret files `chain.env` and `purge.env` and no data tree, so no write to the files is possible in that container whatever the code does (2.3). The delete account is in no long-running container.
  - *(b) In the crawler container*: `docker compose exec crawler modama-chain purge`, with `purge.env` added to `crawler`. One service fewer. But the account would sit in the container that serves OAI-PMH, which mounts the tree (writable in the test deployment, for the e2e test).
- **Q5 Once tombstones work, what happens to `--delete`?**
  - *(a) Remove it and the role (lean)*, once the dry run has said "nothing stale" after a week of nightly crawls with tombstones. The purge becomes the check, read-only like the rest of `modama-chain`.
  - *(b) Keep it* for whatever tombstones miss (an indexing run re-run by hand, a failed indexing batch). Nobody has hit those yet.

## Capabilities

### New Capabilities

- `chain-purge`: listing and deleting the index documents and warehouse records (and harvest events) of datasets the crawler no longer publishes; the dry run, the confirmation by count, the refusals, the order and batches of the deletion, its own account, and what the trace shows afterwards.

### Modified Capabilities

- `chain-trace`: the requirement "The chain tool only reads" gets its one exception, `purge --delete`.

## Impact

- `python/search-chain/src/modama_chain/`: `purge.py` (new: the listing and the batches), `warehouse.py` (the warehouse's records and harvest events of an endpoint, their deletion, listing and deleting the index documents of an endpoint, and the runs of the harvest DAG), `cli.py` (the subcommand and `MODAMA_CHAIN_PURGE_DB`), `crawler.py` (the published URLs, the store lock shared); tests; README ("purge", "Configuration", "It only reads").
- `prototypes/search-stack/`: `init-warehouse.sh` (the role `chain_purger`), `docker-compose.yml` (the service `purge`; `purge.env` for `warehouse-init`), `testconf/secrets/purge.env` (throwaway), `test_e2e.py` (scenarios), README (accounts, the command).
- The crawler: nothing changes in its code. Its store lock is read as an interface, like its tables (search-chain README, "What it reads").
- No new dependency: OpenSearch over HTTP with `urllib`, like `warehouse.py` today.
- `BACKLOG.md`: "Purge of stale entries" points here; "Deleted records" gets the warehouse's `doi` bug next to the harvester's.
