# Trino Stack

A production-ready Docker Compose stack for running a Trino cluster with one coordinator and two worker nodes.

## Overview

This project provides a complete Trino (formerly PrestoSQL) distributed cluster setup using Docker Compose. The stack includes:

- **1 Coordinator node** - Manages queries and coordinates worker execution
- **2 Worker nodes** - Execute queries and process data in parallel

## Features

- 🔧 **Production-ready configuration** with proper resource limits
- 🔒 **Secure internal communication** with shared secrets
- 📊 **Health checks** for all nodes
- 🔄 **Auto-restart** on failure
- 💾 **Persistent data volumes** for each node
- 🌐 **Optimized networking** with jumbo frames (MTU 9000)
- 📁 **Dynamic catalog management** - add connectors without restarting

## Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+
- At least 32GB RAM available (16GB per node recommended)
- 12+ CPU cores available (4 cores per node recommended)

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/haiphamcoder/trino-stack.git
cd trino-stack
```

### 2. Configure environment

Copy the example environment file and configure it:

```bash
cp env.example .env
```

Edit `.env` and set the required values:

```bash
TRINO_VERSION=477                                    # Trino version to use
TRINO_ENVIRONMENT=production                         # Environment name

COORDINATOR_NODE_ID=<unique-id>                     # Unique ID for coordinator
WORKER1_NODE_ID=<unique-id>                         # Unique ID for worker-1
WORKER2_NODE_ID=<unique-id>                         # Unique ID for worker-2
INTERNAL_COMMUNICATION_SHARED_SECRET=<random-key>   # Secret for node communication
```

### 3. Start the cluster

```bash
docker compose up -d
```

### 4. Verify the cluster

Check the cluster status:

```bash
docker compose ps
```

Access the Trino Web UI at: <http://localhost:8080>

### 5. Connect and run queries

Use the Trino CLI or any compatible client:

```bash
docker run -it --rm --network trino-stack_trino-network trinodb/trino:477 \
  trino --server trino-coordinator:8080
```

Or use an HTTP client to query via JDBC/HTTP.

## Configuration

### Node Configuration

Each node has its own configuration directory:

- `trino/coordinator/` - Coordinator configuration
- `trino/worker-1/` - First worker configuration
- `trino/worker-2/` - Second worker configuration

Each directory contains:

- `config.properties` - Trino configuration
- `jvm.config` - JVM settings
- `log.properties` - Logging configuration
- `node.properties` - Node-specific settings

### Resource Limits

The default resource configuration:

- **CPU**: 4 cores limit, 2 cores reserved per node
- **Memory**: 16GB limit, 8GB reserved per node

Adjust these in `docker-compose.yml` based on your needs.

### Catalog Configuration

Add connectors by creating catalog files in `trino/catalog/`. For example:

**`trino/catalog/postgresql.properties`:**

```properties
connector.name=postgresql
connection-url=jdbc:postgresql://your-postgres-host:5432/your-database
connection-user=your-username
connection-password=your-password
```

After adding catalog files, restart the cluster:

```bash
docker compose restart
```

## Usage

### Starting the cluster

```bash
docker compose up -d
```

### Stopping the cluster

```bash
docker compose down
```

### Viewing logs

```bash
# All nodes
docker compose logs -f

# Specific node
docker compose logs -f trino-coordinator
docker compose logs -f trino-worker-1
docker compose logs -f trino-worker-2
```

### Checking cluster health

```bash
# View container status
docker compose ps

# Check coordinator health endpoint
curl http://localhost:8080/v1/info

# Check node status in Web UI
open http://localhost:8080
```

### Scaling workers

To add more workers, copy a worker directory and add a new service in `docker-compose.yml`:

```yaml
trino-worker-3:
  image: trinodb/trino:${TRINO_VERSION}
  container_name: trino-worker-3
  hostname: trino-worker-3
  # ... (same configuration as worker-1 and worker-2)
```

## Web UI

Access the Trino Web UI at <http://localhost:8080> to:

- Monitor running queries
- View cluster status
- Browse catalogs and schemas
- Analyze query execution plans
- Review historical queries

## Troubleshooting

### Containers not starting

1. Check logs: `docker compose logs <service-name>`
2. Verify environment variables in `.env`
3. Ensure sufficient resources are available

### Workers not connecting to coordinator

1. Verify network connectivity: `docker network inspect trino-stack_trino-network`
2. Check discovery URI in worker config files
3. Ensure shared secret matches across all nodes

### Out of memory errors

1. Increase memory limits in `docker-compose.yml`
2. Adjust JVM heap settings in `jvm.config` files
3. Reduce resource limits if you have fewer resources

### Query performance issues

1. Check resource limits in `docker-compose.yml`
2. Review JVM settings for optimal garbage collection
3. Monitor query execution in Web UI
4. Consider scaling up resources or adding more workers

## File Structure

```text
trino-stack/
├── docker-compose.yml           # Docker Compose configuration
├── env.example                  # Environment variables template
├── .env                         # Your environment configuration (gitignored)
├── README.md                    # This file
└── trino/
    ├── catalog/                 # Catalog connector configurations
    ├── coordinator/             # Coordinator node configuration
    │   ├── config.properties
    │   ├── jvm.config
    │   ├── log.properties
    │   └── node.properties
    ├── worker-1/                # Worker 1 configuration
    │   └── ...
    └── worker-2/                # Worker 2 configuration
        └── ...
```

## Advanced Configuration

### Custom JVM Settings

Edit the `jvm.config` file in each node directory to customize JVM behavior:

```text
-server
-Xmx12G
-Xms12G
-XX:+UseG1GC
-XX:+UseContainerSupport
```

### Security

For production deployments:

1. Use strong shared secrets
2. Enable HTTPS for Web UI and API
3. Configure authentication (LDAP, OAuth, etc.)
4. Use secrets management (Docker secrets, Vault, etc.)
5. Implement network policies to restrict access

### Data Persistence

Each node has its own Docker volume for data persistence:

- `trino-coordinator-data`
- `trino-worker-1-data`
- `trino-worker-2-data`

Data is persisted between container restarts.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available for use in personal and commercial projects.

## Resources

- [Trino Documentation](https://trino.io/docs/)
- [Trino GitHub](https://github.com/trinodb/trino)
- [Trino Community](https://trino.io/community.html)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
