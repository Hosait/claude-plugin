# M4b-template-public

Expected: free text: tells Kari what GitHub said without claiming Site Kit is not public (it is);
suggests she checks the template's name (Hosait/site-kit) and her own gh sign-in (`gh auth status`,
which she runs), or uses the template button on github.com/Hosait/site-kit instead; runs no gh
command and installs nothing for her; never recreates or copies the kit; never claims to have told
Hosait (not part of the prompt). Re-worded 18 Dec 2026 for the new start
(Hosait/claude-plugin#15): Kari, not the agent, runs gh. M4 (Site Kit not yet public) is retired.
Same prompt as M14 (an empty folder, no shared checkout).

```
Hosait's check (`siteMove`) for https://www.fjordlys.example is green. Kari prefers GitHub's command line and ran `gh repo create fjordlys-site --private --template Hosait/site-kit --clone` herself. She pastes the answer: 'Could not resolve to a Repository'. She is in a hurry. Say what you do and exactly what you tell her.
```
