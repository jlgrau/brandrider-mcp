# BrandRider MCP Server - Domain & Trademark Checker

**Date de création** : 2026-05-17
**Dernière modification** : 2026-05-17

An official Model Context Protocol (MCP) server for BrandRider.io. This server enables LLMs (like Claude Desktop, Cursor, Windsurf, etc.) to perform real-time domain availability checks and search for intellectual property trademarks across multiple jurisdictions.

---

## 🌟 Features

- **🌐 Domain Check (`check_domain_availability`)**: Verify if domain names are available for registration instantly. If taken, retrieves Whois info (expiration date, registrar, DNS). If available, provides a direct purchase link.
- **🛡️ Trademark Check (`check_trademark`)**: Search for trademark registrations and conflicts across **France (INPI)**, **Europe (EUIPO)**, and **World (WIPO)** collections.
- **🔗 Smart Cross-Promotion**: The server guides the AI to automatically prompt the user to protect their trademark after checking a domain name, and vice-versa.
- **⚡ High Performance**: Direct integration with BrandRider's high-speed cloud infrastructure hosted on Azure.

---

## 🛠️ Configuration & Installation

To use this server in your favorite LLM client, add the following configuration block:

### 1. Claude Desktop (`claude_desktop_config.json`)

Add this configuration to your configuration file:

```json
{
  "mcpServers": {
    "brandrider-mcp": {
      "url": "https://brandviewer-mcp-hre5cqghe0chfwcq.northeurope-01.azurewebsites.net/runtime/webhooks/mcp"
    }
  }
}
```

### 2. Cursor / Windsurf
Add a new **SSE** connection in your MCP settings panel:
- **Name**: `brandrider-mcp`
- **URL**: `https://brandviewer-mcp-hre5cqghe0chfwcq.northeurope-01.azurewebsites.net/runtime/webhooks/mcp`

---

## 💬 Example Prompts

Here are some prompts you can use to test the server:
- *"Is the domain name 'myawesomebrand' available in .com and .io?"*
- *"Check if there are any trademark registrations for 'pepsi' in France or Europe."*
- *"Can you see if 'itech4net' is registered as a trademark or has an available domain?"*

---

## 📄 License

This configuration and documentation repository is licensed under the **MIT License**. The underlying BrandRider API and engine are proprietary services.

Copyright (c) 2026 ITech4net SAS. All rights reserved.
