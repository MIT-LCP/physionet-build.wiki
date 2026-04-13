# BigQuery Intro

## Getting Access

To gain access to our datasets on Google BigQuery, please send an email to mimic-support@physionet.org with the following details:

- Your "credentialed" email address
- Your Google/gmail address, if different from the one above.

We will aim to respond to your request within 1 week.

Permissions for BigQuery are managed through the "lcp-members@physionet.org" Group. Once you are added to the group, you will be able to access the data on Google BigQuery.

---

## Setting up a project

To use Google Cloud resources, you also require a Google Project, which is used to manage your personal resources and billing. To set up a Google Project:

- Go to the Google Cloud Console: https://console.cloud.google.com
- Once you are added to the "lcp-members@physionet.org" group you will have access to the **lcp-internal** project. Search for lcp-internal in the explorer section and click the pin button to add it to your explorer view. Since you will be using lcp-internal to pay for queries you shouldn't need to enter any credit card information.

---

## Finding the data on BigQuery

Once you have accessed lcp-internal, you will need to find the dataset/s on BigQuery. You will first need to navigate to the lcp-internal project.

At the moment there are two different web interfaces to BigQuery: the "classic" interface and the "new" interface.

### Using the new interface

- Navigate to: https://console.cloud.google.com/bigquery
  - In the left sidebar, there will be a button saying **"+ADD DATA"**. Click it and pin the project **"physionet-data"**. If you do not see the project "physionet-data", then try using the classic interface instead.
  - You should now see the PhysioNet datasets in the left sidebar.
  - If you don't have access to a particular dataset, no information will be displayed when you click on the dataset name (and you may see a spinning circle icon).
  - If you cannot add the project **"physionet-data"**, please access it through this link: https://console.cloud.google.com/bigquery?project=physionet-data&page=dataset

### Using the classic interface

- Navigate to: https://bigquery.cloud.google.com
  - In the left sidebar and in the URL, you will see the name of your current project. This project is important because it is the project that will be billed.
  - Next to the current project, you will see a small arrow pointing downward. Click it, and select **"Switch to project"** from the dropdown menu.
  - If you see "physionet-data", click it to add it to your left sidebar. If you don't see "physionet-data", click on **"Display projects..."** and type **"physionet-data"** manually.
  - You should now see the PhysioNet datasets in the left sidebar.

---

## Running queries

From the lcp-internal project you should now be able to run queries on the physionet-data project. For example you can try a query such as this:

```sql
SELECT *
FROM `physionet-data.mimiciii_clinical.icustays`
WHERE icustay_id < 200100
ORDER BY icustay_id
```

---

## Examples

You can find examples on how to integrate Python and R with BigQuery at:
https://github.com/GoogleCloudPlatform/healthcare/tree/master/datathon/mimic_eicu/tutorials