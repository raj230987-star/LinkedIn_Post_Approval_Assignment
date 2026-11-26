# LinkedIn Post Approval Workflow using n8n

## Assignment – Week 4, Day 2

### Project Overview

This project demonstrates an AI-powered LinkedIn post generation and human approval workflow using n8n. The workflow generates professional LinkedIn posts, reviews and improves the content, and sends it through Gmail for human approval. Only approved posts are saved to Google Sheets.

### Objectives

- Automate LinkedIn content generation using AI.
- Implement separate Writer and Reviewer AI Agents.
- Implement human-in-the-loop approval.
- Store only approved content in Google Sheets.
- Prevent rejected content from being saved.

### Tools and Technologies

- n8n – Self-hosted workflow automation
- OpenAI Chat Model
- Gmail API
- Google Sheets API
- Google OAuth 2.0
- Hostinger VPS
- Git and GitHub

### Workflow Architecture

```mermaid
flowchart TD
    A[On Form Submission] --> B[Writer Agent]
    B --> C[Reviewer Agent]
    C --> D[Gmail Approval]
    D --> E{Check Approval}
    E -->|True| F[Save Approved Post - Google Sheets]
    E -->|False| G[End Workflow]
    H[OpenAI Chat Model] -.-> B
    I[OpenAI Chat Model] -.-> C
```

### Workflow Implementation

1. **Form Trigger:** Collects the LinkedIn post topic through a web form.
2. **Writer Agent:** Generates a professional LinkedIn post with an engaging hook, relevant content, CTA and hashtags.
3. **Reviewer Agent:** Evaluates the hook, clarity and CTA, then improves the content.
4. **Gmail Approval:** Sends the reviewed post with Approve and Decline buttons and waits for a response for up to one day.
5. **IF Node:** Checks the Boolean approval response.
6. **Google Sheets:** Saves the approved post with Date, Topic, Final Post and Status.

### Google Sheets Structure

| Date | Topic | Final Post | Status |
|---|---|---|---|
| 2026-11-26 | AI and IoT in Smart Port Operations | AI-generated and reviewed content | Approved |

### Testing

| Test Scenario | Expected Result | Status |
|---|---|---|
| Form Submission | Topic received successfully | Passed |
| Writer Agent | LinkedIn post generated | Passed |
| Reviewer Agent | Improved post generated | Passed |
| Gmail Approval | Approval email received | Passed |
| Approve Scenario | True branch executed and post saved | Passed |
| Reject Scenario | False branch executed | Passed |

### Setup Instructions

1. Import the workflow JSON into n8n.
2. Configure OpenAI, Gmail and Google Sheets credentials.
3. Create a Google Sheet with the required four columns.
4. Configure the recipient email address and spreadsheet details.
5. Execute the workflow and submit a topic.
6. Approve or decline the generated LinkedIn post.

### Security

- API keys and OAuth credentials are managed through the n8n credential store.
- Human approval is required before saving content.
- Rejected posts are not intended to be stored.
- The workflow does not automatically publish posts on LinkedIn.

### Learning Outcomes

- Multi-agent AI workflow development
- Human-in-the-loop automation
- Gmail approval integration
- Conditional branching using IF nodes
- Google Sheets integration
- Workflow testing and deployment

### Conclusion

This project demonstrates how AI agents and human approval can be combined to create a controlled content generation workflow using n8n.

### Developed By

Rajesh B

Generative AI Learning Program – Social Eagle

Week 4 – Day 2 Assignment