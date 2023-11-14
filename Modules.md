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

## Overview

A RESPIRE module is a **standalone REST API** with a standard specification expected by the RESPIRE core. Its purpose is to:

1. Configure the inputs that are available for the module on the RESPIRE front end
2. Accept and process search terms from the user
3. Return search results to the front end
4. Accept a list of study IDs to download and return a ZIP file of data and metadata

## Data requirements

Two types of data are required for a functional RESPIRE module:

1. Study Metadata: This information describes studies having one or more samples. This information is used by the front end to identify studies of interest to the researcher.
   * The only fields that are expected to be universally available are a study **title**, **description**, and **count of samples** available
2. Data: This is the information associated with the studies searchable through the front end. How this data is processed and stored is at the discretion of the module developer.

Additionally, **sample metadata** is strongly recommended but not required for the system to operate. This is information that describes the samples present in the data.

**The shape and contents of the data are at the discretion of the researcher and module developer**. The process of sourcing and ingesting data is a necessarily bespoke process. The role of the module API is to expose this unique data in a standard format for searching and consumption by researchers.

# Developing a new module API

A module API has four required endpoints

- [`/studies/searchMetadata`](Modules/Creating-a-new-module-API/studies) : Returns study results matching the search from the front end
- [`/data/download`](Modules/Creating-a-new-module-API/data) : Returns a FileResponse containing the selected studies
- [`/admin/inputs`](Modules/Creating-a-new-module-API/admin#admininputs-get) : Returns a list of JSON objects defining one or more inputs for the front end
- [`/admin/dataStructure`](Modules/Creating-a-new-module-API/admin#admindatastructure-get) : Returns a JSON object describing the module data structure. Required only to use the module with the `respireAdmin` R package

Additional end points, such as to provide lists of options for dropdown menus or other desired administrative functions, can be added as necessary and desired.

The `admin` path provides required administrative information about the RESPIRE module, including what inputs to draw in the user interface and the structure of the underlying data for use by the `respireAdmin` R package.

## /admin/inputs \[GET\]

**Purpose:** RESPIRE modules are intended to handle diverse types and structures of data. What metadata is available varies widely across data types, and as such _requiring_ a specific field to exist is counterproductive. `/admin/inputs` returns a list of **input specifications** for a module. These specifications define one or more **inputs** (e.g. dropdown menus, text search fields, checkboxes) that will be drawn by the user interface.

**Returns:**

A JSON object with one key, `inputs`. The value of inputs will be an array of JSON objects

{inputs: array\[obj\]}

#### Valid Inputs

An input definition is a JSON with 4 keys

```plaintext
{
  function: FUNCTION_NAME,
  searchField: FIELD_NAME,
  split_download: true/false
  args: {
    ARG_NAME: ARG_VALUE
    }
}
```

- function
  - Valid pre-defined input function, one of
    * checkboxInput,
    * textInput
    * selectInput
    * numberInput
- searchField
  - Corresponds to a field in the JSON object accepted by `/studies/searchMetadata`
  - The value of `searchField` will be extracted into a JSON object that will later be passed to the search endpoint
- split_download
  - A boolean `true`/`false`. If `true`, data will be downloaded separately for each selected value of the input. This is intended to prevent non-sensical combinations of data, such as combining data sourced from multiple profiling methods into a single compendium.
  - If multiple `true` split_download values are provided, downloads will be possible for all combinations of the marked inputs.
- args
  - Arguments specific to the function. Required args detailed below

#### Relationship between `/admin/inputs` and `/studies/searchMetadata`

The values provided in the `searchField` of each input will be extracted into a JSON object defining that will be passed to `/studies/searchMetadata` when a search is submitted. For example, given the following input collection:

```plaintext
inputs: [
  {
    function: checkboxInput,
    searchField: has_data,
    split_download: false,
    args: {
      label: "Data available?"
      }
  },
  {
    function: numberInput,
    searchField: "min_samples",
    split_download: false,
    args: {
      label: "Minimum available samples",
      defaultValue: 50
      }
  }]
```

The RESPIRE interface will pass the following JSON structure to `/studies/searchMetadata` (with values corresponding to the user selection)

```plaintext
{
 "has_data": true,
 "min_samples": 50
}
```

**How this object is used inside of `/studies/searchMetadata` is entirely at the discretion of the module developer**. The RESPIRE core takes standardized inputs and produces standardized outputs -- how those outputs are consumed is a bespoke process by necessity.

#### Input Functions

- checkboxInput
  - args
    - label: Text to display as the label
- textInput
  - args
    - label: Text to display as the label
    - placeholderText: Text to display as a placeholder
- selectInput
  - args
    - label: Text to display as the label
    - options: Optional list of values to choose from
    - source: An optional API endpoint to use to populate choices. If `source` is not null, anything specified in `options` will be overwritten
- numberInput
  - args
    - label: Text to display as the label
    - defaultValue: Initial value for the input

## /admin/dataStructure \[GET\]

**Purpose:** This endpoint describes the database structure of the study metadata, data, and optional sample metadata. This endpoint is used by the `respireAdmin` R package.

**Returns:**

JSON

```plaintext
    {
            'study_metadata_table': {
                'db_schema': '',
                'table': '',
                'fields': [{FIELD_NAME: FIELD_TYPE}]
            },
            'sample_metadata_table': {
                'db_schema': '',
                'table': '',
                'fields': [{FIELD_NAME: FIELD_TYPE}]
            },
                        
            'data_table': {
                'db_schema': '',
                'table': '',
                'fields': [{FIELD_NAME: FIELD_TYPE}]
            },
            'shared_key': SHARED_ID
        }
```

The `sample_metadata_table` key is optional. All other keys are required.

#### study_metadata_table

The specification of the database table containing study metadata

- db_schema: The database schema containing the table
- table: The name of the table
- fields: A list of field names and field types
  - Field types must be one of:
    - integer
    - numeric
    - character
    - boolean

#### sample_metadata_table

The specification of the database table containing sample metadata

- db_schema: The database schema containing the table
- table: The name of the table
- fields: A list of field names and field types
  - Field types must be one of:
    - integer
    - numeric
    - character
    - boolean

#### data_table

The specification of the database table containing the data for the studies

- db_schema: The database schema containing the table
- table: The name of the table
- fields: A list of field names and field types
  - Field types must be one of:
    - integer
    - numeric
    - character
    - boolean

#### shared_key

The study metadata table and the data table should share a key that can be used to identify the data for a study. `shared_key` should be the name of that column.

### /data/download \[POST\]

**Purpose:** Download data and metadata matching selected studies in a .ZIP file. The exact structure of the data and contents of the ZIP are at the discretion of the researcher and module developer.

**Accepts:**

List of unique ID values

**Returns:**

A ZIP file

```plaintext
headers = {'Content-Disposition': 'attachment; filename="YOURFILENAMEHERE.zip"',
           'Accept': 'application/zip, application/octet-stream '}
```

### /studies/searchMetadata \[POST\]

**Purpose:** Search **study metadata** and return information about studies matching the search.

**Accepts:** Arbitrary JSON defined by `/admin/inputs`

See the section on [`/admin/inputs`](Modules/Creating-a-new-module-API/admin#admininputs-get) for more information on how the JSON is created and served from the front end.

**Returns:**

Array of JSON objects for studies matching the search. 

```plaintext
[{ 

  accession_number: [NUM/STR] Unique ID for study

  title: [STR]

  description: [STR]

  n_samples: [NUM]

}]
```

## CORS Issues
The RESPIRE core system will make API calls to module APIs -- as such, it is important to configure the CORS policies of any RESPIRE module correctly to accept requests from the deployed instances. 

If a newly-registered RESPIRE module does not function as expected, this should be one of the first avenues of inquiry for debugging.