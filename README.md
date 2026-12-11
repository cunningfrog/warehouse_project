# Warehouse prediction system

This project uses PostgreSQL through Supabase to track warehouse batches, record demand and expiry predictions, and identify stock that needs attention. Each row of `inventory` represents one batch. The included inventory snapshot contains 1,500 batches across seven categories.

## Run the SQL submission

Use PostgreSQL 17 with the psql client. Run commands from the repository root. Set the standard PostgreSQL connection variables (`PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`) for your target and supply the password using a prompt or password file.

1. For a fresh Supabase project, the platform provides Auth, API roles and the Realtime publication. For an **empty disposable PostgreSQL cluster**, first run `psql -X -v ON_ERROR_STOP=1 -f sql/test/local_supabase_fixture.sql` as the cluster administrator. The fixture supplies the minimal roles, identity lookup and publication needed for SQL evaluation. Set `wal_level=logical` to enable logical replication.
2. Run the following from the repository root. The install script applies the three migrations in a single transaction. The optional snapshot import expects an empty inventory table and preserves source batch IDs, timestamps and expiry dates.

```sh
psql -X -v ON_ERROR_STOP=1 -f sql/install.sql
psql -X -v ON_ERROR_STOP=1 -f sql/load_inventory.sql
psql -X -v ON_ERROR_STOP=1 -f sql/reports.sql
```

3. On a disposable database, run `psql -X -v ON_ERROR_STOP=1 -f sql/test/verify.sql` as an administrator able to switch API roles. It exercises inventory operations, cross-user isolation, atomic prediction writes, rollback, cascade deletion and Realtime publication membership. Test rows are rolled back.

**Existing Supabase deployments.** If the two March migrations have already been applied, apply only `supabase/migrations/20261210000000_complete_warehouse_sql.sql` through the project's normal migration workflow. For deployments managed by the Supabase CLI, use its migration workflow on both fresh and existing projects so it records migration history. The psql installer above is an alternative for direct SQL setup.

## How predictions reach the database

The React client reads inventory and prediction history through the Supabase API. Authenticated users can maintain shared inventory. Anonymous dashboard users can read inventory and shared predictions. Private prediction logs are tied to `auth.users`; row-level security limits reads and inserts to the signed-in owner.

The two Edge Functions compute estimates and call `public.record_prediction` using the server-side service role. Each call updates the batch and inserts the history row in one transaction. A demand result is measured in units. An expiry result stores estimated days remaining in history and the risk score (0 to 1) on the batch. The database indexes history by item, prediction type and time and indexes private logs by owner and time. Deleting a batch cascades to its prediction records.

For the web application, copy `.env.example` to `.env.local` and fill in the project's URL and public key. Deploy both updated functions from `supabase/functions` to that same project after applying the migration. They use the Supabase runtime variables `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`. Run `npm ci` and `npm run dev` to start the client.

## Snapshot results and interpretation

The report uses April 4, 2026, the date of the snapshot's last UTC update. For live inventory, use the operating date in both date filters in `sql/reports.sql`.

| Measure | Result | Interpretation |
| --- | ---: | --- |
| Active batches | 1,500 | 227,344 units across seven categories |
| Below reorder point | 130 | Stock is strictly below the batch threshold |
| Past expiry | 227 | Expiry date is earlier than April 4 |
| Due in 0 to 7 days | 203 | Expiry date is April 4 through April 11 inclusive |

The largest shortfall among low-stock, in-date batches is BATCH1059 (Seafood_Item_1059, FreshFarm). It has 11 units against a threshold of 49. The 38-unit gap measures the amount needed to reach that threshold. The latest-prediction report gains rows when the functions record predictions. The CSV contains batch-level estimates but supplies no prediction event history.

The original repository supplied the schema, RLS policies, web client, example data and prediction calculations. This submission adds explicit API privileges, query indexes, expiry-date handling for new and existing inventory, atomic prediction persistence, reproducible CSV loading, analytical SQL and verification. The source baseline is commit `596e0053342c1925c0f24108e25d5f803f3c2bbd` in [helibeb/warehouse_prediction_system](https://github.com/helibeb/warehouse_prediction_system).
