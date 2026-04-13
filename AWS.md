# AWS

## Amazon S3

The scripts to control the shared private repositories are set in BRP2, in `/root/aws/`:

- `people.csv` — people granted access to S3 MIMIC CXR (Amazon canonical ID, email, date added)
- `people_cxr.py` — adds people from `people.csv`; outputs commands to be executed manually
- `EC2_access_grantees.txt` — people granted access to the MIMIC III EC2 instance (Amazon ID and email)

**Commands to download MIMIC CXR data from S3:**

```bash
aws s3 cp --request-payer requester s3://physionet-npds/mimic_cxr/version_0_2/RECORDS.gz /your/location/
aws s3 cp --request-payer requester s3://physionet-npds/mimic_cxr/version_0_2/images_0.tar /your/location/
aws s3 cp --request-payer requester s3://physionet-npds/mimic_cxr/version_0_2/images_1.tar /your/location/
# ... repeat for images_2.tar through images_f.tar
aws s3 cp --request-payer requester s3://physionet-npds/mimic_cxr/version_0_2/md5_checksums /your/location/
aws s3 cp --request-payer requester s3://physionet-npds/mimic_cxr/version_0_2/mimic-cxr-map.csv.gz /your/location/
aws s3 cp --request-payer requester s3://physionet-npds/mimic_cxr/version_0_2/reports.tar.gz /your/location/
```

---

## Amazon EC2

The current AMI zone is **US-WEST-2 (Oregon)**.

- DB user: `mimicuser`
- Ubuntu user password: `jLzPHmg4MLSA74K7` (locked by default — cannot authenticate via SSH)

Available tools (accessible via the ubuntu password):
- `https://<ip>/jupyter/`
- `https://<ip>/rstudio/`
- RStudio default port: `http://<ip>:8787`
- QueryBuilder (no limitations): `https://<ip>/`

> To access these websites, add port 443 to the network security group rules. Ports 22, 80, 443 and optionally 5432 should be open on the VPC.

**Copy the instance to another region:**

```bash
aws ec2 copy-image \
  --source-image-id $ami \
  --source-region us-west-2 \
  --region $toregion \
  --dry-run \
  --name "MIMIC-III v1.4" \
  --description "MIMIC-III is a database comprising detailed health-related data for over 40,000 ICU patients."
```

**Grant a user access to the AMI:**

```bash
aws ec2 modify-image-attribute \
  --image-id $ami \
  --launch-permission "{\"Add\":[{\"UserId\":\"$UID\"}]}"
```