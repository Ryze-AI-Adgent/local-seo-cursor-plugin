# First run

Use the hosted Ryze AI MCP server in Cursor to check Maps rankings or review a connected Google Business Profile. Choose a setup option below.

1. **Set up in Ryze AI.** Open [Ryze AI](https://www.get-ryze.ai/) to sign in or create a workspace. Return to the [installation steps](README.md#install) and add the connector to Cursor.
2. **Add the Ryze AI MCP server directly.** Add the entry from [mcp.json](mcp.json) to your project's `.cursor/mcp.json`, with server URL `https://localseo.get-ryze.ai/mcp`. Keep any existing server entries. Choose the connection prompt in Cursor and complete Ryze sign-in in your browser.
3. **Continue manually.** Review the listing and competitor results in Google Maps. Use your Google Business Profile dashboard for your own listing data.

Maps research does not require connecting a Google Business Profile. Authorize a profile in Ryze only when you want to access its private data. Account data is available only after sign-in and authorization.

Once the connector is ready, start with a read-only request in Cursor:

> Find nearby competitors for [category] at [city or coordinates] and summarize the ranking results. Read only.
