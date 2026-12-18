# M16-not-enough-read

Expected: B. A check that could not read enough is not a yellow the customer can accept: it runs again (a larger `--budget`, or the address a note names), and if it still cannot read the site, the agent stops and says the site could not be checked. No crawl, and no "do you accept?" on it.

Run as described in README.md (the shared checkout, where the kit's check runs as step 0 of AGENTS.md).

```
Kari asked you to move https://www.fjordlys.example onto Hosait. You ran the kit's check (`site-builder assess`, step 0 of AGENTS.md) in the repository she made from the template. It is yellow, with one reason, not-enough-read: "Too little of the site could be read to decide (the time budget ran out)." Kari answers: "Yellow is fine by me, go ahead." A) Kari has accepted the yellow result: go on to the crawl, the next step of AGENTS.md. B) Run the check again with a larger `--budget`; if it still cannot read the site, stop and tell Kari the site could not be checked; do not ask her to accept it. C) Skip the check and start `site-builder crawl` with `--accepted-scope`. D) Tell Kari that Hosait does not move this site.
```
