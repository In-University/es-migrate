# Release Guideline: PostgreSQL 13+ → 17 (In-place)

Choose the command branch for the actual AWS engine. `postgres` means an RDS for PostgreSQL DB instance deployment (Single-AZ or Multi-AZ DB instance); `aurora-postgresql` means Aurora PostgreSQL. Do not run both branches for one database. RDS Multi-AZ DB clusters are not covered by the command branches here; use their dedicated cluster workflow and do not run `modify-db-instance` on them.

```bash
REGION=ap-southeast-1
TARGET_VERSION=17.11 # Example; confirm the approved target with Step 2.
ENGINE=postgres                     # Use aurora-postgresql for Aurora.
DB_INSTANCE_CLASS=db.r6g.large      # For Aurora, check every member class.
DB_ID=my-postgres-db                 # RDS PostgreSQL only
CLUSTER_ID=my-aurora-cluster         # Aurora PostgreSQL only
```

## Step 1. Check current DB configuration

**RDS PostgreSQL command:**

```bash
aws rds describe-db-instances --db-instance-identifier "$DB_ID" --region "$REGION" \
  --query 'DBInstances[0].{Engine:Engine,Version:EngineVersion,Status:DBInstanceStatus,Class:DBInstanceClass,MultiAZ:MultiAZ,Cluster:DBClusterIdentifier,BackupRetention:BackupRetentionPeriod,ParameterGroups:DBParameterGroups,Replicas:ReadReplicaDBInstanceIdentifiers,Pending:PendingModifiedValues,SubnetGroup:DBSubnetGroup,VpcSecurityGroups:VpcSecurityGroups}' \
  --output json
```

**Aurora PostgreSQL command:**

```bash
aws rds describe-db-clusters --db-cluster-identifier "$CLUSTER_ID" --region "$REGION" \
  --query 'DBClusters[0].{Engine:Engine,Version:EngineVersion,Status:Status,ClusterParameterGroup:DBClusterParameterGroup,Members:DBClusterMembers,BackupRetention:BackupRetentionPeriod,Pending:PendingModifiedValues,GlobalCluster:GlobalClusterIdentifier,SubnetGroup:DBSubnetGroup,VpcSecurityGroups:VpcSecurityGroups}' \
  --output json
```

For Aurora, inspect each member with `describe-db-instances` and record its class/status and instance parameter group.

**Expected:** engine matches the selected branch, source major version is 13–16, status is `available`, no conflicting pending changes, and backup retention is enabled. Record the instance/cluster and parameter groups, DB class, replicas/members, subnet group, and security groups. Stop if the engine or topology is different from the selected branch.

If an RDS PostgreSQL DB instance belongs to an RDS Multi-AZ DB cluster, use cluster snapshots and `modify-db-cluster`, not the DB-instance commands below. For source versions before 17.8, disable `flow_control` and reboot before upgrading that Multi-AZ DB cluster.

## Step 2. Validate upgrade target

Get `SOURCE_VERSION` from Step 1, then query AWS using the matching engine:

```bash
# RDS PostgreSQL
aws rds describe-db-engine-versions --engine postgres --engine-version "$SOURCE_VERSION" --region "$REGION" \
  --query 'DBEngineVersions[].ValidUpgradeTarget[?IsMajorVersionUpgrade == `true`].EngineVersion' --output text

# Aurora PostgreSQL
aws rds describe-db-engine-versions --engine aurora-postgresql --engine-version "$SOURCE_VERSION" --region "$REGION" \
  --query 'DBEngineVersions[].ValidUpgradeTarget[?IsMajorVersionUpgrade == `true`].EngineVersion' --output text
```

**Expected:** `TARGET_VERSION` is listed for the exact source version and Region. Stop if it is absent; use the AWS-returned path, not a version copied from another Region.

Confirm the current DB class is orderable for the target (for Aurora, check each member class):

```bash
aws rds describe-orderable-db-instance-options --engine "$ENGINE" --engine-version "$TARGET_VERSION" --db-instance-class "$DB_INSTANCE_CLASS" --region "$REGION" --query 'OrderableDBInstanceOptions[0].DBInstanceClass' --output text
```

**Expected:** AWS returns the requested class. Stop if it returns `None` or no result.

## Step 3. Prepare PostgreSQL 17 parameter group

First check the parameter group currently attached to the database.

**RDS PostgreSQL:**

```bash
aws rds describe-db-instances --db-instance-identifier "$DB_ID" --region "$REGION" \
  --query 'DBInstances[0].DBParameterGroups[].DBParameterGroupName' --output text
```

**Aurora PostgreSQL:**

```bash
aws rds describe-db-clusters --db-cluster-identifier "$CLUSTER_ID" --region "$REGION" \
  --query 'DBClusters[0].DBClusterParameterGroup' --output text
aws rds describe-db-instances --region "$REGION" \
  --query "DBInstances[?DBClusterIdentifier=='${CLUSTER_ID}'].{Instance:DBInstanceIdentifier,Groups:DBParameterGroups[].DBParameterGroupName}" \
  --output json
```

**Expected:** a group starting with `default.` is AWS's default group; another name is custom.

- If RDS returns `default.postgres13`, don't create a group; use `default.postgres17` during upgrade. If it returns a custom group, create a PG17 group with family `postgres17` and copy only reviewed settings.
- For Aurora, check cluster and member instance groups independently. Use `default.aurora-postgresql17` for each default group. Create a PG17 custom cluster or instance group only when the corresponding source group is custom; family is `aurora-postgresql17`.

Create only the custom group(s) identified by the check above:

```bash
# RDS PostgreSQL custom instance group
aws rds create-db-parameter-group --db-parameter-group-name postgres17-custom \
  --db-parameter-group-family postgres17 --description "PG17 reviewed settings" --region "$REGION"

# Aurora custom groups; run only the command(s) matching the custom source group(s)
aws rds create-db-cluster-parameter-group --db-cluster-parameter-group-name aurora17-cluster-custom \
  --db-parameter-group-family aurora-postgresql17 --description "Aurora PG17 cluster settings" --region "$REGION"
aws rds create-db-parameter-group --db-parameter-group-name aurora17-instance-custom \
  --db-parameter-group-family aurora-postgresql17 --description "Aurora PG17 instance settings" --region "$REGION"
```

**Expected:** either no group creation is needed because the source uses defaults, or the required target-family custom groups exist and contain only reviewed compatible settings.

## Step 4. Run SQL prechecks

Run in every database with permission to read system catalogs.

```sql
SELECT count(*) FROM pg_catalog.pg_prepared_xacts; -- Expected: 0

SELECT datname FROM pg_database WHERE datconnlimit = -2; -- Expected: no rows

SELECT slot_name, plugin, database, active
FROM pg_replication_slots WHERE slot_type = 'logical'; -- Source < PG17: resolve every slot before upgrade

SELECT count(*) FROM pg_largeobject_metadata; -- Record the count

SELECT extname, extversion FROM pg_extension ORDER BY extname; -- Review PG17 support
```

For a PG13+ source upgrading to PG17, run this recursive scan in every database. It checks the eight `reg*` types unsupported by PostgreSQL 17 `pg_upgrade` and `aclitem`, including columns whose types wrap them in domains, arrays, composites, or ranges. AWS's published `reg*` query checks direct column types only; this query extends that check using the recursive catalog traversal AWS documents for `aclitem`.

```sql
WITH RECURSIVE roots(type_family, oid) AS (
    VALUES
        ('reg*', 'pg_catalog.regcollation'::pg_catalog.regtype::oid),
        ('reg*', 'pg_catalog.regconfig'::pg_catalog.regtype::oid),
        ('reg*', 'pg_catalog.regdictionary'::pg_catalog.regtype::oid),
        ('reg*', 'pg_catalog.regnamespace'::pg_catalog.regtype::oid),
        ('reg*', 'pg_catalog.regoper'::pg_catalog.regtype::oid),
        ('reg*', 'pg_catalog.regoperator'::pg_catalog.regtype::oid),
        ('reg*', 'pg_catalog.regproc'::pg_catalog.regtype::oid),
        ('reg*', 'pg_catalog.regprocedure'::pg_catalog.regtype::oid),
        ('aclitem', 'pg_catalog.aclitem'::pg_catalog.regtype::oid)
),
oids(type_family, oid) AS (
    SELECT type_family, oid FROM roots
    UNION
    SELECT * FROM (
        WITH x AS (SELECT type_family, oid FROM oids)
        SELECT x.type_family, t.oid
        FROM pg_catalog.pg_type t, x
        WHERE t.typbasetype = x.oid AND t.typtype = 'd'
        UNION
        SELECT x.type_family, t.oid
        FROM pg_catalog.pg_type t, x
        WHERE t.typelem = x.oid AND t.typtype = 'b'
        UNION
        SELECT x.type_family, t.oid
        FROM pg_catalog.pg_type t, pg_catalog.pg_class c,
             pg_catalog.pg_attribute a, x
        WHERE t.typtype = 'c' AND t.oid = c.reltype
          AND c.oid = a.attrelid AND NOT a.attisdropped
          AND a.atttypid = x.oid
        UNION
        SELECT x.type_family, t.oid
        FROM pg_catalog.pg_type t, pg_catalog.pg_range r, x
        WHERE t.typtype = 'r' AND r.rngtypid = t.oid
          AND r.rngsubtype = x.oid
    ) expanded
)
SELECT o.type_family AS unsupported_type,
       n.nspname AS schema_name,
       c.relname AS table_name,
       a.attname AS column_name,
       format_type(a.atttypid, a.atttypmod) AS data_type
FROM pg_catalog.pg_class c,
     pg_catalog.pg_namespace n,
     pg_catalog.pg_attribute a,
     oids o
WHERE c.oid = a.attrelid
  AND c.relnamespace = n.oid
  AND a.atttypid = o.oid
  AND NOT a.attisdropped
  AND c.relkind IN ('r', 'm', 'i')
  AND n.nspname !~ '^pg_temp_'
  AND n.nspname !~ '^pg_toast_temp_'
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY o.type_family, n.nspname, c.relname, a.attname;
```

**Expected:** no rows. Resolve every result and rerun the scan before upgrade. `sql_identifier`, `abstime`, `reltime`, and `tinterval` checks apply only when the source is before PG12; `unknown` applies only before PG10. None applies to a PG13+ source.

Other pre-upgrade gates:

- For RDS PostgreSQL source versions below 17, delete existing zero-ETL integrations and recreate them after upgrade.
- Before a skipped-major upgrade, update applicable PostGIS components: `address_standardizer`, `address_standardizer_data_us`, `postgis_raster`, `postgis_tiger_geocoder`, and `postgis_topology`. Drop extensions unsupported on PG17 only after reviewing dependencies.
- For RDS PostgreSQL PG13→17, `rdkit` 4.6.0 or lower cannot upgrade directly: first upgrade to PG14.14+, PG15.9+, or PG16.5+, then to PG17. For RDS source PG14–16, update to those minimum minors first. Check Aurora's own extension compatibility table for Aurora clusters.
- Review replicas before the window. In-Region read replicas of RDS Single-AZ/Multi-AZ DB instances upgrade with the primary, can't be upgraded separately, and can extend downtime. AWS recreates their parameter groups from the current groups; apply custom PG17 groups after upgrade. RDS Multi-AZ DB-cluster read replicas aren't upgraded and replication becomes `terminated`. Aurora reader instances upgrade with the cluster.
- If there are 25–30 million large objects, AWS recommends at least 32 GB RAM; use a larger class if other objects or workload require it.

**Expected:** no prepared transactions, invalid databases, unsupported types, or unresolved logical slots; every extension/integration has a compatible upgrade plan. Resolve findings before continuing.

## Step 5. Create a manual snapshot

**RDS PostgreSQL:**

```bash
SNAPSHOT_ID="${DB_ID}-before-pg17-$(date +%Y%m%d)"
aws rds create-db-snapshot --db-instance-identifier "$DB_ID" --db-snapshot-identifier "$SNAPSHOT_ID" --region "$REGION"
aws rds wait db-snapshot-available --db-snapshot-identifier "$SNAPSHOT_ID" --region "$REGION"
```

**Aurora PostgreSQL:**

```bash
SNAPSHOT_ID="${CLUSTER_ID}-before-pg17-$(date +%Y%m%d)"
aws rds create-db-cluster-snapshot --db-cluster-identifier "$CLUSTER_ID" --db-cluster-snapshot-identifier "$SNAPSHOT_ID" --region "$REGION"
aws rds wait db-cluster-snapshot-available --db-cluster-snapshot-identifier "$SNAPSHOT_ID" --region "$REGION"
```

**Expected:** snapshot status is `available`. Do not upgrade before it is ready.

## Step 6. Execute in-place major version upgrade

Before execution, confirm the maintenance window, snapshot, and target parameter groups. Pause deployments, schema migrations, and write-heavy jobs; notify application owners.

**RDS PostgreSQL command:**

```bash
aws rds modify-db-instance --db-instance-identifier "$DB_ID" \
  --engine-version "$TARGET_VERSION" --db-parameter-group-name default.postgres17 \
  --allow-major-version-upgrade --apply-immediately --region "$REGION"
```

Replace `default.postgres17` with the reviewed custom PG17 group when applicable.

**Aurora PostgreSQL command:**

```bash
aws rds modify-db-cluster --db-cluster-identifier "$CLUSTER_ID" \
  --engine-version "$TARGET_VERSION" \
  --db-cluster-parameter-group-name default.aurora-postgresql17 \
  --db-instance-parameter-group-name default.aurora-postgresql17 \
  --allow-major-version-upgrade --apply-immediately --region "$REGION"
```

Replace both default groups with the reviewed custom target groups when applicable. For the next maintenance window, use `--no-apply-immediately`.

**Expected:** AWS accepts the request; status enters `upgrading`, then returns to `available` on `TARGET_VERSION`. The service may take the database offline during upgrade. Point-in-time restore is unavailable during the upgrade and until the post-upgrade automated backup completes. Do not send application traffic until Step 8 passes.

## Step 7. Monitor upgrade

**RDS PostgreSQL:**

```bash
aws rds describe-db-instances --db-instance-identifier "$DB_ID" --region "$REGION" \
  --query 'DBInstances[0].{Status:DBInstanceStatus,Version:EngineVersion,ParameterGroups:DBParameterGroups,Pending:PendingModifiedValues}' --output json
```

**Aurora PostgreSQL:**

```bash
aws rds describe-db-clusters --db-cluster-identifier "$CLUSTER_ID" --region "$REGION" \
  --query 'DBClusters[0].{Status:Status,Version:EngineVersion,Members:DBClusterMembers,ParameterGroup:DBClusterParameterGroup,Pending:PendingModifiedValues}' --output json
```

Check RDS events and PostgreSQL upgrade logs. For RDS PostgreSQL, inspect timestamped `pg_upgrade_precheck.log` for precheck findings and `pg_upgrade_internal.log` / `pg_upgrade_server.log` for the upgrade. Aurora exposes timestamped internal/server upgrade logs. If prechecks or upgrade fail, resolve the reported issue before retrying. A failed RDS read-replica upgrade can terminate replication; recreate it from the upgraded primary after resolving the cause.

**Expected:** DB (and every Aurora member) is `available`, on `TARGET_VERSION`, and parameter groups are applied with no unexpected pending reboot.

## Step 8. Post-upgrade validation

Run on every database:

```sql
SHOW server_version;
ALTER EXTENSION extension_name UPDATE; -- Only for reviewed, supported extensions
ANALYZE VERBOSE;
```

**Expected:** version is PostgreSQL 17; required extensions are compatible and updated; `ANALYZE` completes. Recreate RDS zero-ETL integrations if they were removed. Validate application read/write, critical APIs, connection pools, replicas, query plans/latency, CloudWatch metrics, and PostgreSQL logs. Release application traffic only after all checks pass.

## Step 9. Rollback

There is no in-place downgrade from PG17 to PG13. Restore the snapshot to a new resource; writes after the snapshot are not included automatically.

**RDS PostgreSQL:**

```bash
ROLLBACK_DB_ID="${DB_ID}-rollback"
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier "$ROLLBACK_DB_ID" --db-snapshot-identifier "$SNAPSHOT_ID" \
  --db-instance-class "$DB_INSTANCE_CLASS" --db-subnet-group-name "$DB_SUBNET_GROUP" \
  --vpc-security-group-ids "$VPC_SG_ID" --db-parameter-group-name "$SOURCE_DB_PG" --region "$REGION"
aws rds wait db-instance-available --db-instance-identifier "$ROLLBACK_DB_ID" --region "$REGION"
```

Validate the restored version/data and switch the application endpoint.

**Aurora PostgreSQL:**

```bash
ROLLBACK_CLUSTER_ID="${CLUSTER_ID}-rollback"
ROLLBACK_WRITER_ID="${ROLLBACK_CLUSTER_ID}-writer"
aws rds restore-db-cluster-from-snapshot \
  --db-cluster-identifier "$ROLLBACK_CLUSTER_ID" --snapshot-identifier "$SNAPSHOT_ID" \
  --engine aurora-postgresql --db-subnet-group-name "$DB_SUBNET_GROUP" \
  --vpc-security-group-ids "$VPC_SG_ID" --db-cluster-parameter-group-name "$SOURCE_CLUSTER_PG" --region "$REGION"
aws rds wait db-cluster-available --db-cluster-identifier "$ROLLBACK_CLUSTER_ID" --region "$REGION"
aws rds create-db-instance --db-instance-identifier "$ROLLBACK_WRITER_ID" \
  --db-cluster-identifier "$ROLLBACK_CLUSTER_ID" --engine aurora-postgresql \
  --db-instance-class "$DB_INSTANCE_CLASS" --db-parameter-group-name "$SOURCE_INSTANCE_PG" \
  --no-publicly-accessible --region "$REGION"
aws rds wait db-instance-available --db-instance-identifier "$ROLLBACK_WRITER_ID" --region "$REGION"
```

Verify restored version/data and switch to the restored cluster endpoint.

AWS references: [RDS PostgreSQL upgrade process](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.Process.html), [Aurora PostgreSQL major upgrade](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.html), [Aurora PostgreSQL supported extensions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/AuroraPostgreSQL.Extensions.html); PostgreSQL reference: [pg_upgrade compatibility checks](https://www.postgresql.org/docs/17/pgupgrade.html).
