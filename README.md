# WSO2 Identity Server — 6.1.0 to 7.2.0 Migration

This repository contains Docker setups for migrating a WSO2 Identity Server deployment from version **6.1.0** to **7.2.0**. The migration is performed at the database level: the IS 7.2.0 instance connects to the existing 6.1.0 databases and applies all required schema and data changes automatically on startup.

---

## Repository Structure

```
WSO2-is6.1-7.2-migration/
├── wso2is-6.1.0-docker/    # Source instance — existing IS 6.1.0 deployment
└── wso2is-7.2.0-docker/    # Migration instance — IS 7.2.0 running in migration mode
```

---

## Prerequisites

- [Docker](https://www.docker.com/get-docker) and [Docker Compose](https://docs.docker.com/compose/install/)
- MySQL running on the host machine (accessible at `host.docker.internal:3306`)
- The following databases must exist and be accessible:

| Database | Used by |
|---|---|
| `wso2is_identity_db_mgrd` | Both IS 6.1.0 (source) and IS 7.2.0 (migrated) |
| `wso2is_shared_db_mgrd` | Both IS 6.1.0 (source) and IS 7.2.0 (migrated) |
| `wso2is_agent_identity_db` | IS 7.2.0 only (new in 7.2.0) |

- IS distribution zips must be in place:
  - `wso2is-6.1.0-docker/dockerfiles/is/wso2is-6.1.0.zip`
  - `wso2is-7.2.0-docker/dockerfiles/is/wso2is-7.2.0.zip`

---

## Migration Workflow

### Step 1 — Verify the source (optional but recommended)

Start the IS 6.1.0 container to confirm the source databases are healthy and the server comes up correctly:

```bash
cd wso2is-6.1.0-docker
docker compose up --build
```

Access https://localhost:9443/carbon and verify logins and data are intact.

**Stop the container before proceeding:**

```bash
docker compose down
```

> Both IS 6.1.0 and IS 7.2.0 bind to port `9443` — they cannot run simultaneously.

---

### Step 2 — Run the migration

Start the IS 7.2.0 container. It is pre-configured with the `-Dmigrate -Dcomponent=identity` JVM flags, which trigger the automatic migration of the 6.1.0 databases:

```bash
cd wso2is-7.2.0-docker
docker compose up --build
```

The server will:
1. Load `conf/identity-server/migration-resources/migration-config.yaml`
2. Apply schema and data migrations for all intermediate versions (5.0.0-SP1 → 7.2.0)
3. Exit or remain running depending on migration outcome

**Watch the logs.** The migration runs through multiple migrators. A successful run will complete without errors. If the migration fails, `continueOnError: "false"` ensures the process halts rather than leaving the database in a partially migrated state.

---

### Step 3 — Switch IS 7.2.0 to normal operation mode

After a successful migration, remove the migration flags so IS 7.2.0 starts as a normal production server:

1. Stop the container:
   ```bash
   docker compose down
   ```

2. Edit `wso2is-7.2.0-docker/dockerfiles/is/docker-entrypoint.sh`.

   Find this line (currently active):
   ```sh
   sh ${WSO2_SERVER_HOME}/bin/wso2server.sh -Dmigrate -Dcomponent=identity -Djava.util.prefs.systemRoot=...
   ```

   Replace it with the normal startup line (currently commented out above it):
   ```sh
   sh ${WSO2_SERVER_HOME}/bin/wso2server.sh -Djava.util.prefs.systemRoot=/home/wso2carbon/.java -Djava.util.prefs.userRoot=/home/wso2carbon/.java/.userPrefs "$@"
   ```

3. Rebuild and restart:
   ```bash
   docker compose up --build
   ```

4. Access the migrated IS 7.2.0:

   | Application | URL |
   |---|---|
   | My Account | https://localhost:9443/myaccount |
   | Console | https://localhost:9443/console |

---

## Configuration Files

| File | Purpose |
|---|---|
| `wso2is-6.1.0-docker/conf/identity-server/repository/conf/deployment.toml` | IS 6.1.0 database and server config |
| `wso2is-7.2.0-docker/conf/identity-server/repository/conf/deployment.toml` | IS 7.2.0 database and server config (active) |
| `wso2is-7.2.0-docker/conf/identity-server/repository/conf/deployment.toml.original` | Reference template with containerized MySQL hostnames |
| `wso2is-7.2.0-docker/conf/identity-server/migration-resources/migration-config.yaml` | Full migration path definition: 6.1.0 → 7.2.0 |

---

## Key Technical Differences: IS 6.1.0 vs IS 7.2.0

| Aspect | IS 6.1.0 | IS 7.2.0 |
|---|---|---|
| Base Docker image | Alpine 3.21 | Alpine 3.22 |
| Java version | JDK 17 (Temurin 17.0.15+6) | JDK 21 (Temurin 21.0.8+9) |
| Keystore format | `.jks` (JKS) | `.p12` (PKCS12) |
| Databases | 2 | 3 (+ AgentIdentity) |
| Startup mode | Normal | Migration (remove flags post-migration) |
| Healthcheck | `/carbon/admin/login.jsp` | `/.well-known/openid-configuration` |

---

## Detailed Documentation

- [IS 6.1.0 Docker Setup](wso2is-6.1.0-docker/README.md) — source instance details, config, and entrypoint behaviour
- [IS 7.2.0 Docker Setup](wso2is-7.2.0-docker/README.md) — migration instance details, migrators, post-migration steps
