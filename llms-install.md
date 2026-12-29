# Cline installation instructions

TheySaid is a hosted remote MCP server. Do not build, clone, or run a local server.

1. Add the following MCP server configuration in Cline:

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

2. Do not add an API key, bearer token, static client ID, client secret, or custom authorization header.
3. Start the OAuth flow. Sign up or sign in to TheySaid and complete workspace onboarding.
4. Verify with: `Using TheySaid, list my projects.`
5. Optional planning check: `Using TheySaid, help me plan a usability test for https://www.theysaid.io.`

Launching an AI usability test spends workspace AI-tester runs. Do not launch during installation verification.
