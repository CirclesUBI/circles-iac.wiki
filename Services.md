## API

### Docker

*Shares Docker configuration with API Worker*

https://github.com/CirclesUBI/circles-docker/tree/main/api

### Domain

`api.circles.garden`

### Purpose

* Serves a public REST API ...
* ... to store and read meta data (offchain) about users and transfers
* ... reads the stored / cached trust network to fastly find transitive transfer steps for a client

### Database

* **Name:** `api`
* **Tables:** `users`, `transfers`, `edges`, `metrics`

### Connected services

* **Database**: Stores and reads user and transfer meta data in `api` database
* **Relayer**: Verifies claimed safe addresses

### Scaleable

Yes, does not hold any state itself and serves as an interface between the database and the clients. Trust network table `edges` is managed by separate api-worker.

### Environment variables

*Note: Some variables are not strictly used by the api itself but by the api-worker which inherits the same config and stack.*

```
# Server
PORT=3000

# Smart Contract addresses
HUB_ADDRESS=
PROXY_FACTORY_ADDRESS=
SAFE_ADDRESS=

# Service endpoints
API_SERVICE_ENDPOINT=
GRAPH_NODE_ENDPOINT=
RELAY_SERVICE_ENDPOINT=

# Ethereum RPC URL
ETHEREUM_NODE_WS=

# Subgraph
SUBGRAPH_NAME=

# Database
DATABASE_URL=
DATABASE_DIALECT=postgres

# AWS S3
AWS_REGION=
AWS_S3_BUCKET=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
```

---

## API Worker (internal service)

### Docker

*Shares Docker configuration with API*

https://github.com/CirclesUBI/circles-docker/tree/main/api

### Purpose

* Subscribes to transfer, trust, signup events on the blockchain
* Watches the latest block number of the graph and requests data from it as soon as it reached the one of the blockchain event
* Requests all trust network data from the graph to then store it as edges in the `edges` table, ready to be used by the API for transitive transfer step finding
* Stores some additional metrics about the process under `metrics`

### Database

* **Name:** `api`
* **Tables:** `edges` , `metrics`

### Connected services

* **Graph**: Read current trust network
* **Database**: Updat edges and metrics
* **Ethereum Node**: Event subscription

### Scaleable

No, should only exist once as the task does not need to be parallelized.

### Environment variables

*Note: Some variables are not strictly used by the api-worker itself but by the api which inherits the same config and stack.*

```
# Server
PORT=3000

# Smart Contract addresses
HUB_ADDRESS=
PROXY_FACTORY_ADDRESS=
SAFE_ADDRESS=

# Service endpoints
API_SERVICE_ENDPOINT=
GRAPH_NODE_ENDPOINT=
RELAY_SERVICE_ENDPOINT=

# Ethereum RPC URL
ETHEREUM_NODE_WS=

# Subgraph
SUBGRAPH_NAME=

# Database
DATABASE_URL=
DATABASE_DIALECT=postgres

# AWS S3
AWS_REGION=
AWS_S3_BUCKET=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
```