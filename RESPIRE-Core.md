The RESPIRE core consists of a centralized user interface that allows end users (researchers) to explore data provided by one or more modules. Researchers who have created a RESPIRE module can register that module with a RESPIRE core instance to make the data from that module instantly searchable and downloadable for the entire research community.

The RESPIRE core consists of two pieces

* A user-interface
* An associated module registry REST API
  * The registry API will also require a database

## Deploying a RESPIRE Core instance

The RESPIRE Core applications -- the React user interface and a Python implementation of the registry API -- are containerized using Docker. This is intended to maximize the portability of the system.

The technical process for deploying a RESPIRE core instance will vary widely depending on available resources and is beyond the scope of this documentation. Consult with your system administrators to deploy and configure this system on-premise. Alternatively, [AWS Elastic Container Service](https://aws.amazon.com/getting-started/hands-on/deploy-docker-containers/) is suitable for hosting containerized applications. 