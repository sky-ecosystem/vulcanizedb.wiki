### What is Vulcanize DB?

Vulcanize DB is a set of tools that make it easier for developers to write application-specific indexes and caches for
distributed apps built on the Ethereum blockchain. Data structures and data encodings that enable Ethereum to be a
trustless, distributed virtual machine complicate accessibility and usability of that data for dApp developers. It provides an efficient way to get historical data from the chain by allowing users to extract, transform, persist, and 
ultimately expose it via a graphQL API.


 _[Update this intro ](https://github.com/makerdao/vulcanizedb/blob/prod/README.md)_
	

### How can I run vulcanizedb?
* Local machine
* Local machine in docker
* Remote machine
* Remote machine in docker

[update docker compose story vdb-1453](https://makerdao.atlassian.net/browse/VDB-1453?atlOrigin=eyJpIjoiNzRmN2MwMTZjMDc0NDU1OGE5NzUzMzg2MDQ3NTk2YWEiLCJwIjoiaiJ9)

 Install steps, requirements, dependencies
	
 _[existing install steps](https://github.com/makerdao/vulcanizedb/blob/prod/README.md)_

### What type of hardware do I need to run vulcanizedb? 
* Insert recommended machine resources required

### What type of Ethereum Node do I need to run vulcanizedb?
- [See existing node specs doc.](https://github.com/makerdao/vulcanizedb/blob/prod/documentation/node-specs.md)
- [Geth Nodes currently syncing Maker Data API](https://www.notion.so/Geth-nodes-531e8ab96c31416da0653498bb0a3c07).

### What do each of the subcommands do? 
* Add descriptions of each of the commands like `backfillEvents`, `backfillStorage`, `extractDiffs`, `compose`, `execute`, `headerSync`, and `resetHeaderCheckCount`?

[existing doc about syncing](https://github.com/makerdao/vulcanizedb/blob/prod/documentation/data-syncing.md)
 
### What is a transformer? 
 * Describe the two types of transformers and how they work with vulcanizedb. Explain how `headerSync` gets all block headers and `execute` gets all the relevant logs for events and transforms them as well as diffs? 

[existing doc about custom transformers](https://github.com/makerdao/vulcanizedb/blob/prod/documentation/custom-transformers.md)

### How do I create an event transformer?
 * Backfilling data on the new transformer

_[existing event transformer docs](https://github.com/makerdao/vulcanizedb/blob/prod/libraries/shared/factories/event/README.md)_ 

 [vdb-1367](https://makerdao.atlassian.net/browse/VDB-1367?atlOrigin=eyJpIjoiNGJkZmEzM2ZlY2Y5NDI1Nzg2NTZhOTI0NmU2YzZlZGQiLCJwIjoiaiJ9)

### How do I create a storage transformer?
 
 _[existing storage transformer docs](https://github.com/makerdao/vulcanizedb/blob/prod/libraries/shared/factories/storage/README.md)_
 
 _Good backround details in this story [vdb-1366](https://makerdao.atlassian.net/browse/VDB-1366?atlOrigin=eyJpIjoiMjJmNzNkNjljMGUwNGJiN2I4ZTYxODgyZGU5MWRlN2YiLCJwIjoiaiJ9)_

### How can I get the data via Postgraphile?

_[existing Postgraphile docs](https://github.com/makerdao/vulcanizedb/blob/prod/documentation/contributing.md)_

_Update existing postgraphile docs [vdb-1651](https://makerdao.atlassian.net/browse/VDB-1651?atlOrigin=eyJpIjoiN2JhZmM0N2EyODRiNDA4ZGFiOTVlZGVlMGFlNmQ0ZGIiLCJwIjoiaiJ9)_

* Explain how to write queries/component tests [vdb-1670](https://makerdao.atlassian.net/browse/VDB-1670?atlOrigin=eyJpIjoiMDQwNTI2ZTE0MTg1NDEwMWI4ZjEyNDA2MDJlZjBjYTEiLCJwIjoiaiJ9)

_Nice to have_ 

Examples of queries [vdb-1541](https://makerdao.atlassian.net/browse/VDB-1541?atlOrigin=eyJpIjoiMzhlYTczZWFkMWMwNDdmM2I3ZmNmMGY5MDc2OThhYTciLCJwIjoiaiJ9)
 
Example app using Postgraphile [vdb-1652](https://makerdao.atlassian.net/browse/VDB-1652?atlOrigin=eyJpIjoiOTM1NTA5N2ViNWExNGU1MGFlZWE4NDcxYWY5ZmQ2NGIiLCJwIjoiaiJ9)

### How can I contribute to the project?
* [existing contribution docs](https://github.com/makerdao/vulcanizedb/blob/prod/documentation/contributing.md)