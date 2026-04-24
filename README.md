# SmartSegments MCP Server

<div align="center">
  <img src="https://smartsegments.ai/wp-content/uploads/2021/03/SmartSeg_Colour_White_Logo_01.svg" alt="SmartSegments Logo" width="100"/>
  <br/>
  <h3>Connect Claude and AI Assistants to your SmartSegments Data Warehouse</h3>
  <p>Securely question, analyze, and query your customer metrics using natural language.</p>
</div>

---

## 📌 Overview

The **SmartSegments Model Context Protocol (MCP) Server** allows supported AI assistants (such as Claude Desktop, Gemini, Glama, and Smithery) to natively connect to the SmartSegments platform. Once connected, your assistant can investigate marketing performance, explore dimension models, and execute analytical read-only reporting queries—all while securely respecting your organizational access limits.

> **Security First**: This server uses standard **Google OAuth 2.0**. No API keys are needed! You authenticate directly with your Google Workspace account, and the server strictly acts only upon your identical granular BigQuery permissions.

## 🚀 Installation 

Since the SmartSegments MCP is a fully hosted Cloud Service, there is absolutely no code to pull or compile. 

### Claude Desktop

To add SmartSegments to your Claude Desktop App, open your `claude_mcp.json` file. 
*   **Mac**: `~/Library/Application Support/Claude/claude_desktop_config.json`
*   **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

Add the following block to your `mcpServers` configuration:

```json
{
  "mcpServers": {
    "smartsegments": {
      "url": "https://mcp.smartsegments.ai",
      "oauth": {
        "enabled": true
      }
    }
  }
}
```

### Prompting Claude

Once saved, **restart Claude Desktop**. Upon your first prompt attempting to use Data, Claude will automatically open a browser window for you to sign in with your SmartSegments-enabled Google Account.

Example prompts you can try:
* _"What models are available to me in the SmartSegments MCP dataset?"_
* _"Explain the column descriptions of the `rpt_bookings` table."_
* _"List the top 5 venues by performance according to the available dimensions."_

## 🛠️ Infrastructure & Support

This public repository acts as the public issue tracker and documentation hub for the SmartSegments MCP service.

* **Privacy Policy**: Read our Data & Privacy policy [here](PRIVACY_POLICY.md).
* **Terms of Service**: Read our terms [here](TERMS_OF_SERVICE.md).
* **Bug Reports**: If you experience generic query errors or connection drops, please [open an issue](issues) directly in this GitHub repository.

---
© 2026 SmartSegments. All Rights Reserved.
