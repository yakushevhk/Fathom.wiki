# Roadmap

This document outlines the current state of the Fathom project, the planned feature roadmap, and how to get involved in development.

---

## Current State — v0.2.0

Fathom is currently at **v0.2.0**, a functional autonomous research agent with a mature 12-crate Rust workspace. The project was renamed from `parallel-research` to **Fathom** in this release.

### What's already built

| Area | Status | Details |
|------|--------|---------|
| **Core agent loop** | ✅ Stable | Hierarchical sub-agents with 5 roles (coordinator, researcher, analyst, verifier, writer), JoinSet-based runtime, broadcast message bus |
| **Search backends** | ✅ 7 backends | Linkup, Exa, Tavily, Serper, Brave, Parallel.ai, DuckDuckGo — unified `web_search` tool with hybrid and smart modes |
| **Tool system** | ✅ 63 tools (57 built-in + 6 computer) | Web, browser (CDP), computer use, filesystem, shell, code analysis, OSINT, memory, vision, git, PDF, REPL, contacts, agent control |
| **OSINT/Lead generation** | ✅ Complete | Email/phone/social extraction, verification, deduplication, CRM push (amoCRM, Bitrix24, HubSpot), Goal Mode |
| **Semantic memory** | ✅ Complete | Hybrid search (vector + BM25 + RRF), absorb pipeline, entity graph, append-only versioning, digest, GC |
| **Context management** | ✅ Complete | CJK-aware token counting, tool output truncation, Hermes-style compaction, anti-thrashing, stall detection |
| **HTTP API** | ✅ Complete | Axum REST API, SSE streaming, auth, rate limiting, Prometheus metrics, mid-run steering, approval/QA endpoints |
| **TUI** | ✅ Complete | Ratatui-based, agent tree view, token sparkline, live streaming, session replay, approval flow, question tool |
| **Background jobs** | ✅ Complete | SQLite-backed durable jobs, detached runners, self-healing retries with task augmentation, full CLI |
| **MCP** | ✅ Complete | Client (stdio/HTTP/OAuth2) and server (`mcp-serve`) — both sides of the protocol |
| **Persistence** | ✅ Complete | SQLite (WAL) + PostgreSQL, contact database, session history, jobs database |
| **LLM abstraction** | ✅ Complete | OpenAI-compatible provider, retry logic, streaming, factory, concurrency semaphore |
| **Export/Notifications** | ✅ Complete | PDF/HTML/JSON/DOCX export, SMTP/Telegram/webhook notifications, lifecycle hooks |
| **LSP integration** | ✅ Complete | LSP client with auto-detection and auto-installation of language servers |
| **Testing** | ✅ 1,499 test annotations | Unit, integration, E2E, property-based, live tests across all crates |
| **Documentation** | ✅ Comprehensive | Architecture, installation, configuration, usage, tools, HTTP API, OSINT/leadgen, memory, benchmarks, development, TUI, MCP, troubleshooting, changelog, guides |

### Performance baseline (v0.2.0)

| Measurement | Result |
|-------------|--------|
| Tool dispatch overhead (batched) | ~0.75 µs/call |
| ToolCall args serde round-trip | ~752 ns |
| I/O batch speedup (tokio tasks) | 3.06× vs sequential |
| CPU batch speedup (tokio tasks) | 3.78× vs sequential |
| Feed parsing throughput | 1,077,586 items/s |
| HTML selector throughput | 245–531k rows/s |
| `code_symbols` (240 files) | 7.2 ms |
| `repo_map` (240 files) | 34.2 ms |
| Memory absorb | 94–1020 µs/fact |
| Memory hybrid search @ 1K | 1.6–2.3 ms |
| Memory digest | ~4.8 ms |
| Total Rust LOC | 115,149 (189 files) |

---

## Short-term Roadmap (v0.3 – v0.5)

These are the features and improvements planned for the next several releases — roughly the next 3–6 months of development.

### TUI refinements

| Feature | Priority | Description |
|---------|----------|-------------|
| **Search results panel** | High | Dedicated panel showing search results from all backends, with filtering and sorting |
| **Memory browser** | High | Interactive memory graph visualization, entity browser, fact timeline |
| **Multi-session management** | Medium | Tabbed or split-view sessions, session comparison, merge results |
| **Customizable keybindings** | Medium | User-configurable keybindings via config file |
| **Theme support** | Medium | Light/dark themes, customizable color schemes |
| **Mobile/responsive view** | Low | Compact TUI layout for smaller terminals (e.g., SSH from phone) |
| **Inline image preview** | Low | Show browser screenshots and vision analysis results inline in the TUI |

### Additional search backends

| Backend | Priority | Notes |
|---------|----------|-------|
| **Google Search API** | High | Official Google Custom Search / Programmable Search Engine |
| **Bing Search API** | Medium | Microsoft Azure Cognitive Search |
| **SearXNG** | Medium | Self-hosted meta-search engine integration |
| **Yandex Search** | Medium | Russian-language search engine |
| **Naver Search** | Low | Korean-language search engine |
| **Baidu Search** | Low | Chinese-language search engine |
| **Qwant** | Low | Privacy-focused European search engine |
| **Mojeek** | Low | Independent search engine with unique index |

### Additional CRM integrations

| CRM | Priority | Notes |
|-----|----------|-------|
| **Salesforce** | High | Most requested CRM integration |
| **Pipedrive** | Medium | Popular for small-to-medium sales teams |
| **Zoho CRM** | Medium | Growing market share in emerging markets |
| **Freshsales** | Medium | Part of Freshworks suite |
| **Notion** | Medium | Not strictly a CRM, but widely used for contact management |
| **Airtable** | Low | Flexible database/spreadsheet hybrid |
| **Monday.com** | Low | Popular project management with CRM features |
| **SugarCRM** | Low | Enterprise-focused |

### Multi-language support

| Feature | Priority | Description |
|---------|----------|-------------|
| **Provider-specific system prompts** | High | Language-optimized system prompts (Chinese, Russian, Spanish, etc.) |
| **Improved CJK token counting** | High | Better handling of mixed-language content, expanded model coverage |
| **Arabic/RTL support** | Medium | Right-to-left text in TUI, export, and memory |
| **Localized error messages** | Medium | Configurable error message language |
| **Multi-language document parsing** | Medium | Improved extraction from non-English documents |
| **Cyrillic/Chinese entity extraction** | Medium | Better name, company, and location extraction for non-Latin scripts |

### API SDKs

| SDK | Priority | Notes |
|-----|----------|-------|
| **Python SDK** | High | Most requested — `pip install fathom-client` |
| **TypeScript/JS SDK** | High | For web dashboards and Node.js automation |
| **Go SDK** | Medium | For Go-based automation and infrastructure tools |
| **Rust SDK** | Medium | Crate published to crates.io |
| **CLI client library** | Low | Embeddable Fathom client for other Rust projects |

### CI/CD pipeline

| Feature | Priority | Description |
|---------|----------|-------------|
| **GitHub Actions CI** | High | Lint, test, build, benchmark across all platforms |
| **Automated release builds** | High | Pre-built binaries for Linux (x86_64, aarch64), macOS (x86_64, arm64) |
| **Docker image publishing** | High | Automated builds to Docker Hub / GitHub Container Registry |
| **Cross-compilation** | Medium | Pre-built binaries for additional targets (FreeBSD, Windows) |
| **Benchmark regression detection** | Medium | Automated benchmark comparison on PRs |
| **Code coverage reporting** | Medium | Coverage thresholds and reports |

---

## Medium-term Roadmap (v0.6 – v1.0)

These features are planned for the run-up to the v1.0 stable release.

### Web GUI

| Feature | Priority | Description |
|---------|----------|-------------|
| **Full web dashboard** | High | Complete dashboard replacing the current minimal Astro page |
| **Session management UI** | High | Create, monitor, cancel, and compare sessions from the browser |
| **Agent tree visualization** | High | Interactive tree view of the agent hierarchy (D3.js or similar) |
| **Memory graph explorer** | Medium | Interactive entity graph visualization with search |
| **Contact/lead browser** | Medium | Browse, search, and export contacts from the web UI |
| **Job management UI** | Medium | Monitor and manage background jobs from the dashboard |
| **Configuration editor** | Medium | Web-based config file editor with schema validation |
| **User management** | Medium | Multi-user authentication and permissions for the web UI |
| **Real-time collaboration** | Low | Multiple users viewing/managing the same session |

### Plugin system

| Feature | Priority | Description |
|---------|----------|-------------|
| **Plugin API** | High | Stable ABI for third-party plugins (Rust, WASM, or Python) |
| **Plugin registry** | High | Central registry of community plugins, installable from CLI |
| **Tool plugins** | High | Third-party tools that register into the tool registry |
| **Search backend plugins** | Medium | Custom search backends as plugins |
| **CRM plugin SDK** | Medium | Write custom CRM integrations without modifying core code |
| **Export format plugins** | Medium | Custom export formats (e.g., CSV, XML, custom templates) |
| **Notification channel plugins** | Medium | Custom notification channels (Slack, Discord, SMS, etc.) |
| **Lifecycle hook plugins** | Low | Subprocess hooks as plugins with richer API |

### Webhooks

| Feature | Priority | Description |
|---------|----------|-------------|
| **Outbound webhooks** | High | Configurable webhook events (session complete, finding discovered, error, etc.) |
| **Webhook HMAC signing** | High | Signed payloads for verification |
| **Webhook retry policy** | Medium | Configurable retry with exponential backoff |
| **Webhook event filtering** | Medium | Filter which events trigger webhooks by session type, agent role, etc. |
| **Webhook rate limiting** | Low | Per-endpoint rate limiting for downstream service protection |

### Improved memory system

| Feature | Priority | Description |
|---------|----------|-------------|
| **Multi-modal memory** | Medium | Store and search images, embeddings, and structured data in memory |
| **Memory time-travel** | Medium | View memory state at any point in time (snapshot-based) |
| **Cross-session inference** | Medium | Memory automatically connects facts across sessions (e.g., "this person from session A works at the company from session B") |
| **Memory export/import** | Medium | Export and share memory stores between Fathom instances |
| **Memory compression** | Low | Compress old/less-important memories to save space |
| **Federated memory** | Low | Shared memory across multiple Fathom instances |

### Team collaboration features

| Feature | Priority | Description |
|---------|----------|-------------|
| **Shared PostgreSQL backend** | High | Multiple users sharing the same session/job/memory/contact database |
| **User accounts** | Medium | Per-user sessions, configs, and profiles |
| **Session sharing** | Medium | Share a session (read-only or read-write) with another user |
| **Commenting/annotation** | Medium | Add notes and comments to findings, contacts, and sessions |
| **Role-based access** | Medium | Admin, researcher, viewer roles with different permissions |
| **Audit log** | Medium | Track who did what across all sessions |
| **Team dashboard** | Low | Team-wide view of all active and completed research |

### Benchmarking automation

| Feature | Priority | Description |
|---------|----------|-------------|
| **Automated benchmark suite** | High | Run benchmarks on every PR, compare against baseline |
| **Benchmark dashboard** | High | Historical benchmark results with trend visualization |
| **Real-world scenario benchmarks** | Medium | End-to-end benchmarks with real search backends (mock LLM) |
| **Memory scalability benchmarks** | Medium | Benchmark memory operations at 10K, 100K, 1M fact scales |
| **Multi-agent scalability** | Medium | Benchmark agent tree performance at 50, 100, 200 agents |
| **Long-running stability tests** | Medium | 24-hour+ endurance tests to detect memory leaks and resource exhaustion |
| **Regression detection alerts** | Low | Automated alerts when benchmark results deviate from baseline |

---

## Long-term Vision (v1.0+)

These are aspirational goals for the project beyond the v1.0 stable release.

### v1.0 — Stable Foundation

The v1.0 milestone represents a **stable, production-ready** release with:

- [ ] Stable plugin API and plugin registry
- [ ] Full web GUI with session management and agent visualization
- [ ] Python, TypeScript, Go, and Rust SDKs
- [ ] GitHub Actions CI/CD with automated releases and benchmarks
- [ ] Salesforce, Pipedrive, Zoho CRM integrations
- [ ] Webhook system with HMAC signing and retry
- [ ] Multi-language support and improved CJK/RTL handling
- [ ] Team collaboration features (shared PostgreSQL, user accounts, session sharing)
- [ ] Comprehensive benchmark automation
- [ ] API stability guarantees (semver)

### v1.x — Ecosystem Expansion

- **Plugin marketplace** — Community-contributed tools, search backends, CRM integrations, and export formats installable via CLI
- **Desktop application** — Native GUI (Tauri or Electron) wrapping the HTTP API + dashboard
- **Mobile companion** — Mobile app for monitoring sessions and approving tool calls
- **Enterprise features** — SSO (SAML/OIDC), audit logging, compliance reporting, RBAC
- **Cloud-native deployment** — Helm charts for Kubernetes, Terraform modules, managed deployment guide
- **Multi-modal agents** — Agents that can process images, audio, video, and documents natively
- **Custom agent roles** — User-defined agent roles with custom behaviors and tool access
- **Workflow automation** — Visual workflow builder for complex research pipelines

### v2.x — Next Generation

- **Self-improving agents** — Agents that learn from past sessions and improve their planning and tool selection
- **Distributed execution** — Agent tree distributed across multiple machines (leader-worker architecture)
- **Real-time collaboration** — Multiple users simultaneously steering the same session
- **Federated search** — Query multiple Fathom instances across organizations
- **Custom LLM fine-tuning** — Fine-tune models on your domain's research patterns
- **Autonomous mode** — Agents that run 24/7, monitoring sources and reporting findings unprompted
- **Knowledge graph export** — Export the entity graph as standard RDF/OWL for integration with knowledge management systems

---

## Contribution Guide

Fathom is an open-source project (Elastic License 2.0) and contributions of all kinds are welcome — code, documentation, bug reports, feature requests, and community support.

### Code of Conduct

All contributors are expected to follow the [Rust Code of Conduct](https://www.rust-lang.org/policies/code-of-conduct). Be respectful, constructive, and inclusive.

### Ways to contribute

| Area | How to help |
|------|-------------|
| **Code** | Implement features, fix bugs, improve performance, refactor |
| **Documentation** | Improve docs, write guides, fix typos, translate |
| **Testing** | Write tests, run benchmarks, report edge cases |
| **Bug reports** | Reproduce issues, provide logs, suggest fixes |
| **Feature requests** | Describe use cases, propose designs, discuss trade-offs |
| **Community** | Answer questions, review PRs, help new contributors |
| **Integrations** | Add search backends, CRM integrations, export formats |
| **Plugins** | Build plugins once the plugin API is stable |

### Development setup

```bash
# Prerequisites
# - Rust 1.75+ (install via rustup)
# - Optional: pandoc (for PDF/DOCX export), ripgrep, python3, node, Chrome

# Clone the repository
git clone <repo-url>
cd fathom

# Debug build
cargo build

# Run tests
cargo test --workspace

# Check lints
cargo clippy --workspace

# Format code
cargo fmt
```

### Project structure

```
fathom/
├── src/                    # CLI entry point (main.rs + bench.rs)
├── crates/                 # 12-crate workspace
│   ├── core/               # Types, config, memory, export, CRM
│   ├── llm/                # LLM provider abstraction
│   ├── agent/              # Agent runtime, coordinator, IPC
│   ├── tools/              # 63 tools (57 built-in + 6 computer), tool registry, search engine
│   ├── memory/             # Long-term semantic memory
│   ├── mcp/                # Model Context Protocol (client + server)
│   ├── persistence/        # SQLite + PostgreSQL storage
│   ├── server/             # HTTP API (Axum)
│   ├── tui/                # Terminal UI (ratatui)
│   ├── lsp/                # LSP integration
│   ├── governance/         # Policy engine, audit trail, credentials vault
│   └── supervisor/         # Docker-based computer provisioning, health checks
├── tests/                  # E2E and integration tests
├── docs/                   # Documentation
└── Cargo.toml              # Workspace manifest
```

### Making changes

1. **Pick an issue** — Look at the [GitHub Issues](https://github.com/yakushevhk/Fathom/issues) page for open tasks. Issues tagged `good first issue` are a great starting point.

2. **Discuss** — For significant changes, open a discussion or comment on the issue before writing code. This avoids wasted effort on approaches that won't be accepted.

3. **Branch** — Create a feature branch from `main`:

   ```bash
   git checkout -b feat/my-feature
   ```

4. **Code** — Follow the existing conventions:
   - Keep the crate dependency DAG clean (no circular dependencies)
   - Use `async_trait` for async trait methods
   - Add `#[serde(default)]` to new config fields
   - Write tests for new functionality
   - Document public APIs with doc comments

5. **Test** — Run the full test suite before submitting:

   ```bash
   cargo test --workspace
   cargo clippy --workspace
   cargo fmt
   ```

6. **Submit** — Open a pull request against `main` with a clear description of the change and any related issues.

### Testing guidelines

| Test type | What to test | When to write |
|-----------|--------------|---------------|
| Unit tests | Individual functions, edge cases, error handling | Always for new code |
| Integration tests | Cross-crate interactions, database operations | For new features with side effects |
| E2E tests | Full research pipeline with MockLlm | For agent-level behavior changes |
| Property-based tests | Invariants, round-trip serialization, state machines | For complex business logic |
| Benchmark tests | Performance-critical paths, regression prevention | For performance-sensitive changes |

### Pull request guidelines

- **One PR per feature** — Keep changes focused and reviewable
- **Write tests** — New features should include tests; bug fixes should include a regression test
- **Update docs** — If the user-facing behavior changes, update the relevant documentation
- **Update the changelog** — Add an entry to `docs/CHANGELOG.md` under the appropriate section
- **Keep it small** — PRs under 500 lines are easier to review. Split large changes into multiple PRs
- **No breaking changes** — Maintain backward compatibility within the same minor version

### Commit conventions

Fathom follows [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add Salesforce CRM integration
fix: handle empty tool output in extract_contacts
docs: update OSINT lead generation guide
test: add property-based tests for absorb pipeline
perf: reduce memory overhead in hybrid search
refactor: extract contact dedup into separate module
chore: update dependencies
```

---

## How to Get Involved

### Quick start

1. **Build from source** and run a research query:

   ```bash
   git clone <repo-url>
   cd fathom
   cargo build --release
   ./target/release/fathom run "What is the current state of AI agent frameworks?" --output ./test/
   ```

2. **Explore the codebase** — Start with `src/main.rs` for the CLI entry point, then dive into the crate that interests you most.

3. **Run the tests** to verify your setup:

   ```bash
   cargo test --workspace
   ```

4. **Check the issues** — Look for issues tagged `good first issue` or `help wanted`.

### Communication channels

| Channel | Purpose |
|---------|---------|
| **GitHub Issues** | Bug reports, feature requests, task tracking |
| **GitHub Discussions** | Q&A, design discussions, community support |
| **Pull Requests** | Code contributions, documentation improvements |

### Areas especially needing help

These are areas where contributions would have the most impact:

**High priority:**
- **Additional search backends** — Implementing new search backends is self-contained and has clear patterns to follow
- **CRM integrations** — The CRM trait is well-defined; adding a new provider requires implementing ~5 methods
- **Documentation** — Improving existing docs, writing tutorials, creating video guides
- **Testing** — Increasing test coverage, especially in edge cases and error handling

**Medium priority:**
- **Plugin system** — Designing and implementing the plugin API and registry
- **Web GUI** — Building out the dashboard with more features
- **API SDKs** — Wrapping the HTTP API in Python, TypeScript, and Go libraries
- **Benchmark automation** — Setting up CI benchmark infrastructure

**Good for new contributors:**
- **Bug fixes** — Many issues are small, well-scoped fixes
- **Test improvements** — Adding test coverage for specific edge cases
- **Documentation** — Writing examples, improving doc comments, fixing typos
- **Small features** — Adding a new export format, notification channel, or tool option

---

## Release Cadence

| Version | Timeline | Focus |
|---------|----------|-------|
| **v0.2.0** | August 2026 | Project rename, documentation enrichment, initial release |
| **v0.3.0** | Q3–Q4 2026 | TUI refinements, additional search backends, Python SDK |
| **v0.4.0** | Q4 2026–Q1 2027 | Plugin system MVP, web GUI improvements, CI/CD pipeline |
| **v0.5.0** | Q1–Q2 2027 | Webhooks, team collaboration features, additional CRM integrations |
| **v0.6.0** | Q2–Q3 2027 | Multi-language support, benchmark automation, API SDKs |
| **v1.0.0** | Q3–Q4 2027 | Stable API, plugin registry, full web GUI, production readiness |

*Note: Timeline is approximate and depends on contributor availability. Releases will happen when the planned features are ready, not on a fixed schedule.*

---

## Feedback and Feature Requests

The roadmap is a living document. If you have a feature request, use case, or suggestion:

1. **Open a GitHub Issue** with the `enhancement` or `feature-request` label
2. **Describe the use case** — What problem are you trying to solve? How would the feature work?
3. **Discuss trade-offs** — If you've considered alternatives, share your reasoning

The maintainers review all feature requests and adjust the roadmap based on community interest and contribution capacity.

---

*This roadmap is maintained by the Fathom project maintainers. Last updated: August 2026.*