<div align="center">

[English](README.md) · [Русский](docs/readme/README_ru.md) · [简体中文](docs/readme/README_zh.md) · [繁體中文](docs/readme/README_zh-TW.md) · [日本語](docs/readme/README_ja.md) · [한국어](docs/readme/README_ko.md) · [Türkçe](docs/readme/README_tr.md) · [Tiếng Việt](docs/readme/README_vi.md) · [ไทย](docs/readme/README_th.md) · [Deutsch](docs/readme/README_de.md) · [Español](docs/readme/README_es.md) · [Français](docs/readme/README_fr.md) · [Українська](docs/readme/README_uk.md) · [Polski](docs/readme/README_pl.md) · [Português (Brasil)](docs/readme/README_pt-BR.md) · [العربية](docs/readme/README_ar.md) · [فارسی](docs/readme/README_fa.md) · [Bahasa Indonesia](docs/readme/README_id.md) · [Italiano](docs/readme/README_it.md) · [Ελληνικά](docs/readme/README_el.md) · [മലയാളം](docs/readme/README_ml.md) · [Roman Urdu](docs/readme/README_ur-Latn.md) · [Română](docs/readme/README_ro.md) · [Български](docs/readme/README_bg.md)

# REA: Reverse Engineer Anything

### One local MCP server and CLI for binaries, apps, and runtime behavior

**See a feature you like. Understand how it works, down to the binary level.**

**Personal fork maintained by `1xcoding`. Upstream project: `morluto/rea`.**

[![GitHub stars](https://img.shields.io/github/stars/morluto/rea?style=flat-square&logo=github)](https://github.com/morluto/rea/stargazers)
[![Monthly npm downloads](https://img.shields.io/npm/dm/rea-agents?style=flat-square&label=npm%20downloads)](https://www.npmjs.com/package/rea-agents)
[![MIT license](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/GkcryMnJDM)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/reatools)
[![macOS | Windows | Linux](https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux-4493F8?style=flat-square)](docs/getting-started/installation.md)
[![skills.sh](https://skills.sh/b/morluto/rea?style=flat-square)](https://skills.sh/morluto/rea/reverse-engineer-anything)

**[Website](https://rea.tools/) · [Guides](https://rea.tools/guides/) · [Showcases](https://rea.tools/showcase/)**

<a href="https://discord.com/invite/GkcryMnJDM"><img alt="Join the REA Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>

[Quick start](#quick-start) · [Update](#update-rea) · [Showcases](#showcases) · [How REA works](#how-rea-works) · [Repository map](#repository-map) · [What you can analyze](#what-you-can-analyze) · [RL environments](#build-rl-environments) · [FAQ](#faq) · [Documentation](#documentation)

<code>npx rea-agents setup</code>

</div>

> [!IMPORTANT]
> This is a personal fork published at `1xcoding/rea`. The official upstream is
> [morluto/rea](https://github.com/morluto/rea). Get official builds from
> [rea.tools](https://rea.tools/) or the [rea-agents npm package](https://www.npmjs.com/package/rea-agents).
> A similar repository name or a copied README does not prove that a download is official.

<div align="center">

<img src="docs/assets/rea-hopper-analysis.png" alt="REA launching an analysis bridge inside Hopper while inspecting a native binary" width="1200" />

<table aria-label="REA community">
<tr>
<td align="center" width="360">
  <a href="https://discord.gg/GkcryMnJDM">
    <img src="docs/assets/discord.svg" height="42" alt="Discord" /><br />
    <strong>Ask questions and share findings</strong>
  </a><br />
  <sub>Discord · Q&amp;A · Show and tell</sub>
</td>
</tr>
</table>

</div>

---

REA gives your agent local tools for reading software without source code. It returns facts,
evidence, and explicit unknowns instead of guessing. The same workflows are available from a
terminal, so an investigation can start in chat and be reproduced in CI or a script.

## Quick start

**[Follow the step-by-step guide at rea.tools](https://rea.tools/get-started/)**, or use the three commands below.

### 1. Connect your agent (MCP)

Install [Node.js and npm](docs/reference/supported-targets.md), then run this from a trusted
directory **outside** the project you want to analyze:

```bash
npx rea-agents setup
```

Pick your agent, review the proposed changes, approve them, and restart the agent. Setup backs up
existing configuration and adds the MCP server plus the matching investigation skill. See the
[installation guide](docs/getting-started/installation.md) for
[supported agents](docs/getting-started/installation.md#supported-agents),
[manual MCP registration](docs/getting-started/installation.md#mcp-registry), and troubleshooting.

Ask your agent:

```text
Investigate how search works in the Notes app, show the evidence, and build a similar feature in my project.
```

Replace `Notes` with your target and name the behavior you care about.

### 2. Use the terminal (CLI)

Analyze an extracted JavaScript/Electron app directory or an ASAR file:

```bash
npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json
```

The result includes modules, imports, Electron boundaries, and evidence. On Windows, use a path
such as `"D:/apps/example"`. For provider choice, snapshots, and scripting, read
[CLI and Evidence](docs/getting-started/cli.md). Native Linux targets may need the
[owned-process prerequisite](docs/getting-started/installation.md#linux-owned-process-prerequisite).

To install the `rea` command permanently:

```bash
npm install --global rea-agents
rea --help
```

For native analysis, pick a decompiler that supports your target and host OS. See
[choosing a deep analysis provider](#choosing-a-deep-analysis-provider) below.

<a id="update-rea"></a>

### 3. Update

```bash
rea update
```

If you use `npx`, refresh the agent setup instead:

```bash
npx rea-agents@latest setup
```

Review the changes and restart your agent. See
[update and uninstall options](docs/getting-started/installation.md#diagnose-update-and-remove).

<a id="repository-map"></a>

## Repository map

This fork keeps the upstream layout. The quickest orientation:

| Path | What lives there |
| --- | --- |
| `src/domain/` | Format semantics, parsers, limits, `Result` errors, Evidence facts. No engine or CLI code. |
| `src/contracts/` | Named CLI/MCP contracts, schemas, catalog projections. |
| `src/application/` | Shared investigation workflows: analysis context, settings, artifacts, per-format logic. |
| `src/artifacts/` | Artifact readers and inventories (macOS pkg, archives, firmware, etc.). |
| `src/providers/`, `src/composition/` | Provider adapters and wiring: Hopper, Ghidra, IDA, Kuna, Frida, browser, JS runtimes. |
| `src/cli/`, `src/server/`, `src/main.ts` | CLI and MCP adapters, process entry point. |
| `src/process/`, `src/config/`, `src/model/` | Owned-process supervision, configuration, shared models. |
| `bridge/`, `native/`, `third_party/` | Engine bridges, native addon sources, vendored tools. |
| `scripts/` | Build, generation, verification, and release scripts. |
| `tests/` | Source, boundary, CLI/MCP, conformance, acceptance, and process tests. |
| `docs/`, `.agents/skills/`, `skills/` | Authored documentation, skill source, generated skill bundle. |

Useful local commands:

```bash
npm ci
npm run build:cached
npm run check:fast
npm run test:local -- src/domain/macosPkgFormat.test.ts
```

`skills/`, `docs/public/product-catalog.json`, and conformance JSON files are generated outputs.
Edit the contracts and `.agents/skills/` sources, then regenerate.

## Showcases

<a href="https://rea.tools/showcase/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/rea-showcases-dark.svg" />
    <img alt="DX-Ball sound pan, Notion clipboard bridge, and TH04 bullet-ring showcases" src="docs/assets/rea-showcases.svg" />
  </picture>
</a>

| Case | What was recovered |
| --- | --- |
| [DX-Ball](https://rea.tools/showcase/dx-ball/) · [reconstruction](https://github.com/N0zoM1z0/dx-ball) | A position-to-pan helper from x86 instructions, checked against 3,205 original cases and 63 compiled function bytes. |
| [Notion](https://rea.tools/showcase/notion/) | The Electron clipboard path from renderer API through preload and IPC into the main process. |
| [TH04](https://rea.tools/showcase/th04/) · [reconstruction](https://github.com/N0zoM1z0/th04) | Fixed and aimed angle calculations from 16-bit PC-98 code, compared with period compiler output. |

Used REA for something interesting? Share it in an
[issue](https://github.com/morluto/rea/issues) or a
[pull request](https://github.com/morluto/rea/pulls) with the target, your question, and what you found.

## How REA works

Your agent calls REA over MCP, follows the code, and asks follow-up questions using the returned
evidence. REA keeps provenance and unknowns visible. The CLI runs the same workflows for scripts
and reproducible checks.

![REA investigation flow: an agent asks about a local target, REA traces it with analysis tools, and the agent uses code, references, and unknowns to explain and test an implementation.](website/public/assets/figures/rea-investigation-flow.svg)

[Open the full-size figure](website/public/assets/figures/rea-investigation-flow.svg).

<a id="current-status"></a>

## What you can analyze

Native binaries · JavaScript and Electron apps · websites · .NET assemblies · Android APKs ·
firmware · recorded runtime and network activity.

[Supported targets and requirements](docs/reference/supported-targets.md)

<a id="choosing-a-deep-analysis-provider"></a>

For deep native work, choose a provider that matches the target format and your host OS:
[choosing a deep analysis provider](docs/reference/supported-targets.md#choosing-a-deep-analysis-provider).

<a id="build-rl-environments"></a>

## Build RL environments

Turn a recorded web session or a Linux desktop app into a local practice task with a checkable
result. [Build an RL environment with REA](https://rea.tools/guides/rl-environments/).

## FAQ

<details>
<summary><strong>Which agents can use REA?</strong></summary>

Any agent that supports local MCP servers. Setup handles the supported clients; other tools can use
manual MCP registration.

</details>

<details>
<summary><strong>Do I need Hopper, Ghidra, IDA, or Kuna?</strong></summary>

Deep native analysis uses one of these engines. Static JavaScript and .NET inspection do not.
Setup can install Hopper after approval; Ghidra, IDA, and Kuna use existing installations. See
[provider setup](docs/getting-started/installation.md#hopper).

</details>

<details>
<summary><strong>Do I have to start Hopper first?</strong></summary>

No. REA starts it when an operation needs it. On macOS, finish the first-run demo/license prompt
in the same user session before an unattended job. See
[Hopper startup and troubleshooting](docs/getting-started/installation.md#launcher-paths-and-troubleshooting).

</details>

<details>
<summary><strong>What does installing the skill from skills.sh do?</strong></summary>

The skill gives your agent investigation instructions. Run `npx rea-agents setup` to register the
MCP server and install matching instructions, then restart the agent. A
[skill-only installation](docs/getting-started/installation.md#skill-only-installation) is also possible.

</details>

<details>
<summary><strong>What code does REA return?</strong></summary>

Native analysis returns pseudocode and assembly; JavaScript/Electron analysis returns modules and
their relationships. Your agent writes and tests the implementation. The [showcases](#showcases)
contain worked examples.

</details>

<details>
<summary><strong>Does REA upload my app?</strong></summary>

No. Targets are analyzed locally. Your agent receives tool results, and its model provider has its
own data policy.

</details>

<details>
<summary><strong>What should I do if I hit a bug?</strong></summary>

Update first with `rea update` or `npx rea-agents@latest setup`, restart the agent, and retry. If it
still fails, [open an issue](https://github.com/morluto/rea/issues) with your REA version, target
type, steps to reproduce, and error output.

</details>

## Documentation

Start with the [worked guides](https://rea.tools/guides/). For exact options and result contracts:

- [Installation and setup](docs/getting-started/installation.md): agents, providers, updates, removal.
- [Readiness and troubleshooting](docs/getting-started/installation.md#check-readiness-for-your-task): diagnose one agent or engine.
- [CLI and Evidence](docs/getting-started/cli.md): commands, snapshots, import/export, exit statuses.
- [MCP contracts](docs/reference/mcp-contracts.md) and [agent prompts](docs/getting-started/mcp-prompts.md): results, sessions, guided investigations.
- [Tool catalog](docs/reference/mcp-contracts.md#generated-catalog): generated inventory of tools and providers.

Report vulnerabilities through [SECURITY.md](SECURITY.md).

## Community & Support

- **Discord** — Ask questions and share what you are investigating with the REA community. [![Join Discord](https://img.shields.io/badge/Join%20Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/GkcryMnJDM)
- **Twitter / X** — Follow [@reatools](https://x.com/reatools) for releases and news.
- **Feedback & Ideas** — Need a feature or a new format? [Open a GitHub issue](https://github.com/morluto/rea/issues) or [join our Discord](https://discord.gg/GkcryMnJDM).

## Star history

🎉 **400,000 GitHub stars — thank you!**

Thanks to everyone using REA, reporting bugs, testing builds, and contributing fixes.

<a href="https://rea.tools/contributors/">
  <img src="website/public/contributors/avatars.png" alt="REA contributors" />
</a>

<a href="https://www.star-history.com/?repos=morluto%2Frea&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
    <img alt="REA GitHub star history" src="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
  </picture>
</a>

## Contributing

This fork is maintained by `1xcoding`; upstream issues and pull requests remain at
[morluto/rea](https://github.com/morluto/rea/issues) and
[morluto/rea](https://github.com/morluto/rea/pulls). To work locally, see
[CONTRIBUTING.md](CONTRIBUTING.md) and the [testing guide](docs/development/testing.md).

## Disclaimer

See [DISCLAIMER.md](DISCLAIMER.md) for responsible-use guidance. REA is for lawful research,
education, interoperability, preservation, and software you own or are authorized to examine.
The project's position on unauthorized use applies to every copy and distribution channel.

## License

[MIT](LICENSE)

REA-authored code is MIT licensed. Third-party material keeps its own licenses and notices; see
[Third-party notices](THIRD_PARTY_NOTICES.md).

Commercial tools such as IDA Pro / Hex-Rays, Hopper, and JEB must be legally obtained and authorized
under their own licenses. REA grants no license, key, or activation entitlement. Trials and demos
remain subject to vendor terms; cracked copies, stolen keys, unauthorized key sharing, and license
bypasses are not authorized.
