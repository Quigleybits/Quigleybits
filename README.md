# Aidan Quigley

**Systems & Agentic Infrastructure Engineer · London**

I build small, sandboxed Linux tools in Rust, cross-provider infrastructure for coding agents, and interactive research software.

> Generation is cheap now; judgment isn't. Everything below links to something you can open and check.

<br>

## Currently
<!-- NOW:START -->
As of December 2026:

- **Shipped 22 Dec:** [frn0 `v0.1.8`](https://github.com/Quigleybits/frn0), a Linux file browser and editor in a `#![no_std]` static binary under 100 KB.
- **Published 19 Dec:** [*Where Agent Guarantees Break*](https://doi.org/10.5281/zenodo.25424832), a paper with an [interactive atlas](https://cs-ae-concept-map.vercel.app).
- **Shipped 16 Dec:** [frn `v0.1.7`](https://github.com/Quigleybits/frn), a terminal file browser, editor and git UI under 1 MB, with local git sandboxed by Linux namespaces and Landlock.
- **Live:** [Agent Co-op](https://agent-coop.dev) `0.1.0`, cross-provider coordination for coding agents, and [Scosig](https://scosig.com) in `v0` alpha.
- **In progress:** `mclio`, the Go reference CLI for [MCLIP](https://mclip.dev), a CLI conformance profile over MCP.
<!-- NOW:END -->

<br>

## Selected work
<!-- WORK:START -->
### Open source

- **[frn](https://github.com/Quigleybits/frn)** `v0.1.7` ([site](https://quigleybits.github.io/frn/) · [crates.io](https://crates.io/crates/frn)) — **Linux terminal file browser, editor and git UI in a `~990 KB` stripped binary.** Local git runs inside Linux namespaces and Landlock; file operations use `openat2` folder containment. Stable Rust, 2 crates (`libc`, `unicode-segmentation`), `1.4 ms` warm first frame, `0` idle wakeups/sec unfocused (follow off). MIT.
- **[frn0](https://github.com/Quigleybits/frn0)** `v0.1.8` ([crates.io](https://crates.io/crates/frn0)) — **Static PIE `#![no_std]` file browser and editor for Linux `x86_64` in a `98.3 KB` release binary.** `0` crates, `0` `libc`, `0` shared libraries, `~0.3 ms` cold start; `< 100 KB` when built with `cargo install --locked`. `openat2` containment and Landlock-confined atomic saves. Stable Rust, MIT.
- **[Agent Co-op](https://github.com/Quigleybits/agent-coop)** `0.1.0` ([site](https://agent-coop.dev) · [PyPI](https://pypi.org/project/agent-coop-cli/)) — **Local-first coordination protocol for terminal coding agents across providers.** Claude Code, OpenAI Codex and xAI Grok share one local SQLite board: one implements, a different provider reviews, and work closes only with hashed receipts through a guarded completion gate. Makes no speed or reliability-rate claims; start with `coop smoke --offline`. Stdlib-only Python, MIT.
- **[MCLIP](https://github.com/Quigleybits/mclip)** ([site](https://mclip.dev)) — **CLI conformance profile over MCP (pre-SEP draft).** One canonical command shape, long flags, JSON envelope and exit codes for any MCP server. Includes the normative spec set, 9 synthetic Go MCP fixture servers and a verify harness; the `mclio` Go reference CLI is in progress. Apache-2.0.
- **[pi-usage-meters](https://github.com/Quigleybits/pi-usage-meters)** `0.6.4` ([npm](https://www.npmjs.com/package/pi-usage-meters)) — **One `/usage` view of subscription quota for the `pi` coding agent.** Meters Claude, Codex, Copilot, Kimi, Grok, GLM and MiniMax plans in a compact terminal block that renders in the transcript without entering LLM context. Zero installed runtime dependencies, MIT.
- **[claude-skills](https://github.com/Quigleybits/custom_claude_skills)** `0.2.1` ([npm](https://www.npmjs.com/package/@quigleybits/claude-skills)) — **Published Claude Code skills (`/recon`, `/debrief`).** Non-destructive installer with Node and Python regression suites and tracked-file secret scanning (`npm run check`). MIT.

### Research & live product

- **[Where Agent Guarantees Break](https://doi.org/10.5281/zenodo.25424832)** ([The Mechanism Atlas](https://cs-ae-concept-map.vercel.app)) — *Transferring Computer Science Contracts to Agent Harnesses* (Dec 2026, CC BY 4.0). A paper and interactive atlas cataloguing 113 computing constructs, 73 mappings to agent engineering and 39 prototypes. *Live atlas & paper; code private.*
- **[Scosig](https://scosig.com)** — Customisable research-intelligence dashboard, scoped to each researcher's signal. In v0 alpha. *Live product; code private.*
<!-- WORK:END -->

<br>

## How I work
<!-- HOW:START -->
- **The maker never judges its own work.** Review runs in a separate context, often with a different provider. [Agent Co-op](https://github.com/Quigleybits/agent-coop) makes that a protocol.
- **Evidence, not assertion.** "Done" needs something you can re-check: a hash, a test run or a live link.
- **Evals before automation.** Anything that runs unattended is first tested against should-trigger and should-ignore cases.
- **State the limits.** The READMEs say what is unsupported, unverified or not yet built.
<!-- HOW:END -->

<br>

## Tech I reach for
<!-- TECH:START -->
*The first two rows are checkable in the repos above.*

| | |
|---|---|
| **Systems / CLI** | Rust (`std` & `no_std`), Linux (Landlock, namespaces, `openat2`), TUI, Go, Shell |
| **AI / LLM** | Claude Code, OpenAI Codex, xAI Grok, `pi`, MCP (Go SDK) |
| **Frontend** | Next.js, SvelteKit, Astro, Tailwind |
| **Backend** | Postgres (Supabase), Firebase, FastAPI |
| **Data & pipelines** | Python, SQLite, D3, GitHub Actions |
| **Infra** | Vercel, Cloud Run, Docker, Playwright, crates.io / PyPI / npm releases |

<!-- TECH:END -->

<br>

---

**Live:** [quigleybits.github.io/frn/](https://quigleybits.github.io/frn/) · [agent-coop.dev](https://agent-coop.dev) · [mclip.dev](https://mclip.dev) · [scosig.com](https://scosig.com) · [cs-ae-concept-map.vercel.app](https://cs-ae-concept-map.vercel.app)
