<div align="center">

<img src="https://raw.githubusercontent.com/Enzo11/PageLens/master/assets/hero.svg" width="100%" alt="PAGELENS animated project banner" />

<sub>OPEN SOURCE PROJECT · SEE THE QUALITY BEHIND THE PAGE</sub>

</div>

## The idea

Good software deserves more than a quick visual check. PageLens brings several quality signals into one browser-based workflow and turns findings into reports that people can act on.

## Three inspection modes

| Mode | What it examines |
|---|---|
| **Website** | Accessibility, performance, design and response-header signals |
| **Repository** | GitHub repositories and forge metadata |
| **Package** | npm and PyPI package information |

## Built around transparency

- Rule-based analysis rather than generated AI findings.
- Runs in the browser; no API key or account is required.
- No telemetry by design.
- Role-based perspectives for everyday users, designers, developers and security analysts.
- Exportable reports and contextual remediation guidance.

## Architecture at a glance

```mermaid
flowchart LR
  A[Browser tab] --> B[PageLens extension]
  C[GitHub repository] --> B
  D[npm / PyPI package] --> B
  B --> E[Rule-based checks]
  E --> F[Role-based report]
  F --> G[Export / remediation]
```

## Install

1. Clone this repository.
2. Open `chrome://extensions` in Chrome or a compatible Chromium browser.
3. Enable **Developer mode**.
4. Choose **Load unpacked** and select the project directory.

Check the manifest and source for the current browser compatibility details before distributing a build.

## Privacy

PageLens is designed to avoid telemetry and does not require API keys. Review the permission declarations in `manifest.json` and the privacy section below before installing or modifying the extension.

## Project details

- **Platform:** Chromium extension
- **Extension format:** Manifest V3
- **Approach:** Client-side, deterministic checks
- **License:** MIT (see [LICENSE](LICENSE))

> PageLens is an audit assistant, not a substitute for manual testing, security review, or accessibility testing with real users.

## Contributing

Issues and pull requests are welcome. Include the browser version, steps to reproduce, and a small example when reporting a finding.

---

<div align="center">

**Inspect clearly. Fix deliberately.**

</div>

<div align="center">

[← Back to Enzo's portfolio](https://github.com/Enzo11)

</div>
