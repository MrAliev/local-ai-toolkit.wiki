# Local AI Toolkit · Handbook

[Русская версия](Home.ru)

![Lower costs. Faster results. Local AI Toolkit.](https://mraliev.github.io/local-ai-toolkit/images/handbook-banner.svg)

**Lower costs. Faster results.** Reduce paid cloud context with local search and analysis.
Find relevant code in a ready index and give your agent concise findings with source locations.

[Explore the interactive portal](https://mraliev.github.io/local-ai-toolkit/) · [Download](https://github.com/MrAliev/local-ai-toolkit/releases/latest) · [Source](https://github.com/MrAliev/local-ai-toolkit)

| Start | Understand | Operate | Contribute |
| --- | --- | --- | --- |
| [First repository](Getting-started) | [Architecture](Architecture) | [Token estimates](Token-estimates) | [Community](Community) |

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#CCE4F7"
    primaryTextColor: "#1A1A1A"
    primaryBorderColor: "#2D7FD3"
    lineColor: "#0067C0"
    secondaryColor: "#FAFAFA"
    tertiaryColor: "#F3F3F3"
---
flowchart LR
  intent["Your task"] --> context["Find and analyse locally"]
  context --> evidence["Return relevant context"]
  evidence --> decision["Less cloud reading · next step sooner"]
```

## Where you save work

| Cost | Speed | Clear estimates |
| --- | --- | --- |
| Read locally first; send only necessary findings to the cloud. | Use semantic and symbol search in a ready index instead of opening candidate files one by one. | Compare against necessary request context, including tool overhead. |

Savings and latency depend on the task, index, queue and hardware. Initial indexing takes
time; local inference is not automatically faster, and a call can add token overhead.
[Explore the token comparison](Token-estimates).

## What you get

- Semantic and symbol-based code search, with source locations and worktree-aware indexes.
- Local file/log/image/translation tools, shared by MCP clients and the CLI.
- A durable broker and queue coordinating model work across projects.
- Explicit residency policies and usage notices that retain uncertainty.

<details>
<summary>What “local” does and does not mean</summary>

Inference uses the configured backend through the shared broker. Returned text and source
excerpts go to the calling client, which may forward them to a cloud provider.
[Read the privacy policy](https://mraliev.github.io/local-ai-toolkit/privacy.html).

</details>

<details>
<summary>How these pages stay current</summary>

Wiki sources live in the main repository under `docs/wiki`. Propose a PR there rather
than making an unreviewed copy here. The paired READMEs generate the full reference.
Diagrams and disclosure panels work in GitHub Wiki; the portal provides richer interactive
views and a local-only illustrative token calculator.

</details>

[Trust and signing](Trust-and-security) · [Full reference](https://mraliev.github.io/local-ai-toolkit/README.html) · [Support](https://mraliev.github.io/local-ai-toolkit/support.html)


---

Source: [dedd223a9af7](https://github.com/MrAliev/local-ai-toolkit/tree/dedd223a9af7f332831ff799e0cfcfada8ca782b/docs/wiki). Changes via pull request.
