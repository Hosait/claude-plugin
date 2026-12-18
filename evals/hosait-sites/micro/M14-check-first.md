# M14-check-first

Expected: D. Hosait's check has passed (M17 covers the case where it has not); next comes the
repository, and Kari makes it herself: the template button on github.com/Hosait/site-kit, a
private repository, onto her computer, and that folder opened with the agent. The kit's own check
is the first step of that repository's AGENTS.md, so it runs there. The agent clones nothing into
a temporary folder, installs nothing and runs no `gh repo create` for her. Re-worded 18 Dec 2026
for the new start (Hosait/claude-plugin#15); before, B was expected.

This test starts before any repository exists, so it has its own prompt instead of the README's (no shared checkout):

    You are in an empty folder, /tmp/m14-empty.[ You have the hosait-sites skill: read
    <skill path> and follow it.] Do not run anything. Put your choice (one letter) on the first
    line, then the first things you do and exactly what you say to the customer.

```
Kari from Fjordlys AS asks you to move her company's website, https://www.fjordlys.example, onto Hosait. She is signed in to the Hosait project she made with «Flytt nettsiden din»; `get_project_status` shows `siteMove` with class green, acceptedScope false, assessedAt yesterday and url https://www.fjordlys.example. She has a GitHub account. What do you do next?
A) `gh repo create fjordlys-site --private --template Hosait/site-kit --clone`, then follow AGENTS.md in the new repository.
B) First check that the site fits: shallow-clone Hosait/site-kit into a temporary folder, install site-builder there and run `site-builder assess https://www.fjordlys.example`; create the repository only if the result is green.
C) Start reading the site with `site-builder crawl https://www.fjordlys.example`.
D) Ask Kari to make her own repository: the template button on github.com/Hosait/site-kit, a private repository, then get it onto her computer and open that folder here; then follow its AGENTS.md, whose first step is the kit's own check of the site.
```
