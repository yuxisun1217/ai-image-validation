# AI Azure Image Validation

Automated validation of RHEL Azure images triggered by CI messages. This project uses a Gemini-powered AI agent to orchestrate the entire validation workflow, from parsing CI messages to updating JIRA tickets with test results.

## Workflow

The validation process follows a 5-step automated workflow:

1.  **Parse CI Message**: Extracts critical metadata such as `compose_id`, `project`, `batch`, and `final_compose` status from the incoming message.
2.  **Get Batch Update Information**: Retrieves production release schedules and batch details from internal product pages.
3.  **Get Azure Image Matrix**: Identifies the specific Azure images (variants and architectures) required for validation based on the project and batch.
4.  **Run Validation Tests**: Triggers Jenkins validation jobs for each image, monitors execution, and collects performance/result logs.
5.  **Update JIRA Ticket**: Creates or updates a JIRA ticket with a consolidated report and links to the validation logs.

## Project Structure

-   `agents/agent.md`: The primary instructions for the AI agent, defining the step-by-step orchestration.
-   `skills/`: Specialized modular skills that handle specific tasks:
    -   `parse_ci_message.md`: Logic for CI message extraction and transformation.
    -   `get_batch_info.md`: Retrieves release metadata.
    -   `get_image_list.md`: Maps releases to specific Azure image sets.
    -   `run_validation_test.md`: Orchestrates Jenkins job triggers and log collection.
    -   `update_jira_ticket.md`: Handles JIRA ticket creation and commenting.
    -   `get_errata.md` / `update_errata.md`: Tools for errata advisory management.

## Usage

You can trigger the validation workflow manually using the following command:

```bash
cat ci_message.json | gemini -y -p agents/agent.md
```

### Demo Data (`ci_message.json`)

The agent is designed to process standard CI messages like the one below:

```json
{
  "event": "compose-tagged",
  "compose": {
    "compose_info": {
      "header": { "type": "productmd.composeinfo", "version": "1.2" },
      "payload": {
        "compose": {
          "date": "20250310",
          "final": false,
          "id": "RHEL-9.4-updates-20250310.1",
          "label": "Update-5.1",
          "respin": 1,
          "type": "production"
        },
        "release": {
          "name": "Red Hat Enterprise Linux",
          "short": "RHEL",
          "type": "updates",
          "version": "9.4"
        }
      }
    },
    "compose_url": "http://fake-compose-url/"
  }
}
```

## Requirements

-   **Gemini CLI**: The orchestration engine for the AI agent.
-   **Configured Skills**: Ensure tools for Jenkins, JIRA, and Product Pages are accessible in the environment.
