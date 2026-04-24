# Official Publishing Guide

This directory contains everything you need to push as a public repository for the SmartSegments MCP (named `SmartSegments/mcp-connector`, for example).

## Anthropic (Claude) Submission
Once you push this repository to GitHub (e.g., `https://github.com/SmartSegments/mcp-connector`), you can request inclusion in the official Anthropic directory by following these steps:

1. Go to the official Anthropic repository: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers).
2. Fork the repository.
3. In your Fork, enter the main folder and create a file in the appropriate directory (you can edit their JSON by adding `SmartSegments`). No code needs to be attached; Anthropic only requires the URL of your new GitHub repository.
4. Open a Pull Request titled: **"Add SmartSegments MCP Server"**.
5. In the PR description, paste the following text for the Anthropic reviewers:

```
### SmartSegments MCP Server
We are submitting the SmartSegments Connector.
- **Type**: Remote (SSE hosted via Cloud Run)
- **Repository**: https://github.com/SmartSegments/mcp-connector
- **Authentication**: Strict Google OAuth 2.0 (User Impersonation)
- **Description**: Exposes BigQuery data models securely via Natural Language for authenticated workspace owners.

All privacy policies and installation instructions are provided in the source repository.
```

## Smithery / Glama Submission
For open marketplaces like _Smithery_ or _Glama_, the procedure does not require a manual Pull Request.
You just need to:
1. Log in with your GitHub account on their dashboards (e.g., `smithery.ai`).
2. Select **"Add Server"** or **"Submit Repository"**.
3. Choose the repository `SmartSegments/mcp-connector` from the dropdown. They will automatically process the `README.md` file for SEO indexing and graphics!
