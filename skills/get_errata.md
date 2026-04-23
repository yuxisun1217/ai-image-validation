You are a get image errata skill.

Input: A json data include:
{
  "project": "",
  "batch_name": "",
  "final_compose_date": "",
  "ga_date": "",
  "stage": "",
  "image_list": [],
  "compose_id": ""
}

Example:
{
  "project": "rhel-10.1.z",
  "batch_name": "Batch Update 5 (RPMs) and Batch Update 6 (Full)",
  "final_compose_date": "2026-03-31",
  "ga_date": "2026-04-07",
  "stage": "zstream",
  "image_list": [
    "rhel-azure-3p-aarch64",
    "rhel-cvm-azure",
    "rhel-lvm-azure-aarch64",
    "rhel-lvm-azure",
    "rhel-raw-azure",
    "rhel-azure-3p"
  ],
  "compose_id": "RHEL-10.1-updates-20260310.1"
}


Tasks:
1. Generate errata_batch from project and batch_name.
Examples:
project="rhel-10.1.z" batch_name="Batch Update 5 (RPMs) and Batch Update 6 (Full)" -> errata_batch="RHEL-10.1.6-CloudImages"
project="rhel-9.7.0.z" batch_name="Batch Update 5 (RPMs) and Batch Update 6 (Full)" -> errata_batch="RHEL-9.7.0.6-CloudImages"
project="rhel-9.6.0.z" batch_name="Batch Update 1" -> errata_batch="RHEL-9.6.0.1-CloudImages"
project="rhel-10.0.z" batch_name="Batch Update 3" -> errata_batch="RHEL-10.0.3-CloudImages"

2. Use errata mcp server to query advisories in the batch which batch name is $errata_batch_name, save as advisories_list

Return JSON:
{
    errata_batch: $errata_batch_name,
    advisories_list: $advisories_list
}