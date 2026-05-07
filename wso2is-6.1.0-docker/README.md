# WSO2 Identity Server 6.1.0 — Docker Setup (Source Instance)

This folder contains the Docker setup for WSO2 Identity Server **6.1.0**, which is the **source instance** in the 6.1.0 → 7.2.0 database migration. Its purpose is to represent the existing deployment whose database schema and data will be migrated.

---

## Prerequisites

- [Docker](https://www.docker.com/get-docker) and [Docker Compose](https://docs.docker.com/compose/install/)
- MySQL running on the host machine, accessible at `host.docker.internal:3306`
- The WSO2 IS 6.1.0 distribution zip placed at `dockerfiles/is/wso2is-6.1.0.zip`
- MySQL Connector JAR already present at `conf/identity-server/repository/components/lib/mysql-connector-j-9.5.0.jar`

---

## Directory Structure

```
wso2is-6.1.0-docker/
├── docker-compose.yml                              # Builds and runs IS 6.1.0
├── dockerfiles/is/
│   ├── Dockerfile                                  # Alpine 3.21 + JDK 17 image
│   ├── docker-entrypoint.sh                        # Container startup script
│   └── wso2is-6.1.0.zip                            # IS distribution (must be present)
├── conf/identity-server/                           # Mounted as config volume inside container
│   └── repository/
│       ├── conf/deployment.toml                    # Server + database configuration
│       └── components/lib/
│           └── mysql-connector-j-9.5.0.jar         # MySQL JDBC driver
└── extractedFromImage/
    ├── wso2carbon.jks                              # Primary keystore (JKS format)
    └── client-truststore.jks                       # Truststore (JKS format)
```

---

## Configuration

### Database (`conf/identity-server/repository/conf/deployment.toml`)

The server connects to two MySQL databases on the host:

| Config key | Database name | Purpose |
|---|---|---|
| `database.identity_db` | `wso2is_identity_db_mgrd` | Users, OAuth apps, tokens, sessions |
| `database.shared_db` | `wso2is_shared_db_mgrd` | Shared registry and governance data |

Both connect via `host.docker.internal:3306`. Update credentials in `deployment.toml` to match your MySQL setup before starting.

### Keystores

The `.jks` keystores in `extractedFromImage/` were extracted from the default IS 6.1.0 Docker image. They use the default WSO2 password. To use them, copy them into the config volume path:

```
conf/identity-server/repository/resources/security/
```

The `deployment.toml` references `wso2carbon.jks` as the primary keystore.

---

## How the Container Starts

The `dockerfiles/is/docker-entrypoint.sh` script runs on container startup:

1. Verifies the WSO2 home directory exists inside the container.
2. Copies everything under `conf/identity-server/` (mounted at `wso2-config-volume`) into the IS server home, overlaying any default configs.
3. Starts the IS server via `wso2server.sh` with **no migration flags** — this is a normal production startup.

---

## Build and Run

```bash
# From this folder
docker compose up --build
```

The image is built locally from `dockerfiles/is/Dockerfile`:
- Base: Alpine 3.21
- JDK: Temurin OpenJDK 17 (jdk-17.0.15+6)
- Extracts `wso2is-6.1.0.zip` into `/home/wso2carbon/`
- Adds dnsjava 3.6.1 and Kubernetes membership scheme JARs

The `docker-compose.yml` also contains a commented-out MySQL service block if you want to run an isolated MySQL container instead of using the host database.

---

## Exposed Ports

| Port | Protocol | Purpose |
|---|---|---|
| `9443` | HTTPS | Management Console, Console, My Account |
| `9763` | HTTP | Non-TLS endpoint (generally unused) |

---

## Access URLs

The healthcheck polls `https://localhost:9443/carbon/admin/login.jsp`. Once healthy:

| Application | URL |
|---|---|
| Management Console | https://localhost:9443/carbon |
| My Account | https://localhost:9443/myaccount |
| Console | https://localhost:9443/console |

Default credentials: `admin` / `admin`

---

## Role in the Migration

This is the **source** instance. The databases it connects to contain the IS 6.1.0 schema that needs to be migrated to 7.2.0.

Before running the 7.2.0 migration:

1. Confirm both MySQL databases are populated with live 6.1.0 data.
2. Optionally start this container to verify the source state is correct and the server comes up healthy.
3. **Stop this container** before starting the 7.2.0 migration container — both bind to port `9443`.

See the [root README](../README.md) for the full migration workflow.
