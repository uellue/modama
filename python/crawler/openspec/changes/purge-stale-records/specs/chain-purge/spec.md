# chain-purge Specification

## Purpose

Removing from the search what the crawler no longer publishes, until deletions work end to end: the index documents and warehouse records of datasets that are gone, listed first and deleted only when the admin confirms the count, without any access to the data tree.

## ADDED Requirements

### Requirement: Stale is what the crawler does not publish now
An entry SHALL count as stale when it is an index document or a warehouse record of the crawler's endpoint and its URL is not the URL of a record the crawler publishes at that moment. Documents and records of other endpoints SHALL never count.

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
Without `--delete`, `modama-chain purge` SHALL delete nothing. It SHALL print on stdout one line per stale entry, sorted by path: the path, then the stores that hold it (`index`, `warehouse`). On stderr it SHALL print how many records the crawler publishes, how many documents and records the index and the warehouse hold for the endpoint, and how many of those are stale.

#### Scenario: A dry run
- **WHEN** the crawler publishes 12 records, and the index and the warehouse hold 13 each, one of them for a removed file
- **THEN** stdout has that file's line, stderr says `index 13 documents of this endpoint, 1 stale` and `warehouse 13 records of this endpoint, 1 stale`, and its last line names the option that deletes it, `--delete 1`

#### Scenario: Nothing stale
- **WHEN** the index and the warehouse hold only what the crawler publishes
- **THEN** stdout is empty, stderr says `nothing stale`, and the command exits with status 0

### Requirement: The purge's exit status says whether anything is stale
`modama-chain purge` SHALL exit with status 0 when nothing is stale after it ran, with 1 when stale entries are listed or left, with 2 when it refuses or a store cannot be reached (the reason on stderr), and with 130 on Ctrl-C.

#### Scenario: A dry run that finds stale entries
- **WHEN** the dry run lists one stale entry
- **THEN** it exits with status 1

### Requirement: Deleting needs the count
`--delete N` SHALL delete the stale entries only when there are at most N. With more, it SHALL delete nothing, print the current count, and exit with status 2.

#### Scenario: More stale entries than confirmed
- **WHEN** the dry run listed 1 entry, another file is removed and crawled, and `modama-chain purge --delete 1` runs
- **THEN** nothing is deleted, stderr says `2 stale, more than the 1 given; look at the list again`, and the exit status is 2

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
- **THEN** the purge finishes its batch or does not start it, says `a crawl is storing records: deleted 3,000 of 138,975; run the purge again after the crawl`, and exits with status 1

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
The purge SHALL read and delete in the warehouse with its own account (`MODAMA_CHAIN_PURGE_DB`), which may delete only warehouse records and harvest events, and SHALL use no other credential for deleting. It SHALL never print a password. In the search stack it SHALL run in a container that has no data tree.

#### Scenario: The delete account's rights
- **WHEN** the purge's warehouse account is checked
- **THEN** it may delete from `records` and `harvest_events` and may not insert into or update any table, and the read-only account of `trace` still may not delete
