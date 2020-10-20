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

---

## Relayer Service (external) + Worker (internal) + Scheduler (internal)

### Docker

*Shares Docker configuration with API*

https://github.com/CirclesUBI/circles-docker/tree/main/relayer

### Domain

`relay.circles.garden`

### Purpose

* Pays for meta transactions of users
* Deploys Safe for users
* Funds Token and Safe deployment when users have 3 incoming trust connections

### Database

* **Name:** `relayer`
* **Tables:** Many!

### Connected services

* **Graph**: Read current trust connections for a user
* **Database**
* **Ethereum Node**: Meta transactions
* **Redis**: Celery task management

### Scaleable

Yes, the service itself is stateless and receives its state from the database. Worker tasks are locked via Redis and could potentially also be parallelized though I'm not sure if this is the actual bottleneck.

### Environment variables

```
# CORS
CORS_ALLOWED_ORIGINS=
DJANGO_ALLOWED_HOSTS=

# Hostname
HOST_RELAYER=

# Session key
DJANGO_SECRET_KEY=

# Database
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DATABASE_RELAYER=
RELAYER_DATABASE=

# Redis
RELAYER_REDIS_URL=

# Ethereum RPC Node
ETHEREUM_NODE_ENDPOINT=

# Funder and sender keys
SAFE_TX_SENDER_PRIVATE_KEY
SAFE_FUNDER_PRIVATE_KEY=

# Graph Node
GRAPH_NODE_EXTERNAL=
SUBGRAPH_NAME=

# Smart Contracts
HUB_ADDRESS=
PROXY_FACTORY_ADDRESS=0xD833215cBcc3f914bD1C9ece3EE7BF8B14f841bb
SAFE_ADDRESS=0xC89Ce4735882C9F0f0FE26686c53074E09B0D550
```