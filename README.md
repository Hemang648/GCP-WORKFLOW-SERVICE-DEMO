# Load a CSV from Cloud Storage into BigQuery with Cloud Workflows

A hands-on practice project that uses a **Google Cloud Workflow** to load a CSV file from a **Cloud Storage (GCS)** bucket into a **BigQuery** table, with error handling and a run summary.

**Result:** 8,807 rows from `netflix_titles.csv` loaded into `workflow_usage.netflix_workflow`.

## Architecture

```
GCS bucket (netflix_titles.csv)
        |
        v
Cloud Workflows  --(BigQuery load job)-->  BigQuery table
   (runs as a dedicated service account)
```

## Prerequisites

- A Google Cloud project with billing enabled
- `gcloud` and `bq` CLI installed (or use Cloud Shell)
- A CSV file uploaded to a GCS bucket

## Configuration used

| Setting | Value |
|---|---|
| Project ID | `practice-515804` |
| Dataset | `workflow_usage` |
| Table | `netflix_workflow` |
| Source file | `gs://dataproc_start_storage/netflix_titles.csv` |
| Region | `asia-south1` |
| Service account | `practice@practice-515804.iam.gserviceaccount.com` |

Replace these with your own values if you reuse the project.

## Step 1: Set variables and enable APIs

```bash
PROJECT_ID=practice-515804
SA=practice@practice-515804.iam.gserviceaccount.com
REGION=asia-south1

gcloud config set project $PROJECT_ID
gcloud services enable workflows.googleapis.com bigquery.googleapis.com
```

## Step 2: Create the service account (skip if it exists)

The workflow runs as a **service account**: a non-human identity that holds only the permissions the workflow needs. Using a dedicated account (instead of the default Compute Engine one) follows the principle of least privilege.

### Option A: gcloud CLI

```bash
gcloud iam service-accounts create practice \
  --display-name="Workflow practice SA" \
  --description="Runs the GCS to BigQuery load workflow"
```

The email of the new account is built from the name and project ID:

```
practice@practice-515804.iam.gserviceaccount.com
```

Confirm it exists:

```bash
gcloud iam service-accounts list
```

### Option B: Google Cloud Console

1. Open **IAM & Admin** > **Service Accounts**
2. Click **Create service account**
3. Enter a name (for example `practice`). The service account ID and email are filled in automatically
4. Optionally add a description, then click **Create and continue**
5. Skip the optional role grants here (roles are granted in Step 3) and click **Done**
6. Copy the email shown in the list. It is used in the `--service-account` flag at deploy time

### Allow yourself to attach it to the workflow

The person deploying the workflow needs permission to "act as" the service account. Project Owners already have this. Otherwise grant it:

```bash
gcloud iam service-accounts add-iam-policy-binding $SA \
  --member="user:YOUR_EMAIL@example.com" \
  --role="roles/iam.serviceAccountUser"
```

### Notes

- Do **not** create or download a JSON key for this account. Cloud Workflows uses the attached service account directly, so no key file is needed.
- If you ever do download a key, never commit it to GitHub.
- The account must exist before you deploy, otherwise `gcloud workflows deploy` fails.

## Step 3: Grant permissions to the service account

```bash
# Create BigQuery load jobs
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$SA" --role="roles/bigquery.jobUser"

# Create and overwrite the table
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$SA" --role="roles/bigquery.dataEditor"

# Write workflow logs
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$SA" --role="roles/logging.logWriter"

# Read the CSV from the bucket
gcloud storage buckets add-iam-policy-binding gs://dataproc_start_storage \
  --member="serviceAccount:$SA" --role="roles/storage.objectViewer"
```

Verify the bucket grant:

```bash
gcloud storage buckets get-iam-policy gs://dataproc_start_storage
```

## Step 4: Create the BigQuery dataset

A load job creates the table but **not** the dataset. The dataset location must match the bucket location.

```bash
bq mk --dataset --location=$REGION $PROJECT_ID:workflow_usage
```

## Step 5: Workflow template (`workflow.yaml`)

```yaml
main:
  steps:
    - init:
        assign:
          - project_id: ${sys.get_env("GOOGLE_CLOUD_PROJECT_ID")}
          - dataset_id: "workflow_usage"
          - table_id: "netflix_workflow"
          - gcs_uri: "gs://dataproc_start_storage/netflix_titles.csv"
          - location: "asia-south1"   # match your dataset/bucket region

    - load_csv_to_bigquery:
        call: googleapis.bigquery.v2.jobs.insert
        args:
          projectId: ${project_id}
          body:
            jobReference:
              location: ${location}
            configuration:
              load:
                sourceUris:
                  - ${gcs_uri}
                destinationTable:
                  projectId: ${project_id}
                  datasetId: ${dataset_id}
                  tableId: ${table_id}
                sourceFormat: "CSV"
                skipLeadingRows: 1              # skip the header row
                autodetect: true                # infer schema (use an explicit schema in production)
                allowQuotedNewlines: true       # handles multi-line quoted text fields
                writeDisposition: "WRITE_TRUNCATE"  # use WRITE_APPEND to add rows instead
        result: load_job

    - check_for_errors:
        switch:
          - condition: ${"errorResult" in load_job.status}
            raise: ${load_job.status.errorResult}

    - return_summary:
        return:
          state: ${load_job.status.state}
          rows_loaded: ${load_job.statistics.load.outputRows}
          destination: ${project_id + "." + dataset_id + "." + table_id}
```

## Step 6: Deploy

```bash
gcloud workflows deploy csv-to-bq \
  --source=workflow.yaml \
  --location=$REGION \
  --service-account=$SA
```

## Step 7: Run

```bash
gcloud workflows run csv-to-bq --location=$REGION
```

Expected output:

```json
{
  "destination": "practice-515804.workflow_usage.netflix_workflow",
  "rows_loaded": "8807",
  "state": "DONE"
}
```

## Step 8: Verify in BigQuery

```bash
bq query --use_legacy_sql=false \
  'SELECT COUNT(*) AS total_rows FROM `practice-515804.workflow_usage.netflix_workflow`'
```

## How the workflow works

The workflow is a sequence of four steps. Each step does one job and passes its result to the next.

```
main
 └─ steps
     1. init                 → set variables
     2. load_csv_to_bigquery → call the BigQuery API to run a load job
     3. check_for_errors     → fail the workflow if the job had an error
     4. return_summary       → return the result
```

- `main` is the entry point. Every workflow must have one.
- `steps` is a list that runs in order, top to bottom.
- Each step has a unique name (like `init`) and one action inside it (`assign`, `call`, `switch`, `return`).

### Step 1: `init` (assign)

`assign` creates variables that are reused later, so values aren't hardcoded in several places.

- `${ ... }` is an **expression**. Anything inside it is evaluated rather than treated as plain text.
- `sys.get_env("GOOGLE_CLOUD_PROJECT_ID")` is a built-in function that reads an environment variable. Cloud Workflows sets this one automatically to the project the workflow runs in.
- `dataset_id`, `table_id`, `gcs_uri` and `location` are plain strings set by you.

### Step 2: `load_csv_to_bigquery` (call)

```yaml
call: googleapis.bigquery.v2.jobs.insert
```

`call` runs a function. This one is a **connector**: a built-in wrapper around the BigQuery REST API method `jobs.insert`, which starts a BigQuery job. Workflows handles authentication using the workflow's service account.

`args` are the inputs to the call:

- `projectId` is the project that runs and is billed for the job.
- `body` is the job definition sent to BigQuery.

| Field inside `body` | What it does |
|---|---|
| `jobReference.location` | Where the job runs. It must match the dataset and bucket region. |
| `configuration.load` | Says this is a **load job** (as opposed to a query or copy job). |
| `sourceUris` | The GCS file(s) to read. It's a list, so you can add several files or use a wildcard like `gs://bucket/*.csv`. |
| `destinationTable` | The project, dataset and table to write into. |
| `sourceFormat: "CSV"` | Tells BigQuery how to parse the file. |
| `skipLeadingRows: 1` | Ignores the header row so column names aren't loaded as data. |
| `autodetect: true` | BigQuery infers column names and types from the file. |
| `allowQuotedNewlines: true` | Allows line breaks inside quoted fields (for example, long descriptions). |
| `writeDisposition` | What to do if the table already has data (see below). |

`writeDisposition` options:

- `WRITE_TRUNCATE` replaces the table contents on each run.
- `WRITE_APPEND` adds rows to the existing data.
- `WRITE_EMPTY` fails if the table already has data.

`result: load_job` saves the API response into a variable called `load_job` so later steps can read it. `jobs.insert` waits for the job to finish, so by the time the next step runs, the load is complete (successfully or not).

### Step 3: `check_for_errors` (switch + raise)

```yaml
switch:
  - condition: ${"errorResult" in load_job.status}
    raise: ${load_job.status.errorResult}
```

This works like an if-statement:

- `switch` holds a list of conditions.
- `"errorResult" in load_job.status` checks whether the key `errorResult` exists in the job's status object.
- If it does, `raise` stops the workflow and marks the execution as **failed**, passing along the error details.
- If it doesn't, nothing happens and the workflow moves to the next step.

This step matters because BigQuery can return a normal HTTP 200 response even when the load job itself failed (for example, an `Access Denied` on the GCS file). Without this check, the workflow could report success on a failed load.

### Step 4: `return_summary` (return)

`return` ends the workflow and sets its output:

- `state` is the job state, `DONE` on completion.
- `rows_loaded` is read from the job statistics.
- `destination` joins the project, dataset and table with `+` to build the full table name.

### Syntax quick reference

- `${...}` evaluates an expression, and `+` joins strings.
- Dot notation (`load_job.status.state`) reads nested values from an object.
- Step names must be unique.
- Indentation matters. YAML uses spaces, not tabs, and a wrong indent is the most common cause of deploy errors.

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `404 Not found: Dataset` | Dataset does not exist | Run Step 4 |
| `Access Denied: File gs://...` | Service account cannot read the bucket | Grant `roles/storage.objectViewer` on the bucket (Step 3), wait a minute or two, and re-run |
| `403` on job creation | Missing `bigquery.jobUser` | Grant the role at project level |
| Location mismatch error | Dataset and bucket in different regions | Recreate the dataset in the bucket's region and match `location` in the YAML |
| Bad row / parse errors | Malformed CSV rows | Add `maxBadRecords: 10` under `load` |

## Ideas for next steps

- Define an explicit schema instead of `autodetect`
- Schedule the workflow with **Cloud Scheduler**
- Trigger it automatically with **Eventarc** when a new file lands in the bucket
- Add a data quality check step after the load

## Security notes

- Never commit service account key files (`*.json`) or `.env` files
- Use a dedicated service account with only the roles above (least privilege)