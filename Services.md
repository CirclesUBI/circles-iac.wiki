## Graph Node

### Docker

*Official graph-node@v0.19.0 docker image*

https://github.com/graphprotocol/graph-node/tree/master/docker

### Docker compose

```
  ipfs:
    image: ipfs/go-ipfs:v0.4.23
    container_name: circles-ipfs-node
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      - ipfs:/data/ipfs

  graph:
    image: graphprotocol/graph-node:v0.19.0
    container_name: circles-graph-node
    restart: unless-stopped
    depends_on:
      - db
      - ipfs
    ports:
      - "8001:8001"
      - "8020:8020"
      - "8030:8030"
      - "8040:8040"
    environment:
      - LETSENCRYPT_HOST=${HOST_GRAPH_NODE}
      - LETSENCRYPT_EMAIL=${SSL_EMAIL}
      - VIRTUAL_HOST=${HOST_GRAPH_NODE}
      - VIRTUAL_PORT=8000
      - ETHEREUM_POLLING_INTERVAL=25000
      - ethereum=${SUBGRAPH_NETWORK}:${ETHEREUM_NODE_ARCHIVE_ENDPOINT}
      - ipfs=ipfs:5001
      - postgres_db=${POSTGRES_DATABASE_GRAPH_NODE}
      - postgres_host=db:5432
      - postgres_pass=${POSTGRES_PASSWORD}
      - postgres_user=${POSTGRES_USER}
```

### Domain

`graph.circles.garden`

### Purpose

* Indexes and caches data from the blockchain for other services
* Is used internally by the api, api-worker and relayer
* Is used externally by clients to display data in the UI

### Database

* **Name:** `graph`

### Connected services

* **Ethereum Node**
* **IPFS Node**: Can be hosted internally, only stores subgraph

### Scaleable

Yes, can even run against own database, if parallelized should make use of `GRAPH_NODE_ID` env var (https://github.com/graphprotocol/graph-node/blob/master/docs/environment-variables.md#miscellaneous).

### Subgraph

We use this script here to automate subgraph deployment on graph instances:

https://github.com/CirclesUBI/circles-docker/blob/main/scripts/deploy-subgraph.sh

### Environment variables

```
# Hostname
HOST_GRAPH_NODE=

# Database
POSTGRES_DATABASE_GRAPH_NODE=
POSTGRES_PASSWORD=
POSTGRES_USER=

# Ethereum Archive Node RPC API
ETHEREUM_NODE_ARCHIVE_ENDPOINT=

# Graph create & deploy options
SUBGRAPH_NAME=
SUBGRAPH_NETWORK=

IPFS_NODE_ENDPOINT=
GRAPH_NODE_ENDPOINT=

ACCESS_TOKEN=

# Manifest variables
HUB_ADDRESS=
PROXY_FACTORY_ADDRESS=
```

---

## API

### Docker

*Shares Docker configuration with API Worker*

https://github.com/CirclesUBI/circles-docker/tree/main/api

### Docker compose

```
  api: &api
    build:
      context: ./api
      args:
        - GIT_COMMIT=9e99219
    container_name: circles-api
    restart: unless-stopped
    depends_on:
      - db
    env_file:
      - .env
    environment:
      - VIRTUAL_HOST=${HOST_API}
      - LETSENCRYPT_HOST=${HOST_API}
      - LETSENCRYPT_EMAIL=${SSL_EMAIL}
      - GRAPH_NODE_ENDPOINT=http://graph:8000
    command: ./run.sh

  api-worker:
    <<: *api
    container_name: circles-api-worker
    depends_on:
      - db
      - api
      - graph
    command: ./run-worker.sh
```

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

### Docker compose

```
  api: &api
    build:
      context: ./api
      args:
        - GIT_COMMIT=9e99219
    container_name: circles-api
    restart: unless-stopped
    depends_on:
      - db
    env_file:
      - .env
    environment:
      - VIRTUAL_HOST=${HOST_API}
      - LETSENCRYPT_HOST=${HOST_API}
      - LETSENCRYPT_EMAIL=${SSL_EMAIL}
      - GRAPH_NODE_ENDPOINT=http://graph:8000
    command: ./run.sh

  api-worker:
    <<: *api
    container_name: circles-api-worker
    depends_on:
      - db
      - api
      - graph
    command: ./run-worker.sh
```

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

### Docker compose

```
  redis:
    image: redis:6.0.1-alpine
    container_name: circles-redis
    restart: unless-stopped
    env_file:
      - .env

  relayer-service: &relayer-service
    build:
      context: ./relayer
      args:
        - GIT_COMMIT=6faa547
    container_name: circles-relayer-service
    restart: unless-stopped
    depends_on:
      - db
      - redis
    working_dir: /safe-relay-service
    env_file:
      - .env
    environment:
      - C_FORCE_ROOT=true
      - DEPLOY_MASTER_COPY_ON_INIT=0
      - DEPLOY_PROXY_FACTORY_ON_INIT=0
      - VIRTUAL_HOST=${HOST_RELAYER}
      - LETSENCRYPT_HOST=${HOST_RELAYER}
      - LETSENCRYPT_EMAIL=${SSL_EMAIL}
    volumes:
      - relayer:/nginx
      - relayer_html:/usr/share/nginx/html/relayer
    command: ./run.sh

  relayer-worker: &relayer-worker
    <<: *relayer-service
    container_name: circles-relayer-worker
    depends_on:
      - db
      - redis
      - relayer-service
    command: ./run-worker.sh

  relayer-scheduler:
    <<: *relayer-worker
    container_name: circles-relayer-scheduler
    command: ./run-scheduler.sh
```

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

Note from Gnosis Team: "For our services we run almost everything in Kubernetes cluster separating the difference pieces worker, scheduler and webapi and allowing scaling independently.

Scaling the webapi of the relayer can be done based on cpu by just adding new instances.

The worker the current implementation of the relayer would not allow to have multiple instances of it running because  it only works with two ethereum accounts, and adding more in parallel would
create duplication of tx nonces etc, with  some changes I guess that would be possible but Uxio (the safe dev) would be the best to answer that better.

My recommendation to scale the worker would be to do it horizontally in short term, that’s what we did in the past, put more resources for it.

About the current load, the most loaded service is the transaction service not the relayer a few hundred/thousand users per day. The relayer doesn’t have that many users right now for two reasons:

1. The mobile apps that made used for them are legacy now and no other app is using it, so only old users with those mobile apps are doing that. 
2. Its mainnet and we don’t subsidize tx besides for our own token OWL so people use it for what they really need as they are paying gas fees in other tokens that have some value. I imagine in xdai being the transactions cheaper numbers are in another order of magnitude 

Are you having issues with the relayer to submit transactions, keep track of receipts or what kind of problems you experience?

The best person to help would be Uxio, I think we also have another telegram chat with him so feel free to ask him specific issues"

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
PROXY_FACTORY_ADDRESS=
SAFE_ADDRESS=
```

The relayer also has a series of default env vars we add with this [script](https://github.com/CirclesUBI/circles-docker/blob/main/relayer/settings/base.py)