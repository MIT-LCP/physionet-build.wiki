# Google Cloud

## Instructions for external organizers (datathons and classes)

### Overview

MIMIC-III and eICU are available on Google Cloud. Google works in **projects** and **groups**: Google Groups control user access, and projects are used to provision Google resources (e.g. BigQuery).

> **NOTE: All database access will be removed at the end of the datathon.**

### Setup instructions

1. Create or use a Google email address
2. Create a Google Group for the event at https://groups.google.com/
   - Only Managers and Owners can post
   - Only invited users can join
   - **Do not invite participants yet** — invite organizers first and grant them **Manager** or **Owner** permissions
3. Log into the Google Cloud Console: https://console.cloud.google.com/
4. Create a project: https://console.cloud.google.com/projectcreate
   - Project name cannot have capital letters or spaces
5. Add a billing account: https://console.cloud.google.com/billing/linkedaccount
6. Using IAM, add the Google Group with these roles: https://console.cloud.google.com/iam-admin/iam
   - ML Engine Developer
   - Storage Object Creator
   - Storage Object Viewer
   - Project Viewer
   - BigQuery User
   - BigQuery Job User

7. Create a Google Form for the DUA (MIMIC-III and eICU require a signed DUA): https://docs.google.com/forms/
   - DUA PDF: https://wiki-lcp.mit.edu/images/pdfs/DUA_Form.pdf
   - Grant all organizers access to the form
   - Send the form to participants — **only people who complete the DUA can be added to the group**

8. Email the MIT LCP team with the steps taken and request access to the BigQuery database

---

## Commands to enable services

```bash
USERS_GROUP=group@example.com
TEAM_PROJECT_ID=GCP_PROJECT

# Create a shared bucket
BUCKET_ID=${TEAM_PROJECT_ID}-shared-files
gsutil mb -p ${TEAM_PROJECT_ID} -c regional -l US-EAST4 gs://${BUCKET_ID}
gsutil iam ch group:${USERS_GROUP}:legacyBucketWriter gs://${BUCKET_ID}

# Enable required Google services
gcloud services enable deploymentmanager bigquery compute ml.googleapis.com --project ${TEAM_PROJECT_ID}
```

---

## Before the event

Organizers must add all participants (who completed the DUA) to the Google Group before the event. Without this, no one will have database access.

> **NOTE:** This tutorial assumes the organizer will cover project costs, or that Google credits will be provided.

**Useful links:**
- Create a project: https://cloud.google.com/resource-manager/docs/creating-managing-projects
- Add billing account: https://cloud.google.com/billing/docs/how-to/manage-billing-account
- Google Groups: https://support.google.com/groups/answer/2465464
- Add IAM roles: https://cloud.google.com/iam/docs/quickstart
- Health datathon from scratch: https://github.com/GoogleCloudPlatform/healthcare

---

## Instructions for LCP members

Once the organizer completes the steps above, use the admin console to add the Google Group to the **"Datathon Access - MIMIC/eICU"** group: https://admin.google.com/ac/home

---

## Instructions for external users

1. Ensure you are credentialed to use MIMIC-III or eICU
2. Create a Google project: https://console.cloud.google.com/projectcreate
3. Add a billing account: https://console.cloud.google.com/billing/linkedaccount
4. Request an invitation to the Google Group that controls BigQuery access

---

## Using R with GCP

Install dependencies:

```r
install.packages("bigrquery")
devtools::install_github("rstats-db/bigrquery")
```

Run a query:

```r
require("bigrquery")
datathonproject = 'name-of-your-gcp-project'

# Standard SQL (recommended)
query_exec(
  'SELECT ROW_ID, SUBJECT_ID FROM `physionet-data.mimiciii_demo.admissions` LIMIT 50',
  project = datathonproject,
  use_legacy_sql = FALSE
)
```

More info: https://db.rstudio.com/databases/big-query/

---

## Google Cloud FAQ

### RStudio: "No create permission in project"

The dataset name is incorrect. Change it to one the user has access to. For example, for the HST-953 2018 course, use `hst-953-2018`.

---

## Auditing

PhysioNet auditors can query who is running what (update the table name to match the date):

```sql
SELECT
  logName,
  resource.labels.project_id,
  protopayload_auditlog.authenticationInfo.principalEmail,
  protopayload_auditlog.requestMetadata.callerIp,
  protopayload_auditlog.servicedata_v1_bigquery.jobInsertRequest.resource.jobConfiguration.query.query,
  protopayload_auditlog.servicedata_v1_bigquery.jobCompletedEvent.job.jobStatistics.startTime,
  timestamp
FROM
  [physionet-auditing:audit_logs.cloudaudit_googleapis_com_data_access_20180918]
LIMIT 1000
```

---

## RStudio VM setup script

```bash
#!/bin/bash
apt-get update
apt-get -y install build-essential libssl-dev libcurl4-openssl-dev r-base gdebi-core

# Add default accounts
for i in 1 2 3 4 5; do
  useradd -m -d /home/analyst$i -s /bin/bash analyst$i
  echo -e "analyst$i\nanalyst$i" | passwd analyst$i
done

# Install R packages
Rscript -e "install.packages('devtools', repos='https://cran.rstudio.com')"
Rscript -e "install.packages('bigrquery', repos='https://cran.rstudio.com')"
Rscript -e "install.packages('readr', repos='https://cran.rstudio.com')"

# Download and install RStudio Server
wget -O /tmp/rstudio-server.deb https://download2.rstudio.org/rstudio-server-stretch-1.1.456-amd64.deb
gdebi -n /tmp/rstudio-server.deb
```

---

## Organizational PhysioNet Google account

There is an organizational Google account accessible at https://admin.google.com/. Only `@physionet.org` emails can log in. This is used to manage Google services for `alpha.physionet.org`. No billing account is attached to it.

## GCP account

The Google account `lcp@physionet.org` is used for all Google-related services.