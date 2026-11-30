# 🛒 Dolly Carton

[![codecov](https://codecov.io/gh/agrc/dolly-carton/branch/main/graph/badge.svg)](https://codecov.io/gh/agrc/dolly-carton)

Automated pipeline for syncing SGID data in internal to ArcGIS Online

Production currently runs from the [AGOL Forklift pallet](https://github.com/agrc/warehouse/blob/main/sgid/~AGOLPallet.py) on a Windows server. Dolly uses ArcPy there to project internal data to Web Mercator with Esri's `NAD_1983_To_WGS_1984_5` transformation before uploading it to AGOL.

The ArcPy/Forklift implementation is a temporary workaround for the coordinate-transformation issue documented in [issue #43](https://github.com/agrc/dolly-carton/issues/43). The long-term plan is to replace this workaround and return Dolly to a GCP Cloud Run task once a suitable transformation is validated.

## What it does

1. Determines which tables have changed by comparing per-table hashes from `SGID.Meta.ChangeDetection` with previously stored hashes in Firestore (staging/prod) or dev mocks (dev)
2. Creates file geodatabases containing only the changed tables for service updates (in batches of 20) and a separate one for each newly published service
3. Publishes new feature services or updates existing ones in ArcGIS Online
4. Persists the new table hashes only after a successful publish/update so failed tables are retried on the next run

### Change Detection

Change detection is done at the table level using the `hash` column in `SGID.Meta.ChangeDetection`.

Production:

- A Firestore document maintains a map of table names to their last successfully published hash.
- Current hashes are queried; any mismatch (or missing entry) marks the table for processing.
- After a table finishes successfully its hash is written back; failed tables are left untouched and will be retried next run.

Dev / Staging:

- The file `src/dolly/dev_mocks.json` contains an `updated_tables` list that simulates which tables have “changed”. Deterministic fake hashes (e.g. `dev-hash-0`) are generated for testing logic.
- The firestore document is updated with fake hashes. In dev this happens in the firestore emulator.

CLI override:

- You can bypass automatic change detection with `--tables` to force specific tables to process. Their current hashes are then stored (staging/prod) after success.

Firestore structure (staging/prod):

```
Collection: dolly-carton
	Document: state
		{
			"sgid.society.cemeteries": "abc123",
			"sgid.transportation.roads": "def456",
			...
		}
```

Only successfully processed tables advance their stored hash. After a spatial
feature layer update, Dolly submits an asynchronous spatial-index rebuild and
advances the hash once ArcGIS returns a valid job URL. Dolly does not wait for
or verify completion, so a later rebuild failure will not trigger a retry.
Standalone tables do not need a spatial-index rebuild.

## Setup

The dev container supports development and CI but does not include ArcPy. ArcPy-dependent projection and FGDB operations require the Windows ArcGIS runtime and are verified on the Forklift host, not in CI. Cloud Run deployment is deferred until Dolly no longer requires ArcPy.

`pip install -e .[tests]`
`npm i -g firebase-tools`
`firebase emulators:start --only firestore --project demo-test`

Open project in VS Code and select "Reopen in Container"

### Configuration

Create `src/dolly/secrets/secrets.dev.json` based on `src/dolly/secrets/secrets_template.json`

## Usage

Dolly writes temporary files to the `output` directory in its working directory
and clears its contents at the start of each run. Run it from a writable
directory where that cleanup is safe; Docker uses `/app/output`.

```bash
# Process all changed tables
dolly

# Process specific tables
dolly --tables "sgid.society.cemeteries,sgid.boundaries.municipalities"

# Clean up the AGOL items created by the `dolly` command in the dev environment (both local and the dev GCP project). This is useful for resetting your AGOL state between runs.
dolly-cleanup-dev-agol
```

### Manually running production environment locally

Assuming that you have a `secrets.prod.json` file.

```bash
APP_ENVIRONMENT=prod dolly --tables sgid.environment.deqmap_lust,sgid.environment.tankpst,sgid.environment.uicfacility
```

## Development

### Slack summary message testing

Use scripts/post_slack_summary_test_messages.py to post a set of Slack messages that exercise the full range of summary content (success, table errors, global errors, and empty runs). The script uses the real Dolly summary builder and your configured SLACK_WEBHOOK_URL from secrets to send the messages, so point it at a test channel.

## App Environments

`APP_ENVIRONMENT` is an indicator of what environment the code is running in. This is set in the Dockerfile or Github Actions.

- `dev`: Development environment (local)
- `staging`: Staging environment
- `prod`: Production environment, currently run by Forklift on the Windows ArcGIS host
