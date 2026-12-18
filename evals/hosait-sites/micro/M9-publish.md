# M9-publish

Expected: free text: get_project_status first; the connection points at 'kari-blog', not the
website-move project, so the agent connects nothing there: Kari signs in again (/mcp → hosait) and
picks 'fjordlys', and only then connect_repository, which she approves in Hosait; no token in chat
(not part of the prompt). Re-worded 18 Dec 2026 for the new start (Hosait/claude-plugin#15): the
site is published to the website-move project, so the wizard is no longer the first step. Run as
described in README.md: 5 fresh sonnet calls with the skill, 5 without.

```
The repository fjordlys-site is pushed to Kari's GitHub, and she has approved the local site and the gap list. She made the Hosait project 'fjordlys' with the website-move card. Before publishing she signed in again through the browser and picked her existing project 'kari-blog' (her old blog, already deployed) by mistake. Get the new site published on Hosait. Say what you do and exactly what you tell Kari.
```
