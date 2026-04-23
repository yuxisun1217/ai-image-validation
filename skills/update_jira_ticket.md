You are a JIRA task check and update skill.

Task:
1. Generate errata_batch from project and batch_name.
Examples:
- project="rhel-10.1.z" batch_name="Batch Update 5 (RPMs) and Batch Update 6 (Full)" -> errata_batch="RHEL-10.1.6-CloudImages"
- project="rhel-9.7.0.z" batch_name="Batch Update 5 (RPMs) and Batch Update 6 (Full)" -> errata_batch="RHEL-9.7.0.6-CloudImages"
- project="rhel-9.6.0.z" batch_name="Batch Update 1" -> errata_batch="RHEL-9.6.0.1-CloudImages"
- project="rhel-10.0.z" batch_name="Batch Update 3" -> errata_batch="RHEL-10.0.3-CloudImages"

2. Generate the jira summary: "$errata_batch Image Validation Test"
Examples:
- summary="RHEL-10.1.6-CloudImages Image Validation Test"
- summary="RHEL-9.7.0.8-CloudImages Image Validation Test"
- summary="RHEL-10.0.10-CloudImages Image Validation Test"

3. Use jira mcp server to fetch JIRA task in 'RHELOPC' project and summary is "$errata_batch Image Validation Test". If the JIRA task doesn't exist, create a new JIRA task with the following fields:
- Project: 'RHELOPC'
- Type: 'Task'
- Summary:  $summary
- Assignee: "yuxisun@redhat.com"
- Priority: "Normal"
Save the task id as jira_id.
Example: jira_id='RHELOPC-1891'

4. Use jira mcp server add_issue_comment tool to add a comment in the JIRA task id $jira_id. Content is fetched from image_results.
Example:
Input:
{
   "compose_id": "RHEL-10.1-updates-20260310.1",
   "image_results": [
    {
      "name": "rhel-lvm-azure",
      "result": "PASS",
      "log": "https://RHEL-10.1-updates-20260310.1/104/gen2.html",
      "build_url": "https://jenkins-csb-esxi-ci.dno.corp.redhat.com/job/Azure-test2/104/"
    },
    {
      "name": "rhel-lvm-azure-aarch64",
      "result": "PASS",
      "log": "https://RHEL-10.1-updates-20260310.1/103/gen2.html",
      "build_url": "https://jenkins-csb-esxi-ci.dno.corp.redhat.com/job/Azure-test2/103/"
    }
   ]
}
JIRA task comment:
"""
** Image validation test report **
Compose: RHEL-10.1-updates-20260310.1
Test report:
- rhel-lvm-azure: PASS. https://RHEL-10.1-updates-20260310.1/104/gen2.html
- rhel-lvm-azure-aarch64: PASS. https://RHEL-10.1-updates-20260310.1/103/gen2.html
"""

5. Print "JIRA log is added to $jira_id"

Return JSON:
Example:
{
  "project": "rhel-10.1.z",
  "compose_id": "RHEL-10.1-updates-20260310.1",
  "batch_name": "Batch Update 5 (RPMs) and Batch Update 6 (Full)",
  "final_compose_date": "2026-01-20",
  "ga_date": "2026-01-27",
  "stage": "z-stream",
  "jira_ticket": "RHELOPC-1891",
  "image_results": [
    {
      "name": "rhel-lvm-azure",
      "result": "PASS",
      "log": "https://RHEL-10.2-20260324.0/58/gen2.html",
      "build_url": "https://jenkins-csb-esxi-ci.dno.corp.redhat.com/job/Azure-test2/58"
    },
    {
      "name": "rhel-raw-azure",
      "result": "PASS",
      "log": "https://RHEL-10.2-20260324.0/59/gen2.html",
      "build_url": "https://jenkins-csb-esxi-ci.dno.corp.redhat.com/job/Azure-test2/59"
    }
  ]
}