# BrandRider MCP Server

An MCP server maintained by [BrandRider](https://www.brandrider.io) that lets AI assistants check domain name availability and search trademark registrations in real time.

The server queries authoritative sources for trademarks (INPI for France, EUIPO for Europe, WIPO for World) and live registrar/Whois data for domains, helping users assess whether a brand name is available before launching it.

---

## Features

- **`check_domain_availability`** — Check whether a domain name is available for registration. Returns availability status, Whois details (registrar, expiration, nameservers) when taken, or a registration link when available.
- **`check_trademark`** — Search trademark registrations and potential conflicts across **France (INPI)**, **Europe (EUIPO)**, and **World (WIPO)** collections.

After each check, the server suggests the complementary check (domain ↔ trademark) so users can verify both legal and technical availability of a brand name.

---

## Requirements

- An MCP-compatible client supporting remote servers over Streamable HTTP (Claude.ai, Claude Desktop, Cursor, Windsurf, and others).
- An internet connection.
- **No BrandRider account required** — the MCP service is publicly accessible.

---

The server is hosted at: `https://mcp.brandrider.io/mcp`

**Transport:** Streamable HTTP

---

## Installation

### Claude.ai / Claude Desktop

1. Open **Settings** → **Connectors** → **Add custom connector**
2. Paste the URL: `https://mcp.brandrider.io/mcp`
3. Save and enable the connector for your conversations

### Cursor / Windsurf

In your MCP settings, add a new **Streamable HTTP** connection:

- **Name**: `brandrider`
- **URL**: `https://mcp.brandrider.io/mcp`

### Other clients

Any MCP client that supports remote servers over Streamable HTTP can connect to the same URL. Refer to your client's documentation for the exact configuration steps.

---

## Tools

### `check_domain_availability`

Check whether a domain name is available for registration.

**Parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `domain_or_brand` | string | yes | The brand name or fully qualified domain name to check (e.g., `mybrand`, `mybrand.com`, `example.fr`, `startup.io`). Between 3 and 253 characters. |

**Annotations:** `readOnlyHint: true`, `openWorldHint: true`

---

### `check_trademark`

Search trademark registrations across one or more jurisdictions.

**Parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `brand_name` | string | yes | The brand name to search for. Do not include domain extensions like .com. |

**Annotations:** `readOnlyHint: true`, `openWorldHint: true`

---

## Example prompts

- *"Is the domain `myawesomebrand.com` available?"*
- *"Check if there are any trademark registrations for `pepsi` in France or Europe."*
- *"I want to launch a brand called `lumino` — check both domain and trademark availability."*
- *"What about `acme` as a brand name? Domain and trademarks worldwide."*

---

## Privacy & data handling

Search queries (domain names and trademark terms) are logged for service quality monitoring and abuse prevention. No personal data is collected by the MCP server itself.

For full details on data processing by BrandRider, see:

- [Legal notice](https://www.brandrider.io/legal-notice.html)
- [Terms of use](https://www.brandrider.io/terms-of-use.html)

The BrandRider service operates under GDPR (EU Regulation 2016/679). Data is hosted in the European Union (Ireland) on Microsoft Azure infrastructure.

---

## About BrandRider

[BrandRider](https://www.brandrider.io) is a web service for visualizing brand names with customizable styles, exporting them as SVG, and checking their availability as domains and trademarks.

The MCP server is a wrapper around BrandRider's public API, designed to make these checks accessible from any AI assistant.

---

## Support

- Website: [https://www.brandrider.io](https://www.brandrider.io)
- Issues: please use this repository's issue tracker
- Operator: iTech4net SAS

---

## License

This MCP server code is licensed under the [MIT License](./LICENSE).

The underlying BrandRider API and the BrandRider web application are proprietary services operated by **iTech4net SAS**. Use of the API through this MCP server is subject to BrandRider's [terms of use](https://www.brandrider.io/terms-of-use.html).

© 2026 iTech4net SAS.
