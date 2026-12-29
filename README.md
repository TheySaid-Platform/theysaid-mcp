# TheySaid MCP

Official remote MCP server for TheySaid customer research and AI usability testing.

## What it does

- Search customer feedback, responses, contacts, and transcripts.
- Analyze research projects, compare trends, and generate charts.
- Plan AI usability tests on public websites, public Figma prototype URLs, or uploaded designs.
- Launch approved tests and review prioritized findings with supporting evidence.

## Connect

TheySaid is hosted remotely. No package installation, local server, API key, or client secret is required.

- **Endpoint:** `https://ai.theysaid.io/api/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth with dynamic client registration or client ID metadata documents
- **Account:** self-serve TheySaid sign-up or sign-in, followed by workspace onboarding

### Cline and other MCP clients

Add this server configuration, then complete the OAuth flow when prompted:

```json
{
  "mcpServers": {
    "theysaid": {
      "type": "streamable-http",
      "url": "https://ai.theysaid.io/api/mcp"
    }
  }
}
```

For Cline one-click installation, give Cline this README and ask it to configure the remote MCP server exactly as shown. Do not add authorization headers or credentials manually.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=theysaid&config=%7B%22url%22%3A%22https%3A%2F%2Fai.theysaid.io%2Fapi%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

## Verify

After connecting and completing onboarding, ask:

> Using TheySaid, list my projects.

A correct response lists projects in the connected TheySaid organization, or an empty list for a new organization.

To test planning without launching, ask:

> Using TheySaid, help me plan a usability test for https://www.theysaid.io.

Review the proposed plan. Launching spends AI-tester runs; do not launch unless you intend to run one.

## Data and permissions

Tools act only on the connected user's TheySaid organization and role. Read-only research tools do not change projects. Design uploads, project edits, test launches, exports, and recruiting actions can change data or consume workspace credits; review each confirmation before approving it.

## Links

- [Product](https://www.theysaid.io)
- [MCP documentation](https://doc.clickup.com/9006006330/d/h/8cctg1u-4951/9a7f98d5584aeef)
- [Security](https://www.theysaid.io/security)
- [Privacy policy](https://www.theysaid.io/privacy)
- [Terms](https://www.theysaid.io/terms)
- [Support](https://www.theysaid.io/contact)

This repository contains public setup documentation and plugin metadata only. TheySaid's hosted application and MCP server implementation are proprietary; the documents and metadata in this repository are MIT-licensed.
