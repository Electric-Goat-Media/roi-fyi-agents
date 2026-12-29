# Installing the ROI.fyi MCP server

These steps are for an AI agent setting up the ROI.fyi MCP server for a user.

1. The server is remote. There is nothing to download, build or run, and no API key.
2. Add a server named `roi-fyi` with the Streamable HTTP URL `https://roi.fyi/mcp`. For clients that take JSON settings:

   ```json
   { "mcpServers": { "roi-fyi": { "type": "streamable-http", "url": "https://roi.fyi/mcp" } } }
   ```

   Some clients call the type `http`, or use `serverUrl` or `httpUrl` in place of `url`.
3. If the client only supports local (stdio) servers, use the bridge instead:

   ```json
   { "mcpServers": { "roi-fyi": { "command": "npx", "args": ["-y", "mcp-remote", "https://roi.fyi/mcp"] } } }
   ```
4. Check it works: call `list_calculators` with `{"query": "mortgage"}`. You should get a list of calculators with their paths.
5. Tell the user they can ask for any financial calculation (loan payment, mortgage, compound interest, retirement savings, taxes, real estate or business ROI), and that each answer comes with a link to the calculator on roi.fyi, prefilled with their numbers.
