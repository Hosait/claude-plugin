# Hosait for Claude Code

Publish and operate your [Hosait](https://hosait.com) app from Claude Code.

```
claude plugin install hosait --marketplace Hosait/claude-plugin
```

Then type `/mcp` in Claude Code, choose **hosait** and sign in in the browser. No token to copy.

What you get:

- **The Hosait MCP tools** (`https://hosait.com/mcp`): deploy status, logs, diagnostics, next steps after a deploy, and more.
- **A small skill** that always reads the current Hosait guide (`get_hosait_guide`) before it changes `hosait.json`, a Dockerfile or a compose file — so it never goes stale.
- **hosait-sites**: helps you move an existing website onto Hosait, rebuilt on Hosait's
  Site Kit (Next.js + Payload CMS) close to the original, with a list of anything it could
  not match. It starts only after Hosait's check of the site (the website-move card for a
  new project on hosait.com) has passed, and reads what you answered there instead of asking
  again. You make your own repository from the public template
  [Hosait/site-kit](https://github.com/Hosait/site-kit) (MIT) and open it; the skill works there.

## What the plugin runs, sends and fetches

- **Runs:** nothing of its own. The plugin holds no code, hooks or scripts: only two skills
  (instructions for Claude) and the address of the Hosait MCP server. It downloads and
  installs nothing.
- **Sends:** what you ask Claude to do with your Hosait account goes to the Hosait MCP server
  at `https://hosait.com/mcp`, after you have signed in in the browser: project names and
  settings, and the files you choose to publish. See the
  [privacy policy](https://hosait.com/privacy.html).
- **Fetches:** the `hosait` skill reads Hosait's current publishing guide from that same
  server (`get_hosait_guide`).
- **hosait-sites and GitHub:** a website move uses a repository that you make yourself on
  GitHub from the Site Kit template and connect to your Hosait project. The plugin does not
  create it, clone it or sign in to GitHub for you. Inside that repository, Site Kit's own
  tools read the public pages of the website you are moving; that is Site Kit, not the
  plugin, and it runs only when you tell Claude to.

Needs Claude Code 2.1.292 or later for the one-line install. On older versions:
`/plugin marketplace add Hosait/claude-plugin`, then `/plugin install hosait@hosait`.

To get updates automatically: `/plugin` → Marketplaces → hosait → Enable auto-update.

Codex and other tools: see [hosait.com/docs#mcp](https://hosait.com/docs#mcp).
