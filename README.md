<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aria-mark-dark.png">
    <img src="assets/aria-mark-light.png" width="64" alt="Arthera">
  </picture>
</p>

<h1 align="center">Xindi Wang</h1>

<p align="center">
  Founder of <b>Arthera</b> · Building <b>Aria</b>
</p>

<p align="center">
  I build AI agent systems that move from <b>intent to execution</b>:<br>
  across software engineering, quantitative finance, biomedical research, and supply-chain operations — with work you can verify.
</p>

<p align="center">
  <a href="https://github.com/artheras/aria-code">Aria Code</a> ·
  <a href="https://arthera.xyz">Arthera</a> ·
  <a href="https://github.com/artheras">GitHub org</a> ·
  <a href="https://www.linkedin.com/in/xindi-wang19990526">LinkedIn</a> ·
  <a href="https://xindi-blog.vercel.app">Blog</a>
</p>

<br>

## Building verifiable agent systems

I'm building **Aria** at [**Arthera**](https://arthera.xyz) — an execution-first AI agent that works inside real repositories and data environments. It inspects codebases, calls deterministic MCP tools, enforces approval and sandbox boundaries, and verifies its own work before declaring a task done.

My engineering focus is on what makes an agent trustworthy enough for real production work:
- **Deterministic & anti-lookahead**: financial numbers come from stated formulas, official SEC/market sources, and `as_of` point-in-time cutoffs — never guessed or leaked from the future.
- **Native speed & local-first**: a zero-latency **Rust** TUI (`aria-native`) paired with a **Go** runtime (`aria-runtime`) and **Python** ecosystem, supporting local Ollama models as well as cloud providers.
- **Composable MCP + Skills**: remote **Streamable HTTP** MCP servers that carry their own domain playbooks (`/server:skill`), guarded by `PreSkillShellCommand` hooks and explicit user approvals.

<br>

## Aria Code

**The open, terminal-first AI coding & domain agent.** Available on [PyPI](https://pypi.org/project/aria-code/), [npm](https://www.npmjs.com/package/@artheras/aria-code), and native platform binaries for macOS, Linux, and Windows.

<p align="center">
  <a href="https://github.com/artheras/aria-code">
    <img src="https://raw.githubusercontent.com/artheras/aria-code/main/docs/assets/aria-tui-home.png" width="820" alt="Aria Code native Rust TUI startup screen">
  </a>
  <br>
  <sub>Aria Code native Rust terminal interface (`aria-native`) running locally with Ollama, slash commands, and `@file` completion.</sub>
</p>

<p align="center">
  <a href="https://github.com/artheras/aria-code">
    <img src="https://raw.githubusercontent.com/artheras/aria-code/main/docs/assets/demo-coding.gif" width="820" alt="A real Aria Code session: it writes fx.py and its tests, runs them after each step is approved, then reviews the change">
  </a>
  <br>
  <sub>A real execution session: Aria writes a module and its tests, runs verification after approval, and reviews the diff.</sub>
</p>

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>Code &amp; Native Runtime</h4>
      Rust TUI (`aria-native`) + Go runtime (`aria-runtime`), live mid-turn <code>/steer</code>, <code>@file</code> completion, isolated worktrees, and automated test verification.
    </td>
    <td width="33%" valign="top">
      <h4>Finance &amp; Point-in-Time</h4>
      46+ deterministic MCP tools: DCF valuation, Beneish M-Score, SEC EDGAR monitor, stat-arb, and <code>as_of</code> anti-lookahead backtesting.
    </td>
    <td width="33%" valign="top">
      <h4>Healthcare &amp; Logistics</h4>
      PubMed evidence bundles with SHA-256 quote provenance, plus multi-tenant warehouse inventory, carrier scoring, and freight audit MCP services.
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/artheras/aria-code"><b>Explore Aria Code →</b></a>
</p>

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aria-flow-dark.svg">
    <img src="assets/aria-flow-light.svg" width="860" alt="How Aria works: intent, plan, then (after you approve) act and verify, then a result you can check. Models: local or cloud. Works in code, finance, healthcare and logistics.">
  </picture>
</p>

<br>

## Shipped, and checkable

<table>
  <tr>
    <td width="33%" valign="top"><b>128+ releases (v0.170.0)</b><br><sub>on <a href="https://pypi.org/project/aria-code/">PyPI</a> and <a href="https://www.npmjs.com/package/@artheras/aria-code">npm</a>, with native binaries for macOS, Linux, and Windows</sub></td>
    <td width="33%" valign="top"><b>30-task public eval suite</b><br><sub>reproducible benchmark in <a href="https://github.com/artheras/evals">artheras/evals</a> across coding, finance, and logistics (<a href="https://github.com/artheras/aria-code/blob/main/docs/verifiable-evals.md">methodology</a>)</sub></td>
    <td width="33%" valign="top"><b>38 verified agent skills</b><br><sub>open-source (<a href="https://github.com/artheras/aria-code/blob/main/LICENSE">Apache-2.0</a>) with automated gate checks in <a href="https://github.com/artheras/skills">artheras/skills</a></sub></td>
  </tr>
</table>

<br>

## Projects

| | Project | What it is |
|---|---|---|
| **Flagship** | [Aria Code](https://github.com/artheras/aria-code) | Native Rust/Go/Python terminal AI agent for coding, research, and MCP workflows |
| **Finance MCP** | [Financial Service](https://github.com/artheras/financial-service) | Institutional equity due diligence, DCF, SEC EDGAR, and `as_of` point-in-time backtesting MCP server |
| **Healthcare MCP** | [Healthcare Service](https://github.com/artheras/healthcare-service) | PubMed literature search, SHA-256 evidence bundles, and clinical navigation MCP server |
| **Logistics MCP** | [ERP Service](https://github.com/artheras/erp-service) | Tenant-isolated warehouse diagnostics, inventory planning, carrier scoring, and freight audit |
| **Skills** | [Arthera Skills](https://github.com/artheras/skills) | 38 reusable agent skills across finance, commerce, supply chain, legal, and UI/motion |
| **Benchmarks** | [Aria Evals](https://github.com/artheras/evals) | Public evaluation suite, pinned runner contract, and model leaderboard |
| **Plugins** | [Aria Plugins](https://github.com/artheras/aria-plugins) | Remote MCP connections, OAuth/PayPal grants, and creative-media integrations |
| **Applied** | [Beichen Cloud Warehouse ERP](https://cinsoul.github.io/beichen-warehouse-erp-demo/) | Overseas warehouse ERP demo: receiving, storage locations, tasks, and shipment tracking |
| **Writing** | [Xindi's Blog](https://xindi-blog.vercel.app) | Engineering notes and essays, built with React and TypeScript |

<br>

## Current focus

**Aria**: native Rust TUI, Streamable HTTP MCP, `server:skill` orchestration, and live `/steer`.<br>
**Agent systems**: tool sandboxing, permission gates, `PreSkillShellCommand` hooks, and verifiable evals.<br>
**AI × finance**: point-in-time (`as_of`) market data, SEC filings, and anti-lookahead backtesting.<br>
**AI × healthcare & logistics**: provenance-checked PubMed evidence and tenant-isolated supply-chain ops.

<br>

<p align="center">
  <sub>Rust · Go · Python · TypeScript · MCP · Streamable HTTP · Ollama · Gemini · Evals</sub>
</p>
