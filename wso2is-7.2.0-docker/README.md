# WSO2 Identity Server 7.2.0 — Docker Setup (Migration Instance)

This folder contains the Docker setup for WSO2 Identity Server **7.2.0**, configured to run the **database migration** from IS 6.1.0 to 7.2.0. When started, this instance connects to the existing 6.1.0 databases and applies the full schema and data migration automatically.

---

## Prerequisites

- [Docker](https://www.docker.com/get-docker) and [Docker Compose](https://docs.docker.com/compose/install/)
- MySQL running on the host machine, accessible at `host.docker.internal:3306`
- The 6.1.0 databases must already exist and be populated (see [source instance README](../wso2is-6.1.0-docker/README.md))
- The WSO2 IS 7.2.0 distribution zip placed at `dockerfiles/is/wso2is-7.2.0.zip`
- MySQL Connector JAR already present at `conf/identity-server/repository/components/lib/mysql-connector-j-9.5.0.jar`

---

## Directory Structure

```
wso2is-7.2.0-docker/
├── docker-compose.yml                                  # Builds and runs IS 7.2.0
├── dockerfiles/is/
│   ├── Dockerfile                                      # Alpine 3.22 + JDK 21 image
│   ├── docker-entrypoint.sh                            # Container startup script (migration mode)
│   └── wso2is-7.2.0.zip                                # IS distribution (must be present)
├── conf/identity-server/                               # Mounted as config volume inside container
│   ├── migration-resources/
│   │   └── migration-config.yaml                       # Migration steps: 6.1.0 → 7.2.0
│   └── repository/
│       ├── conf/
│       │   ├── deployment.toml                         # Active server + database configuration
│       │   └── deployment.toml.original                # Template with containerized MySQL references
│       ├── components/lib/
│       │   └── mysql-connector-j-9.5.0.jar             # MySQL JDBC driver
│       └── resources/security/
│           ├── wso2carbon.p12                          # Primary keystore (PKCS12 format)
│           └── client-truststore.p12                   # Truststore (PKCS12 format)
```

---

## Configuration

### Database (`conf/identity-server/repository/conf/deployment.toml`)

The server connects to three MySQL databases on the host:

| Config key | Database name | Purpose |
|---|---|---|
| `database.identity_db` | `wso2is_identity_db_mgrd` | Identity data — migrated from 6.1.0 |
| `database.shared_db` | `wso2is_shared_db_mgrd` | Shared registry data — migrated from 6.1.0 |
| `datasource.AgentIdentity` | `wso2is_agent_identity_db` | New in 7.2.0 — agent identity data |

All connect via `host.docker.internal:3306`. Update credentials to match your MySQL setup. The `deployment.toml.original` file contains a reference configuration using an in-compose MySQL service (`mysql:3306`) — do not use it directly; it is kept as a reference.

### Keystores

IS 7.2.0 uses **PKCS12 (`.p12`)** keystores instead of the legacy JKS format used in 6.1.0. The keystores are pre-placed in:

```
conf/identity-server/repository/resources/security/
```

| File | Role |
|---|---|
| `wso2carbon.p12` | Primary keystore |
| `client-truststore.p12` | Truststore for outbound TLS |

The `deployment.toml` references these with `type = "PKCS12"`.

---

## How the Container Starts

The `dockerfiles/is/docker-entrypoint.sh` script runs on container startup:

1. Verifies the WSO2 home directory exists inside the container.
2. Copies everything under `conf/identity-server/` (mounted at `wso2-config-volume`) into the IS server home — this includes the `migration-resources/` directory.
3. Starts the IS server with **migration flags**:

```sh
sh ${WSO2_SERVER_HOME}/bin/wso2server.sh -Dmigrate -Dcomponent=identity ...
```

> **Important:** The `-Dmigrate -Dcomponent=identity` flags are what trigger the database migration. Once migration is complete, these flags must be removed from the entrypoint and the server restarted for normal operation. See [Post-Migration Steps](#post-migration-steps) below.

---

## Migration Configuration (`conf/identity-server/migration-resources/migration-config.yaml`)

The migration config drives the full upgrade path:

```yaml
migrationEnable: "true"
currentVersion: "6.1.0"
migrateVersion: "7.2.0"
continueOnError: "false"
batchUpdate: "true"
```

It defines migration steps for every intermediate IS version (5.0.0-SP1 through 7.2.0). For the 7.2.0 step, the key migrators are:

- **SchemaMigrator** — applies DDL changes to all databases
- **ResidentIdPMigrator** — migrates resident IdP configuration
- **EmailProviderCredentialsMigrator** — updates email provider credentials format
- **ApplicationAPIAuthorizationMigrator** — migrates application API authorization data
- **RolePermissionMigrator** — migrates role-permission assignments
- **OrganizationVersionAndClaimMigrator** — migrates organization claims
- **MyAccountForImpersonationMigrator** — sets up My Account impersonation support

`continueOnError: "false"` means migration halts on any error. Review the IS logs carefully if startup fails.

---

## Build and Run

```bash
# From this folder
docker compose up --build
```

The image is built locally from `dockerfiles/is/Dockerfile`:
- Base: Alpine 3.22
- JDK: Temurin OpenJDK 21 (jdk-21.0.8+9)
- Extracts `wso2is-7.2.0.zip` into `/home/wso2carbon/`
- Adds dnsjava 3.6.1 JAR

The `docker-compose.yml` also contains a commented-out MySQL service block for reference if you want an isolated database container.

---

## Exposed Ports

| Port | Protocol | Purpose |
|---|---|---|
| `9443` | HTTPS | Console, My Account |
| `9763` | HTTP | Non-TLS endpoint (generally unused) |

The healthcheck polls `https://localhost:9443/oauth2/token/.well-known/openid-configuration`.

---

## Post-Migration Steps

After the server starts successfully and migration completes (check the logs for `Migration completed successfully` or equivalent):

1. **Stop the container:**
   ```bash
   docker compose down
   ```

2. **Edit `dockerfiles/is/docker-entrypoint.sh`** — replace the migration startup line with the normal one:

   ```sh
   # Remove this line:
   sh ${WSO2_SERVER_HOME}/bin/wso2server.sh -Dmigrate -Dcomponent=identity -Djava.util.prefs.systemRoot=...

   # Uncomment and use this line instead:
   sh ${WSO2_SERVER_HOME}/bin/wso2server.sh -Djava.util.prefs.systemRoot=/home/wso2carbon/.java -Djava.util.prefs.userRoot=/home/wso2carbon/.java/.userPrefs "$@"
   ```

3. **Rebuild and restart:**
   ```bash
   docker compose up --build
   ```

4. Access the migrated IS 7.2.0 instance:

   | Application | URL |
   |---|---|
   | My Account | https://localhost:9443/myaccount |
   | Console | https://localhost:9443/console |

Default credentials: `admin` / `admin`

---

## Key Differences from IS 6.1.0

| Aspect | IS 6.1.0 | IS 7.2.0 |
|---|---|---|
| Base image | Alpine 3.21 | Alpine 3.22 |
| Java | JDK 17 | JDK 21 |
| Keystore format | `.jks` (JKS) | `.p12` (PKCS12) |
| Startup mode | Normal | Migration (`-Dmigrate -Dcomponent=identity`) |
| Databases | 2 (identity + shared) | 3 (+ AgentIdentity) |
| Healthcheck | `/carbon/admin/login.jsp` | `/.well-known/openid-configuration` |

See the [root README](../README.md) for the full migration workflow.
