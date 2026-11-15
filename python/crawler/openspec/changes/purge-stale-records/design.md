# Design

## Context

See proposal.md, "Why". What the purge builds on, read in the code on 2026-11-15:

- **What the crawler publishes** is its `records` table, nothing else: `store()` (`store.py`) replaces it in one transaction under the store lock (exclusive for the writer, shared for every OAI-PMH request), so a reader never sees half a crawl. A record's `metadata->'title'->>0` is the dataset's path and `metadata->'identifier'->>0` its browse URL (`records.py`, `build`). A subtree crawl changes only the rows under its path (`scope`), so the table is always the whole published set.
- **The keys downstream** (`modama_chain/warehouse.py`, `crawler.py`): the warehouse's `records.record_identifier` is the OAI identifier after its last `:`, `records.id` is `<endpoint>::<record_identifier>`, `records.url` the browse URL (NOT NULL since upstream's migration `0005_remove_doi`). The index document's `_id` is the URL (`embedding_utils.preprocess_batch`), and its `_harvest_url` (a `keyword` in `config/opensearch_mapping.json`) names the endpoint.
- **Upstream deletes the same way, in the same order**: for a harvest event with `is_deleted`, `transform_core.transform_batch_impl` deletes the index document first (`ignore=404`), then the `records` row, in the batch's transaction. Its deduplication (`deduplication_core.py`) deletes `records` rows in batches of 500, each in its own transaction. Neither touches `harvest_events`.
- **A purged record comes back correctly**: the transform writes `records` with `INSERT … ON CONFLICT (endpoint_id, record_identifier) DO UPDATE` and the index with bulk `index` operations by `_id`, so a missing row or document is simply created. What gets a dataset harvested again is a new datestamp: the crawler deletes the record of a dataset that disappeared and inserts it with the store's current datestamp when it is found again (`store()`). The incremental harvest (`from` = the last closed run's `until`) then takes it.
- **The trace's `STALE`** (`chain.py`, `holding`): a stage that holds the item while the crawler's `records` has no row for it. For the harvest stage, the latest event of a closed run counts as holding (`harvest_stage`), which is why Q2 exists.
- **Accounts today** (`prototypes/search-stack/README.md`, `init-warehouse.sh`): `chain.env` carries the read-only warehouse role `chain_reader` and an Airflow Viewer, `crawler-db` trusts every connection, OpenSearch has no security. Upstream at v1.10.0 has no index on `harvest_events (endpoint_id, record_identifier)`, but it has one on `record_identifier` (`indexes.sql`), and one on `records(url)` (migration 0005).

## Goals / Non-Goals

**Goals:** the decisions below, each tied to a requirement of `specs/chain-purge/spec.md`.

**Non-Goals:** speed beyond "minutes for 139,000" (not measured; the listing reads 1.3 million crawler records, 1.45 million warehouse rows and as many index ids); deleting by anything but the crawler's published set (no age, no pattern); a record of past purges outside the output (an admin who wants one redirects stdout to a file).

## Decisions

### D1 Stale is compared by URL, against the crawler's table now

The published set is the set of URLs in the crawler's `records`. A warehouse row is stale when its `url` is not in it, an index document of our `_harvest_url` when its `_id` is not. One key for both stores is the key the search shows. A stale path is one URL, held by the index, the warehouse or both. It is one line on stdout, and the unit of every count `--delete N` is compared with (spec "Deleting needs the count"). Each line prints the path, rebuilt from the URL with the key rules the trace already has (`crawler.Keys`). A URL that does not start with the crawler's URL prefix, so that no path can be rebuilt from it, is printed as it is. *Alternatives:* comparing by `record_identifier` would need a second rule for the index side. Comparing against the files on disk instead of the crawler's table would make the purge a second crawler, and would need the tree mounted (2.3). *Cost:* a set of about 1.3 million URLs in memory, a few hundred MB, to be measured (task 2.2).

### D2 The listing reads both stores

The index side is what searchers see. A document can be there without its warehouse row: an interrupted purge leaves that state (D4), and upstream's deduplication deletes rows without their documents. So the listing scrolls the index, `_source` off and a term filter on `_harvest_url` (the scroll API, pages of 10,000), and reads the warehouse rows of the endpoint (`id`, `record_identifier`, `url`). It also prints the whole index's document count (`_count` without a filter) next to the endpoint's, so that documents with another `_harvest_url` or none, which the purge never touches, do not go unnoticed. On staging today the two should be equal: ours is the only active endpoint (`init-warehouse.sh`).

It reads the index and the warehouse first and the crawler's published set last. The other way round, a record published, harvested and indexed between the two reads would show up downstream but not in the published set it was compared with, and be listed as stale by mistake. The recheck (D3) would still keep it, but the list would be wrong. *Alternative:* the warehouse alone, which would miss documents without rows; that is the trace's `STALE` at the index, which the backlog item names.

### D3 Batches of 1,000, index first, then one warehouse transaction

Per batch:

1. In the crawler database, a read-only transaction takes the store lock shared (`pg_try_advisory_xact_lock_shared`, the call OAI-PMH requests make, `store.try_read_lock`). If the lock is not free, a crawl is storing records: stop (exit 1). Then it finds out which of the batch's URLs the crawler publishes now, and drops them from the batch. It does so by the crawler's unique column `identifier` (`0001_baseline`: `records` has no index on its URL, which is in `metadata`). It rebuilds each path's OAI identifier with the key rules (`Keys.identifier`), selects the rows `WHERE identifier = ANY(%s)`, and keeps an entry out of the batch when the row's `metadata->'identifier'->>0` is its URL. So the lookup is 1,000 index probes, not a scan of 1.3 million records while the lock is held. The transaction stays open until step 3 has committed, so no crawl can store records in between.
2. One `_bulk` request deletes the batch's documents. Each item must answer 200 or 404. Anything else stops the purge before the warehouse step, with the item's error on stderr.
3. In the warehouse, with the purge's account, one transaction: `DELETE FROM records WHERE endpoint_id = %s AND url = ANY(%s)`, then (Q2 a) `DELETE FROM harvest_events WHERE endpoint_id = %s AND record_identifier = ANY(%s)`, with the record identifiers of the deleted rows. For documents without a row, the identifier comes from the path by the key rules. Commit.
4. Release the crawler transaction; print the batch's lines on stdout and, every 10,000, a progress line on stderr (`deleted 10,000 of 138,975 stale paths`).

At the end, one `_refresh` of the index, so that a dry run straight after sees the result. 1,000 because upstream's own batches are of that order (500 in its deduplication). One `_bulk` body of 1,000 deletes is small, a transaction of 1,000 rows short, and the crawler's store lock is held shared for about a second per batch. A crawl that wants to store waits that long (it retries every second, `store._store_lock`). For 139,000 that is 139 batches.

*Why this order:* the other way round, a kill after the warehouse commit would leave documents without rows: still in the search, and found only from the index side. Index first leaves rows without documents. Those are invisible to searchers, and the next run lists them again (`warehouse` only). Upstream's own deletion uses the same order. *Why the lock and not a refusal alone:* the check at the start (D5) only sees what runs then. The recheck under the lock is what makes "an entry the crawler publishes again is not deleted" hold. A harvest or an indexing run that starts during the purge only writes records the crawler publishes, which the recheck excludes.

### D4 What an interruption leaves

Possible states after a kill (Ctrl-C, SIGTERM, a lost connection) at any point: before step 2 nothing changed. During or after step 2, some or all of the batch's documents are gone and its rows stay (the transaction is rolled back with the connection). After step 3 the batch is done. In every case the next run lists what is left. The trace of such an entry shows `SYNCED-WITHOUT-DOCUMENT` at the index (a synced row without a document), which the next purge removes. No signal handler is needed; Ctrl-C ends with status 130 and the count deleted so far, per the command-line conventions.

### D5 Refusals, read from what the stores record

`--delete` refuses (status 2) when:

- the latest crawl run is `running` by the trace's rule (`chain.crawl_state`: no end, updated within 120 s);
- a harvest run of the endpoint has status `open` (`warehouse.harvest_runs`);
- a run of `warehouse_harvest_and_index` or `warehouse_transform_index` is `queued` or `running` (Airflow's REST API, the Viewer account of `chain.env`; the harvest DAG waits for the indexing it triggers, `wait_for_completion=True`, but a queued harvest DAG run has opened no harvest run yet);
- the crawler's `records` is empty (also: no keys to rebuild paths with).

The purge does not take the crawl lock: a purge holding it would make the timer skip its night, as a subtree crawl does today (`BACKLOG.md`, "Subtree crawl"). A dry run checks the same things and prints them as warnings above the counts. It lists anyway, since it changes nothing and its exit status is the check (D8).

### D6 Two accounts, one command

The dry run uses the read-only accounts of `chain.env` (`MODAMA_CHAIN_WAREHOUSE_DB`), so the check runs anywhere `trace` runs, also as `docker compose exec crawler modama-chain purge`. `--delete` still reads with them: the endpoint, its harvest runs, the listing. It uses `MODAMA_CHAIN_PURGE_DB` only for the warehouse deletions of D3, step 3, and fails with status 2, naming the variable, when it is not set. That connection is opened for writing, not by `chain.connect()`, which makes every transaction read-only by design (the guard of `trace`, `status`, `browse` and `review` stays as it is). `init-warehouse.sh` creates the role from that connection string: `LOGIN`, `CONNECT`, `USAGE` on the schema, and `SELECT` and `DELETE` on `records` and `harvest_events` only (a `DELETE … WHERE` needs `SELECT` on the columns it filters by). No `INSERT`, no `UPDATE`, no `TRUNCATE`, no other table. Unlike `chain_reader`, no `ALTER DEFAULT PRIVILEGES`: a table upstream adds later gets no grant for the purge. Connection errors are printed as `Unreachable` prints them today: psycopg's message, which names host and database, not the password. The OpenSearch deletes go to `MODAMA_CHAIN_OPENSEARCH` without credentials. When the stack's OpenSearch gets security (its README, "Networks and authentication"), the purge gets a role with read and delete on the index, in `purge.env`.

### D7 A one-off compose service with no data tree (Q4 a)

```yaml
  purge:
    image: search-stack-crawler
    pull_policy: never
    profiles: [tools]          # not started by `up`; `docker compose run --rm purge` runs it
    entrypoint: [modama-chain, purge]
    read_only: true
    env_file:
      - ${MODAMA_SECRETS_DIR:?see README.md}/chain.env
      - ${MODAMA_SECRETS_DIR:?see README.md}/purge.env
    networks: [search]
```

No volumes: no data tree, no sssd. `warehouse-init` gets `purge.env` too, to create the role. On staging the secret file goes into the staging secrets folder outside the checkout, beside `chain.env`. In the test deployment it goes into `testconf/secrets/purge.env`, throwaway and committed like the others.

### D8 The output (spec "The purge lists before it deletes")

Illustrative, with made-up paths and folder counts, and staging's totals of 2026-11-15. The warehouse count is assumed equal to the index's (nobody has counted it yet), so every stale path here is in both stores, and the number of paths equals each store's stale count:

```
$ docker compose run --rm purge > stale.txt
crawler    1,313,385 records published
index      1,452,360 documents (1,452,360 in the whole index), 138,975 stale
warehouse  1,452,360 records, 138,975 stale
138,975 stale paths, 10.6 % of the records published; most under:
  /benchmark/tree-a   65,536
  /benchmark/tree-b   65,536
  /adhoc/p1            2,104
  …
dry run, nothing deleted; to delete these, run it again with --delete 138975
$ head -3 stale.txt
/adhoc/p1/session3/._image0001.tif	index warehouse
/benchmark/tree-a/d0000/f000000.bin	index warehouse
/benchmark/tree-a/d0000/f000001.bin	index warehouse
$ wc -l < stale.txt
138975
$ docker compose run --rm purge --delete 138975 > purged-2026-11-15.txt
deleted 10,000 of 138,975 stale paths
…
deleted 138,975 stale paths: 138,975 index documents, 138,975 warehouse records, 141,203 harvest events in 6 min 40 s
$ docker compose exec crawler modama-chain trace /benchmark/tree-a/d0000/f000000.bin; echo $?
…
  tree      missing
  crawler   missing                keys rebuilt from the path
  oai-pmh   missing
  harvest   missing
  warehouse missing
  index     missing
  search    missing                not among 10 hits, first …
0
```

The data lines go to stdout and the counts to stderr (command-line conventions), so a redirect keeps the list and the person still sees the counts. The tab before the stores lets `cut -f1` give the paths. N is the number of stdout lines, so `wc -l < stale.txt` gives it too. A path in one store only is one line, and the stores' own stale counts may then differ from N. The last line names the option with its count (Q3 b), so nobody has to work out the number. It names only the option, since the same tool runs as `docker compose run --rm purge` and as `modama-chain purge`.

The share and the folders (spec "The dry run shows how the stale paths are spread"; requirements-pipeline 2.11, the risk of stale and missing entries nobody notices) are the guard against a crawl that lost part of the tree before the dry run, which `--delete N` cannot catch (Risks). A whole project folder in the list, or a share far above the usual, says "look at the last crawl first". Folders two levels below the root, since that is where projects are (`/adhoc/testproject`, `/CONTEXT.md`, "Canonical path"). At most ten.

The dry run's exit status is the check: 0 for nothing stale. That is the stage comparison of 2.5 for the one difference the backlog asks about.

### D9 After the purge: what the person sees

`purge` itself: the deleted lines and the final count (D8). Then a dry run: `nothing stale`, exit 0. `trace` of a purged path: every stage `missing`, exit 0, with Q2 a. With Q2 b the harvest line would need the trace change instead. `status`: unchanged, since the purge does not change crawl, harvest or indexing runs, nor T, which covers inclusion only (2.5).

### D10 Once deletions work end to end

With tombstones in the crawler and the harvester and warehouse patches (proposal, Q1 c; the next change), a deleted dataset leaves the warehouse and the index through upstream's own path at the next harvest and indexing. The purge's dry run stays as the check: after a nightly crawl, harvest and indexing it should say `nothing stale`. Anything it lists is a finding about the deletion path. `--delete`, the role and `purge.env` go once the check has stayed at zero for a week of nightly runs (Q5 a). The trace needs no change: a tombstone's event has `is_deleted`, which the harvest stage already shows as `missing`.

## Risks / Trade-offs

- [A crawl sees only part of the tree (a half-mounted tree at crawl time)] → the crawler itself already deletes those records (`store()`), before the purge sees anything, and the next good crawl inserts them again with new datestamps. What the purge adds is a search outage for them until that crawl, its harvest and its indexing (with new embeddings) have run: hours, not a rebuild of everything. The guards: the share and the folders in every dry run (D8), which show such a crawl before anything is deleted; `--delete N`, which catches only a bad crawl between the dry run and the deletion (Q3 b); the refusal when the crawler publishes nothing.
- [A wrong purge deletes searchable entries] → only derived data (2.10): a re-crawl, harvest and indexing restores it. Records the crawler still publishes are never deleted (D3, the recheck). Their datestamps don't move, so restoring a wrongly purged entry needs a change to its record or a fresh harvest. The e2e scenario "a file put back" covers the path that does work.
- [An indexing run re-run by hand for an old harvest re-creates purged records] → with Q2 a their events are gone, so it cannot. With Q2 b the next purge removes them again.
- [Memory for the published set (D1)] → measured in task 2.2. If it is too much, compare sorted streams instead; nothing else in the design changes.
- [Holding the store lock shared delays a crawl's store by up to a second per batch] → accepted. The alternative, refusing for the whole purge, cannot see a crawl that starts during it.
- [Upstream changes its tables, the `_id` rule or the deletion order] → all in `warehouse.py` (D4 of the archived change `crawl-runs-and-chain-trace`: "everything this tool knows about upstream internals, in one place"). The e2e scenario fails on an upgrade that breaks them.
- [OpenSearch without security: any container could delete anyway; `crawler-db` trusts every connection] → no new risk; the purge adds no credential for either (D6). Both are gaps against 2.3 and 2.11 (delete rights only for the purge) that exist without the purge, recorded in the backlog (task 4.1).

## Migration Plan

1. Deploy: rebuild `search-stack-crawler` (it carries `modama-chain`), put `purge.env` into the secrets folder, `up` (so that `warehouse-init` creates the role).
2. On staging: `docker compose run --rm purge > stale.txt`, look at the counts and a sample of the list together with @weber, then `docker compose run --rm purge --delete <count>`, then the dry run again and one `trace`.
3. Rollback: none needed for the stores (deleted entries come back only by a new datestamp or a fresh harvest, see Risks). For the code: remove the service and the role (`DROP ROLE chain_purger` after `REASSIGN`/`DROP OWNED`, since it owns nothing).

## Open Questions

None that change the specs or tasks beyond Q1 to Q5 in the proposal. Item 364 of the open-items page (re-run deletions removing re-created records), named in the brief, is not in the repository (searched `design/`, `BACKLOG.md`, the decision log). The Risks entry on re-runs is written from the code alone.
