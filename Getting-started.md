# Your first repository

[Русская версия](Getting-started.ru) · [Home](Home)

## 1 · Install deliberately

Read [requirements and installation](https://mraliev.github.io/local-ai-toolkit/installing.html). Use the latest release from the
project, verify it as described in the release notes, and review prerequisite/model choices.
The default residency policy requires the selected model to fit fully in VRAM.

## 2 · Connect explicitly

Use the installed launcher. The walkthrough defines the `lai` helper and the commands;
do not invoke the model backend directly.

```powershell
lai localai repo status --root C:\work\myapp
lai localai sync --root C:\work\myapp
lai localai hooks install --root C:\work\myapp
```

Repository setup is opt-in. A connected repository is not necessarily ready: inspect the
build's phase and counts. Do not start duplicate builds while a sync is active.

## 3 · Keep the right context

After saved edits, a merge or a branch change, refresh the working tree before searching it.
Hooks help when installed; do not assume every repository has them. For MCP clients, use
`index_status`, then `index_refresh` when needed. Follow the current [CLI walkthrough](https://mraliev.github.io/local-ai-toolkit/using-it-from-the-command-line.html)
and the installed LocalAI skill for exact command options.

<details>
<summary>When something fails</summary>

Report the actual refusal and status. A missing overlay, unavailable model and unsupported
residency have different remedies. Check the shared runtime before changing anything;
another project may be using it. [Support checklist](https://mraliev.github.io/local-ai-toolkit/support.html).

</details>


---

Source: [5acfafa57826](https://github.com/MrAliev/local-ai-toolkit/tree/5acfafa5782654597ecc71808bf57f1a7a4e3719/docs/wiki). Changes via pull request.
