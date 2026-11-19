# Architecture · one shared inference boundary

[Русская версия](Architecture.ru) · [Home](Home)

See the [product contracts and release acceptance matrix](https://github.com/MrAliev/local-ai-toolkit/blob/main/README.md#product-contracts-and-release-acceptance) for owning components, source references, and checks.

Clients use a stable launcher to start CodeSearch and LocalLm. CodeSearch reads the index for the current worktree. When either tool needs a model, its request goes through the same broker and queue.

```mermaid
flowchart TB
  clients["Codex, Claude Code or CLI"] --> launcher["Stable launcher"]
  launcher --> tools["CodeSearch and LocalLm"]
  tools --> queue["Shared queue"]
  queue --> broker["Broker"]
  broker --> models["Model backend"]
```

## What each component does

- **Launcher.** Stable executable path across installed runtime versions.
- **CodeSearch.** Locate matching code and navigate indexed symbols.
- **LocalLm.** Bounded tasks over files, logs, images and translation.
- **Index.** Base generation plus overlay matching the worktree state.
- **Broker.** Shared scheduling, backend access and residency checks.
- **Calling client.** Decide what results it forwards to a cloud service.

## How a search works

On each search, CodeSearch checks which index base and overlay match the worktree, requests a query vector from the broker, and returns ranked results with file paths and line ranges.

```mermaid
flowchart TB
  query["Client submits a query"] --> index["CodeSearch checks the index"]
  index --> embedding["Broker provides the query vector"]
  embedding --> results["CodeSearch returns ranked results"]
```

- [Full architecture](https://mraliev.github.io/local-ai-toolkit/how-it-works.html)
- [Responsibility map](https://mraliev.github.io/local-ai-toolkit/architecture/responsibility-map.html)


---

Source: [e39e06a4d46b](https://github.com/MrAliev/local-ai-toolkit/tree/e39e06a4d46bc9bf806a7cc839c4b402fb509e64/docs/wiki). Changes via pull request.
