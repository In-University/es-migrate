# AWS validation evidence

**Date:** 2026-12-09  
**Region:** `ap-northeast-1`  
**API access:** boto3/RDS API (AWS CLI is not installed on the runner).

## Upgrade path checks

AWS had one Aurora PostgreSQL source cluster (`database-1`, engine version `13.9`) and no standalone RDS PostgreSQL instance or DB snapshot. In `ap-northeast-1`, the RDS API returned:

- Aurora PostgreSQL `13.9` → PG17 target `17.11`.
- Aurora PostgreSQL `13.23` → PG17 target `17.11`.
- RDS PostgreSQL `13.23` → PG17 targets `17.7`, `17.8`, `17.9`, `17.10`, `17.11`, `17.12`.
- `db.r5.large` is orderable for Aurora PostgreSQL `17.11`; `db.t3.micro` is orderable for RDS PostgreSQL `13.23` and `17.11`.

`17.11` was used for both tests for a direct comparison. AWS also offered RDS PostgreSQL `17.12` for the tested source; choose the currently approved target from the regional API output for a real release.

## Aurora PostgreSQL test

- Created manual snapshot `es-migrate-apg13-snap-20261209`; status reached `available`.
- Restored test cluster `es-migrate-apg13-test-20261209` and private writer `es-migrate-apg13-test-writer-20261209` (`db.r5.large`). The snapshot reported source `13.9`; AWS returned the restored clone at `13.23` (`13.23.6` in the upgrade event).
- `modify-db-cluster` to `17.11` with `default.aurora-postgresql17` was accepted. AWS online prechecks completed.
- Final `describe-db-clusters`: `Status=available`, `EngineVersion=17.11`, `DBClusterParameterGroup=default.aurora-postgresql17`.
- Final writer: `DBInstanceStatus=available`, `EngineVersion=17.11`, parameter group `default.aurora-postgresql17`, `ParameterApplyStatus=in-sync`, `PubliclyAccessible=false`.
- RDS event: `Previous version: 13.23.6. New version: 17.11.2. Total time offline: 428.0 seconds.`
- Event sequence included prechecks, automatic pre-upgrade snapshot, volume clone, writer upgrade, and cluster online.

## RDS PostgreSQL test

No standalone PostgreSQL source/snapshot existed to clone. Created a temporary private, empty RDS PostgreSQL `13.23` instance `es-migrate-postgres13-test-20261209` (`db.t3.micro`, database `upgrade_test`) to test the engine upgrade path; this does not test application data or extension compatibility.

- Manual snapshot `es-migrate-postgres13-snap-20261209` reached `available`.
- `modify-db-instance` to `17.11` with `default.postgres17` was accepted. AWS precheck started and finished; the instance shut down and upgrade completed.
- Final `describe-db-instances`: `DBInstanceStatus=available`, `EngineVersion=17.11`, `default.postgres17` with `ParameterApplyStatus=in-sync`, no pending modifications, `PubliclyAccessible=false`.
- RDS event: `Previous version: 13.23.R2. New version: 17.11.R1.`
- Upgrade log files were present: `error/pg_upgrade_internal.log.1796832940787` and `error/pg_upgrade_server.log.1796832940787`.

## Validation limits

The AWS engine prechecks and major-upgrade APIs were exercised on both engines. Manual SQL precheck queries, extension updates, and application/workload checks were not run: the RDS test instance was empty and no database login/network path was set up for SQL validation. AWS CLI examples in `guideline.md` were not invoked directly; equivalent RDS API operations were used through boto3.

## Cleanup

Cleanup completed on 2026-12-09 in `ap-northeast-1`. AWS returned not-found for both temporary DB instances, the Aurora test cluster, and all manual snapshots created for the tests. At the user's request, Aurora cluster `database-1` and writer `database-1-instance-1` were also deleted without a final snapshot; automated cluster backups were set to delete with the cluster.

Final RDS inventory returned no DB clusters, DB instances, manual snapshots, or automated cluster backups. EC2 inventory returned no EBS volumes or Elastic IPs; the RDS-managed Elastic IP disappeared during cleanup. The regional checks also found no EC2 instances, NAT gateways, load balancers, EKS clusters, Redshift clusters, OpenSearch domains, or ElastiCache clusters.
