# Trust, privacy and signing

[Русская версия](Trust-and-security.ru) · [Home](Home)

| Layer | Current boundary |
| --- | --- |
| Local inference | The broker uses the configured backend; a caller may forward returned data |
| Package integrity | ECDSA-signed manifest and package hashes |
| Release-asset attestation | Records published bytes; not automatically source-build provenance |
| Windows publisher identity | SignPath onboarding planned; no certificate is claimed here |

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
  source["Reviewed source"] --> build["Trusted CI build"]
  build --> approval["Human signing approval"]
  approval --> own["Sign own PE binaries"]
  own --> package["Final ZIP"]
  package --> manifest["Hash and sign manifest"]
  manifest --> verify["Verify and publish"]
```

This is the **target signing route**, not proof that a signed release already exists.
Do not sign upstream DLLs as project-owned code. Do not modify a package after its hash
and manifest signature are computed.

[Code signing policy](https://mraliev.github.io/local-ai-toolkit/code-signing-policy.html) · [Privacy](https://mraliev.github.io/local-ai-toolkit/privacy.html) ·
[Publication checklist](https://mraliev.github.io/local-ai-toolkit/publication.html) · [Report a vulnerability privately](https://github.com/MrAliev/local-ai-toolkit/blob/main/SECURITY.md).


---

Source: [5acfafa57826](https://github.com/MrAliev/local-ai-toolkit/tree/5acfafa5782654597ecc71808bf57f1a7a4e3719/docs/wiki). Changes via pull request.
