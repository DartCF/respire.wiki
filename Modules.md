A RESPIRE module is a **standalone REST API** with a standard specification expected by the RESPIRE core.

Modules extend the functionality of the RESPIRE core by providing access to new types or treatments of data.

A module consists of:

### Data and Metadata

The goal of a module is to give end users (researchers) access to data. The module developer will source data from one of the many publicly available repositories and may, if necessary, process that data for consumption. They will also retrieve metadata that describes that data as well as the studies the data originates from.

Required Data

* Study Metadata: This is information about the studies where the data was collected, such as the institution where the study was conducted, the number of samples associated with the study, the type of data collected in the study, the organism the data originated from, etc. **RESPIRE core searches are conducted against study metadata**.
* Data: The actual data from the collected samples.

### Module API

Its purpose is to:

1. Configure the inputs that are available for the module on the RESPIRE front end
2. Accept and process search terms from the user
3. Return search results to the front end
4. Accept a list of study IDs to download and return a ZIP file of data and metadata

We encourage module developers to consider the use of containers, such as Docker, for developing Module APIs. However, the details of the the API's construction are unimportant so long as it exposes the correct structure to the RESPIRE Core.

![RESPIRE System V2](https://github.com/DartCF/respire/assets/33400922/1649f6d5-6014-44a8-b2ed-6fee4699ae67)
