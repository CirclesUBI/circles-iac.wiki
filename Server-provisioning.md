## Server provisioning

### Update

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get autoremove
sudo apt-get autoclean
```

### Turn on automatic security updates

```
sudo apt-get install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

### Change `/etc/hostname` file:

```
circles-<environment>
```

### Add entries to `/etc/hosts` file:

```
127.0.1.1 circles-<environment>
127.0.1.1 app.circles.garden
127.0.1.1 api.circles.garden
127.0.1.1 graph.circles.garden
127.0.1.1 relay.circles.garden

<ip_address> circles-<environment>
<ip_address> app.circles.garden
<ip_address> api.circles.garden
<ip_address> graph.circles.garden
<ip_address> relay.circles.garden
```

### Add users and create team group

```
adduser adz
adduser ana0

# Add SSH keypairs
# ..

# Create shared folder between users
sudo groupadd team
sudo mkdir /home/shared
sudo chgrp -R team /home/shared
sudo chmod -R 2775 /home/shared
usermod -aG team adz
usermod -aG team ana0

# Give sudo rights
usermod -aG sudo adz
usermod -aG sudo ana0
```

### Disable root user

```
sudo passwd -l root
```

### sysctl.conf

```
# /etc/sysctl.conf

#kernel.domainname = example.com

# Uncomment the following to stop low-level messages on console
#kernel.printk = 3 4 1 3

##############################################################3
# Functions previously found in netbase
#

# Uncomment the next two lines to enable Spoof protection (reverse-path filter)
# Turn on Source Address Verification in all interfaces to
# prevent some spoofing attacks
net.ipv4.conf.default.rp_filter=1
net.ipv4.conf.all.rp_filter=1

# Uncomment the next line to enable TCP/IP SYN cookies
# See http://lwn.net/Articles/277146/
# Note: This may impact IPv6 TCP sessions too
net.ipv4.tcp_syncookies=1

# Uncomment the next line to enable packet forwarding for IPv4
net.ipv4.ip_forward=1

# Uncomment the next line to enable packet forwarding for IPv6
#  Enabling this option disables Stateless Address Autoconfiguration
#  based on Router Advertisements for this host
#net.ipv6.conf.all.forwarding=1


###################################################################
# Additional settings - these settings can improve the network
# security of the host and prevent against some network attacks
# including spoofing attacks and man in the middle attacks through
# redirection. Some network environments, however, require that these
# settings are disabled so review and enable them as needed.
#
# Do not accept ICMP redirects (prevent MITM attacks)
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
# _or_
# Accept ICMP redirects only for gateways listed in our default
# gateway list (enabled by default)
# net.ipv4.conf.all.secure_redirects = 1
#
# Do not send ICMP redirects (we are not a router)
net.ipv4.conf.all.send_redirects = 0
#
# Do not accept IP source route packets (we are not a router)
net.ipv4.conf.all.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
#
# Log Martian Packets
net.ipv4.conf.all.log_martians = 1
#
###################################################################
# Magic system request Key
# 0=disable, 1=enable all, >1 bitmask of sysrq functions
# See https://www.kernel.org/doc/html/latest/admin-guide/sysrq.html
# for what other values do
#kernel.sysrq=438
```

```
# Apply new settings
sudo sysctl -p
```

### SSH

```
# /etc/ssh/sshd_config

: Port <ssh_port>
: Protocol 2
: LogLevel VERBOSE
: PermitRootLogin no
: StrictModes yes
: RSAAuthentication yes
: IgnoreRhosts yes
: RhostsAuthentication no
: RhostsRSAAuthentication no
: PermitEmptyPasswords no
: PasswordAuthentication no
: ClientAliveInterval 300
: ClientAliveCountMax 0
: AllowTcpForwarding no
: X11Forwarding no
: UseDNS no
```

```
# Apply new settings
sudo service ssh restart
```

### Install and enable ufw

```
sudo apt install ufw
sudo ufw allow http
sudo ufw allow https
sudo ufw allow <ssh_port>
sudo ufw enable
```

### Install docker

```
# Install dependencies
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

# Add repository
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

# Install Docker Engine
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

### Install docker-compose

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### Install make, nodejs / npm and htop

```
sudo apt install build-essential nodejs npm htop
```

### Clone circles-docker repository

```
git clone https://github.com/CirclesUBI/circles-docker /home/shared/circles-docker
```

### Edit .env file in circles-docker

```
cp .env.example .env
```

```
# /home/shared/circles-docker/.env

ENV=production

# LetsEncrypt! SSL
SSL_EMAIL=

# Hosts
HOST_API=api.circles.garden
HOST_APP=circles.garden
HOST_GRAPH_NODE=graph.circles.garden
HOST_RELAYER=relay.circles.garden

# Postgres database
POSTGRES_PASSWORD=<SECRET>
POSTGRES_USER=<SECRET>

# Ethereum node endpoints
ETHEREUM_NODE_ARCHIVE_ENDPOINT=
ETHEREUM_NODE_ENDPOINT=
ETHEREUM_NODE_WS=

# Service endpoints
API_SERVICE_ENDPOINT=http://api:3000
GRAPH_NODE_ENDPOINT=http://localhost:8020
IPFS_NODE_ENDPOINT=http://localhost:5001
RELAY_SERVICE_ENDPOINT=http://relayer-service:8888

# Database names
POSTGRES_DATABASE_API=api
POSTGRES_DATABASE_GRAPH_NODE=graph
POSTGRES_DATABASE_RELAYER=relayer

# Smart Contract addresses
HUB_ADDRESS=
PROXY_FACTORY_ADDRESS=
SAFE_ADDRESS=

# Relayer Service
DJANGO_SECRET_KEY=<SECRET>
DJANGO_SETTINGS_MODULE=config.settings.production
DJANGO_ALLOWED_HOSTS=.circles.garden
CORS_ALLOWED_ORIGINS=https://circles.garden,https://api.circles.garden,https://relay.circles.garden,https://dashboard.circles.garden

CELERY_BROKER_URL=redis://redis:6379/0
RELAYER_REDIS_URL=redis://redis:6379/0

SAFE_FUNDER_PRIVATE_KEY=<SECRET>
SAFE_TX_SENDER_PRIVATE_KEY=<SECRET>

# Graph node
SUBGRAPH_NAME=CirclesUBI/circles-subgraph
SUBGRAPH_NETWORK=mainnet
ACCESS_TOKEN=<SECRET>

# AWS S3
AWS_REGION=eu-central-1
AWS_S3_BUCKET=circles-ubi
AWS_S3_BACKUP_BUCKET=circles-ubi-backup
AWS_ACCESS_KEY_ID=<SECRET>
AWS_SECRET_ACCESS_KEY=<SECRET>

# App
API_SERVICE_EXTERNAL=https://api.circles.garden
BASE_PATH=https://circles.garden
GRAPH_NODE_EXTERNAL=https://graph.circles.garden
RELAY_SERVICE_EXTERNAL=https://relay.circles.garden

# Sentry Service URL
SENTRY_DSN_URL=

# Blockchain explorer URL (blockscout.com etc.)
EXPLORER_URL=

# LocalStorage namespace
# @WARNING: Changing this will reset all users accounts as they will loose
# access to their former LocalStorage data. This should only be used for
# breaking app releases!
STORAGE_NAMESPACE=mainnet
```

### Start server

```
sudo ENV=production make build
sudo ENV=production make up
```

### Create subgraph

```
make subgraph
```