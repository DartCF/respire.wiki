The RESPIRE core consists of a centralized user interface that allows end users (researchers) to explore data provided by one or more modules. Researchers who have created a RESPIRE module can register that module with a RESPIRE core instance to make the data from that module instantly searchable and downloadable for the entire research community.

The RESPIRE core consists of two pieces

* A user-interface
* An associated module registry REST API
  * The registry API will also require a database

## Deploying a RESPIRE Core instance

The RESPIRE Core applications -- the React user interface and a Python implementation of the registry API -- are containerized using Docker. This is intended to maximize the portability of the system.

The technical process for deploying a RESPIRE core instance will vary widely depending on available resources and is beyond the scope of this documentation. Consult with your system administrators to deploy and configure this system on-premise. Alternatively, [AWS Elastic Container Service](https://aws.amazon.com/getting-started/hands-on/deploy-docker-containers/) is suitable for hosting containerized applications. 

## User Interface

The RESPIRE user interface is written in the React framework. It is designed to draw custom sets of inputs based on input specifications provided by one or more RESPIRE modules. The user interface allows end-users to search study metadata, select studies of interest, and download these data in a ZIP file.

The core interface has a single guaranteed input that allows the user to select among registered module. The remaining inputs are determined by the developers of the registered modules. Module developers can choose any combination of four valid pre-defined input functions:

* checkboxInput
* textInput
* selectInput
* numberInput

These define the choices the RESPIRE end users will have to filter metadata for the module.

### Setting up a new RESPIRE user interface

The main `App.js` file will need to be updated before the application is deployed. You will need to provide a full path to the `/listModules` endpoint of the registry API.

## Registry API

### Goal

The primary function of the RESPIRE registry API is to provide a list of registered modules to the front end. The end user can then select among these modules to access the underlying data. The registry API also provides endpoints to register and remove modules from the RESPIRE system.

### Implementation

The RESPIRE Registry API is written in Python using the FastAPI framework. Connecting this API to a new database should instantiate the required tables (for table specifications, see the associated Pydantic models).
