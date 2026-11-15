# chain-purge Specification

## Purpose

Removing from the search what the crawler no longer publishes, until deletions work end to end: the index documents and warehouse records of datasets that are gone, listed first and deleted only when the admin confirms the count, without any access to the data tree.

## ADDED Requirements

### Requirement: Stale is what the crawler does not publish now
A path SHALL count as stale when an index document or a warehouse record of the crawler's endpoint has its URL, and the crawler publishes no record with that URL at that moment. A stale path is one stale entry, whether the index, the warehouse or both hold it. Documents and records of other endpoints SHALL never count.

#### Scenario: A removed file
- **WHEN** a file of the e2e tree is removed and the chain has crawled since
- **THEN** `modama-chain purge` lists the file's path with `index warehouse`, and lists no path the crawler publishes

#### Scenario: A file that came back before the purge
- **WHEN** a file is removed, crawled, put back with the same path and crawled again before the purge runs
- **THEN** the purge does not list it, whether or not the harvest has taken it again

#### Scenario: A subtree crawl
- **WHEN** a subtree crawl removed the record of a file under its path
- **THEN** the purge lists that file, and nothing else changes for paths outside the subtree

### Requirement: The purge lists before it deletes
Without `--delete`, `modama-chain purge` SHALL delete nothing. It SHALL print on stdout one line per stale path, sorted: the path (the URL where it maps to no path), then the stores that hold it (`index`, `warehouse`). On stderr: the records the crawler publishes; the index's documents, in all and of the endpoint; the endpoint's warehouse records; the stale ones of each; and the number of stale paths.

#### Scenario: A dry run
- **WHEN** the crawler publishes 12 records, the index holds 13 documents in all, and the index and the warehouse hold 13 each of the endpoint, one of them for a removed file
- **THEN** stdout has that file's line, stderr says `index 13 documents (13 in the whole index), 1 stale` and `warehouse 13 records, 1 stale`, then `1 stale path`, and its last line names the option that deletes it, `--delete 1`

#### Scenario: A path held by one store only
- **WHEN** the index holds a document for a removed file and the warehouse has no record for it
- **THEN** stdout has one line for the path, with `index` only, and it counts as one stale path

### Requirement: The dry run shows how the stale paths are spread
Below the counts, the purge SHALL print on stderr the stale paths as a share of the records the crawler publishes, and the folders two levels below the data root with the most stale paths (at most ten, each with its count), so that a crawl that lost part of the tree shows before anything is deleted (requirements-pipeline 2.11).

#### Scenario: A lost part of the tree shows
- **WHEN** the crawler no longer publishes the 5 records under `/adhoc/p1` and nothing else is stale
- **THEN** stderr says the stale paths are a share of the published records, and lists `/adhoc/p1  5` as the only folder

#### Scenario: Nothing stale
- **WHEN** the index and the warehouse hold only what the crawler publishes
- **THEN** stdout is empty, stderr says `nothing stale`, and the command exits with status 0

### Requirement: The purge's exit status says whether anything is stale
`modama-chain purge` SHALL exit with status 0 when nothing is stale after it ran, with 1 when stale entries are listed or left, with 2 when it refuses or a store cannot be reached (the reason on stderr), and with 130 on Ctrl-C.

#### Scenario: A dry run that finds stale entries
- **WHEN** the dry run lists one stale entry
- **THEN** it exits with status 1

### Requirement: Deleting needs the count
`--delete N` SHALL delete only when there are at most N stale paths, counted as the dry run counts its stdout lines. With more, it SHALL delete nothing, print the current count of stale paths, and exit with status 2.

#### Scenario: More stale paths than confirmed
- **WHEN** the dry run listed 1 path, another file is removed and crawled, and `modama-chain purge --delete 1` runs
- **THEN** nothing is deleted, stderr says `2 stale paths, more than the 1 given; look at the list again`, and the exit status is 2

### Requirement: The purge refuses to delete while the chain works
`--delete` SHALL refuse, with status 2 and the reason, while a crawl is running, while a harvest run of the endpoint is open, while a run of the harvest or the indexing DAG is queued or running, and when the crawler publishes no record. A dry run SHALL list anyway and say on stderr which of these holds.

#### Scenario: A crawl is running
- **WHEN** a crawl is running and `modama-chain purge --delete 1` runs
- **THEN** nothing is deleted and stderr says `a crawl is running (started …): run the purge after it`

#### Scenario: The crawler publishes nothing
- **WHEN** the crawler's records table is empty
- **THEN** `--delete` refuses and says so, whatever N is

### Requirement: An entry the crawler publishes again is not deleted
The purge SHALL check, for each batch at the moment it deletes it, that the crawler does not publish the batch's entries, and SHALL hold the crawler's store lock shared for that batch, so that no crawl stores records between the check and the deletion. When a crawl is storing records, the purge SHALL stop before the next batch, report what it deleted so far, and exit with status 1.

#### Scenario: A crawl stores records during the purge
- **WHEN** a crawl starts storing records while the purge deletes
- **THEN** the purge finishes its batch or does not start it, says `a crawl is storing records: deleted 3,000 of 138,975 stale paths; run the purge again after the crawl`, and exits with status 1

### Requirement: Deletion goes from the index to the warehouse, batch by batch
The purge SHALL delete in batches: first the batch's index documents, then, in one warehouse transaction, the batch's warehouse records and their harvest events. An interruption at any point SHALL leave every entry either deleted or listed again by the next run. It SHALL print each deleted entry on stdout as the dry run does, and its progress on stderr.

#### Scenario: Interrupted between the index and the warehouse
- **WHEN** the purge is killed after a batch's index documents are deleted and before its warehouse transaction commits
- **THEN** the next dry run lists those entries with `warehouse` only, and the search shows none of them

### Requirement: A purged entry leaves the whole chain
After the purge deleted an entry, the search SHALL not return it and the trace of its path SHALL show every stage `missing` and exit with status 0.

#### Scenario: A removed file disappears from the search
- **WHEN** a file of the e2e tree is removed, crawled, harvested and indexed, and `modama-chain purge --delete 1` runs
- **THEN** the index and the warehouse no longer hold it, the search API's hits for its path do not contain its URL, its trace exits with status 0, and the next dry run says `nothing stale`

### Requirement: A purged dataset that comes back reaches the search again
A dataset purged and then published again by the crawler SHALL be harvested and indexed like a new one.

#### Scenario: A file put back after the purge
- **WHEN** a purged file is put back at its path and the chain crawls, harvests and indexes
- **THEN** its trace shows every stage `ok` and exits with status 0

### Requirement: The purge deletes with an account of its own and cannot touch the data tree
The purge SHALL delete in the warehouse with its own account (`MODAMA_CHAIN_PURGE_DB`), which may read and delete only warehouse records and harvest events, and SHALL use no other credential for deleting; everything else it reads with the read-only accounts. It SHALL never print a password. In the search stack it SHALL run in a container that has no data tree.

#### Scenario: The delete account's rights
- **WHEN** the purge's warehouse account is checked
- **THEN** it may select from and delete from `records` and `harvest_events`, may not select from any other table, may not insert into or update any table, and the read-only account of `trace` still may not delete
