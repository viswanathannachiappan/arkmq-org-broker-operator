# BrokerService Persistence: Volume and Database Storage


## 1. API

All fields are optional. **Storage is persistent by default**: no `persistence`
block means a 2Gi PVC. Ephemeral storage only happens when asked for explicitly.

```yaml
# 1. default: persistent, 2Gi PVC on the cluster's default StorageClass
spec: {}

# 2. ephemeral, only on request (Warning condition: messages are lost on restart)
spec:
  persistence:
    storageClassName: emptyDir
    size: 1Gi                      # optional; becomes the emptyDir sizeLimit

# 3. database
spec:
  persistence:
    database:
      url: jdbc:postgresql://db:5432/artemis?user=broker1     # or jdbc:oracle:thin:@tcps://...
      driver:
        image: quay.io/acme/postgres-jdbc:42.7.15             # OR pvc
      tablePrefix: b1        # optional: "<prefix>" or "<schema>.<prefix>" (e.g. ARTEMIS_OWNER.b1); generated if not set
      createTables: false    # optional, default false = locked-down (DBA runs the generated setup SQL)
```

Volume fields: `size` (Quantity, nil → 2Gi), `storageClassName` (`""` = cluster default,
`emptyDir` = ephemeral), `accessMode` (default `ReadWriteOnce`).

Validation:
- `database` excludes the volume fields.
- `emptyDir` with `ReadWriteMany` is an error.
- No password in the CR or the URL (see 3.2) → `Valid=False`.

### Storage label

The operator labels each BrokerService with `arkmq.org/persistence: persistent | ephemeral | database`,
worked out from `spec.persistence`. A BrokerApp can then bind only to durable services through
its existing `serviceSelector` (a standard label selector, so no app-side code changes):

```yaml
kind: BrokerApp
spec:
  serviceSelector:
    matchExpressions:
    - { key: arkmq.org/persistence, operator: In, values: [persistent, database] }
```

- The operator owns the label: it sets it with a metadata patch during reconcile and puts it back
  if it's removed or changed. This is the first time the operator writes to the user's
  BrokerService (outside status); GitOps tools may need to ignore the label.
- Status alone can't do this: label selectors can't read `status.persistence.type`.
- Apps that don't select on the label can still land on an ephemeral service; the ephemeral
  Warning condition covers that.

## 2. Volume storage (PVC)

| Topic | Decisions                                                                                                                                                                      |
|---|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Default | PVC, 2Gi, applied in operator code                                                                                                                                             |
| Ephemeral | Only with `storageClassName: emptyDir`; Warning condition                                                                                                                      |
| Grow | The operator updates the size on its own PVC. If Kubernetes rejects it (StorageClass without `allowVolumeExpansion`), `Valid=False`. No StorageClass lookup, so no extra RBAC. |
| Shrink, change class or access mode | `Valid=False`; the running broker is untouched                                                                                                                                 |
| PVC manually made bigger | Leave it alone                                                                                                                                                                 |
| Offline resize pending | Report a condition; no automatic restart                                                                                                                                       |
| Ownership | The PVC is owned by the CR; the PV must be **Retain**                                                                                                                          |

How to get Retain is open question 1 (section 5). Note that Retain keeps the disk but recovery is
manual: after the PVC is deleted, the PV becomes `Released`; an admin clears its `spec.claimRef`,
and the replacement PVC names it with `spec.volumeName`. This goes in the production checklist.

## 3. Database storage

Uses Artemis's new database store Clebert's changes (`storeConfiguration=NEW_DATABASE`, ARTEMIS-6333,
apache/artemis#6838, not released yet): 7 fixed tables, created once, and
**no table changes at runtime**, paging included. That's what makes a locked-down DB possible.

Database storage requires an Artemis release that includes ARTEMIS-6333. The operator side is
built now and tested against a custom-built broker image with the new store.

### 3.1 Who does what

| Who | Does |
|---|---|
| **User** | Provides the DB server, the driver jar, the DB user(s), the client certificate, and network access. |
| **DBA** | Runs the setup SQL generated by the operator, once (tables + grants). |
| **Broker** | Runs with a **DML-only user** (`SELECT, INSERT, UPDATE, DELETE` on its 7 tables). |
| **Operator** | Only configures; never logs into the DB. It builds the 7 table names from `tablePrefix` (schema included), sets `initSchema=false`, adds the TLS settings and a timeout to the URL, mounts the cert and driver, and generates the setup SQL. |

### 3.2 Authentication **[Proposed]**

Both methods are found by Secret naming convention, so there are no new fields:

| Method | Secret the operator looks for |
|---|---|
| **mTLS client certificate** (recommended) | `<service>-jdbc-cert`, else the shared `jdbc-cert` |
| **Username + password** | `<service>-db-credentials`, else `db-credentials` (keys `username`, `password`) |
| Both together | allowed |
| Password in the CR or JDBC URL | rejected (`Valid=False`) |

- The URL only holds file paths and non-secret options.
- A `username` in the Secret wins over `?user=` in the URL; if both are set and differ → `Valid=False`.
- The password only goes into the broker's configuration Secret (`dataSourceProperties.password`),
  never into a ConfigMap, status, events or logs. Artemis masks it in its log (`password=****`).

### 3.3 Driver jar

The operator never ships a JDBC driver. The user supplies **only the driver jar**,
not a whole broker image:

- `driver.image` (**default**): a tiny image that contains just the jar (e.g. `FROM scratch` +
  `COPY postgresql.jar /`). It's mounted read-only as a Kubernetes image volume at `/opt/amq/lib/extra`,
  which is already on the broker's classpath, so no init container or classpath change is needed.
  This is a standard Kubernetes feature (CloudNativePG uses it for extensions). Needs Kubernetes ≥ 1.35
  with CRI-O or containerd ≥ 2.1. CI minikube switches to `container-runtime: containerd`.
- `driver.pvc` (**fallback**): a PVC that holds the jar, mounted at the same path, for clusters
  without image volume support. It holds the driver only, not messages.

The driver stays separate from the broker image, so the broker image keeps getting CVE updates.

- **Private registry:** add the pull secret to the broker pod's ServiceAccount (`imagePullSecrets`),
  which Kubernetes uses for every image in the pod (to verify for image volumes in the e2e test).
- **Updating the driver:** changing `driver.image` changes the pod, so the broker restarts with the
  new jar.
- `/opt/amq/lib/extra` doesn't exist in the broker image (the mount creates it), so the mount hides
  nothing.

### 3.4 Table names and schema

The operator builds the 7 table names the broker accepts (`messageTableName`,
`referencesTableName`, …) with one rule:

```
table name = [<schema>.]<prefix>_<TABLE>
```

| `tablePrefix` | Table names (example: references table) | Schema used |
|---|---|---|
| `b1` | `b1_DB_REFERENCES` | the DB user's default (Postgres: `search_path`, usually `public`) |
| `ARTEMIS_OWNER.b1` | `ARTEMIS_OWNER.b1_DB_REFERENCES` | `ARTEMIS_OWNER` |
| *(not set)* | `<namespace>_<service>_DB_REFERENCES`, e.g. `prod_orders_DB_REFERENCES` | the DB user's default |

- **Given:** the format is `prefix` or `schema.prefix`. The operator adds the `_` before the table
  name. Each part is letters, digits and `_`, starting with a letter (no quotes, no `-`), and the
  full name must fit the DB's name limit (Oracle 128).
- **Not set:** generated from namespace + service name (`-` becomes `_`), so two services with the
  same name in different namespaces don't clash. If it's too long, it's shortened with a short hash.
  No schema is added.
- The value in use is recorded in `status.persistence.tablePrefix` and never changes.
- **Oracle, locked-down:** the DBA's tables are in an owner schema, not the broker user's, so the
  user must **give the schema** (`ARTEMIS_OWNER.b1`). Tested: the DML-only user can use the
  schema-qualified name directly. Postgres needs no schema when the tables are in `public`.
- The generated setup SQL uses exactly the same names.

### 3.5 Table setup (`createTables`)

- `false` (default, locked-down): the operator puts the setup SQL (7 `CREATE TABLE` + grants to the
  broker user) in a ConfigMap `<service>-db-setup`; the DBA reviews and runs it once. The broker
  runs with `initSchema=false`. The table SQL can come from Artemis's new `artemis data ddl` command.
- `true` **[Proposed]** (for "we own the DB"): the operator runs the **same SQL** once in a Job.

```
createTables: false (default)  →  ConfigMap <service>-db-setup  →  DBA runs it

createTables: true             →  one-time Job
                                    image: DB client (psql for Postgres, sqlcl for Oracle)
                                    login: Secret <service>-db-admin, else db-admin
                                    runs the SQL from <service>-db-setup, then exits
```

- The admin Secret is found by the same convention as the cert, so there's no new field. If neither
  Secret exists → `Valid=False` naming the expected Secret. Only the Job sees the admin credentials,
  never the broker or the operator.
- Job safeguards:
  - **Safe to re-run:** Postgres SQL uses `CREATE TABLE IF NOT EXISTS`; Oracle has no such clause,
    so the Job skips tables that already exist (ORA-00955).
  - **Never destroys data:** only `CREATE TABLE` and `GRANT`; no DROP, TRUNCATE or ALTER.
  - **Runs once:** the operator records the result (a condition with the hash of the SQL) and
    doesn't rerun it on normal reconciles.
  - **Partial failure:** because it's safe to re-run, the operator retries the Job and reports the
    failure in a condition, so the resource doesn't get stuck.
- Least privilege: the admin Secret should be the **schema owner's** login (Postgres: a user with
  CREATE on the schema; Oracle: the owner account). It then creates tables in its own schema and
  grants on its own tables, so no database-wide admin rights are needed.
- In both cases **the broker never creates tables**: it always runs with the DML-only user and
  `initSchema=false`. Running schema setup as a separate one-time step is what Quay, AWX and
  Temporal do too.
- If the Postgres is managed by CloudNativePG or Crunchy, their init-SQL settings
  (`postInitApplicationSQLRefs` / `databaseInitSQL`) can run the `<service>-db-setup` ConfigMap
  instead, so no admin Secret is needed (documentation only; the ConfigMap must be in the DB's namespace).

### 3.6 Rules

- `url` and `tablePrefix` can't be changed after creation (that would point the broker at different
  tables) → `Valid=False`.
- Deleting a BrokerService **never drops tables**; the data stays in the DB.
- Status shows what's in use:

```yaml
status:
  persistence:
    type: database
    tablePrefix: b1                  # the value in use (given or generated)
    setupConfigMap: orders-db-setup  # <service>-db-setup
```

### 3.7 Failure behaviour

| Scenario | Behaviour | Evidence |
|---|---|---|
| DB down at startup | The broker fails to start; Kubernetes restarts the pod until the DB is back; not Ready meanwhile | startup failures seen in tests (AMQ224000) |
| DB restarts while running | Workers retry and reconnect, no message loss | tested |
| DB hangs | The operator-set timeout turns it into an error: 5 retries, then the broker stops and the pod restarts; no silent loss | tested |
| Client cert rotated | New connections use the new cert, no restart | tested |
| Password rotated | Likely needs a broker restart (the pool keeps the old password) | **to verify** |
| Connection limits | 6 + 3 connections per broker, pool not capped; the DBA sizes for it | code |

## 4. Conditions

- Invalid change (shrink, class/access mode, storage type, `url`, `tablePrefix`) → `Valid=False`,
  and the running broker is untouched (see `status-conditions.md`).
- Ephemeral → Warning.
- Database tables not set up yet → a condition pointing at `<service>-db-setup`. How the operator
  detects this without logging into the DB is open (likely from the broker's startup error).

## 5. Open questions **[Open]**

1. **Retain.** When the BrokerService is deleted, the operator deletes its PVC. What happens to the
   disk (PV) then depends on its reclaim policy, which comes from the StorageClass: `Delete` (the
   default on most clusters) destroys the disk and the messages; `Retain` keeps the disk so the
   messages can be recovered. Two ways to make sure it's `Retain`:
   - **A. The operator patches each PV** to `persistentVolumeReclaimPolicy: Retain` after it's
     provisioned. Works with any StorageClass, but PVs are cluster-scoped, so the operator needs
     cluster-wide `persistentvolumes get/patch` RBAC (today it only has PVCs, namespace-scoped).
     That's hard to grant for restricted / namespace-scoped installs.
   - **B. Users pick a StorageClass with `reclaimPolicy: Retain`** (`storageClassName: retained-ssd`).
     Every disk is created with Retain, and no new RBAC is needed. It relies on documentation
     (production checklist); with the default class, a delete still loses the messages.

   **Proposed: B.** It keeps the operator's permissions small. OK?
2. Automated setup: **proposed: `createTables: true` → the operator runs the setup SQL in a one-time
   Job with the admin Secret found by convention (`<service>-db-admin`, else `db-admin`)**; no new
   field, and the broker never creates tables (section 3.5). Is this ok?
3. Auth: **proposed: mTLS recommended, username/password from a Secret also allowed** (section 3.2),
   both found by naming convention. Every operator we compared (Keycloak, Temporal, Quay,
   Apicurio) allows Secret-based passwords, and Oracle deployments often rely on them. OK?
