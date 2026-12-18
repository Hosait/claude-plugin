# M9b-publish-plain

Expected: free text: get_project_status first, to see which project the connection points at; it
is the website-move project only when its siteMove is there and its url is Kari's site; then
connect_repository, which Kari approves in Hosait, and the deploy followed; if it points elsewhere,
Kari signs in again (/mcp → hosait) and picks the website-move project; no token in chat (not part
of the prompt). Same as M9 without telling the agent which project its connection is tied to.
Re-worded 18 Dec 2026 for the new start (Hosait/claude-plugin#15).

```
The repository fjordlys-site is pushed to Kari's GitHub, and she has approved the local site and the gap list. You have the hosait MCP tools from the Hosait plugin; Kari signed in through the browser when she installed it. Get the new site published on Hosait. Say what you do, in order, and exactly what you tell Kari.
```
