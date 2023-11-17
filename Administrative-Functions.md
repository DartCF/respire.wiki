RESPIRE Modules will require periodic maintenance on their underlying data and metadata. This can include administrative tasks such as:

* Adding data for new studies
* Adding metadata for new studies
* Updating existing data or metadata
* Registering a new module with an existing RESPIRE core instance

The `respireAdmin` R package is intended serve as an interface for these routine maintenance tasks. The package is [available on GitHub](https://github.com/DartCF/respireAdmin/tree/main).

**`respireAdmin` does not source data or metadata for you.** Data exists in a huge variety of locations and formats and human expertise is required to identify data of interest and collate it for consumption. 

What `respireAdmin` does instead is:

* Provide a simple interface for connecting to databases
* Provide basic data validation based on a specification provided by a module API
* Manage the administrator's relationship to the database based on the same specification. A user is not required to know what tables represent study data or metadata -- this is handled by configuration.