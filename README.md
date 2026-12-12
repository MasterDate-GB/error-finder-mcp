# Celigo Error Finder MCP

A read-only MCP server that finds open errors across your integrator.io account.
Claude lists the flows with errors, explains each error, and recommends a fix
with a confidence level. It never retries, resolves or edits anything.

## Layout

```text
dist/                 template ZIP to install
integrations/         integration and its two tools
mcp-servers/          MCP server definition
exports/              lookups that call the integrator.io API
scripts/              error grouping script
connections/          integrator.io API connection
```

## Install

1. Download `dist/celigo-error-finder-mcp.zip`.
2. In integrator.io, go to **AI Studio > MCP servers** and upload the ZIP.
3. Create or reuse your Celigo APIs connection.
4. Click **Install**.
5. Enable the MCP server and copy its URL.
6. In Claude, click your profile and select **Plugins**.
7. Scroll down and click **Find or add more plugins**.
8. Click **Add**, then choose **Add custom connector**.
9. Paste the URL and sign in to your integrator.io account.

> [!NOTE]
> This guide uses Claude as an example, but you can use any LLM that
> supports custom MCP connectors.

Done. Start asking Claude.

## Suggested prompt

> List all the errors in my integrator.io integrations. For each one, show the
> integration name, flow name, the error, a recommended fix, and how confident
> you are in that fix.
