# AntiGravity System (AG-S)

**A local-first exploration of coordinated work across multiple AI assistants and development tools, with shared context, explicit permissions, human governance, and traceable handoffs.**

AG-S began during the development of an earlier software project with a practical question:

> Could multiple AI chatbots and development tools be used in one place, sharing relevant context, folders, and files, without constantly switching between applications?

That question led to an exploration of what different clients and tools actually make possible. The project gradually evolved into a proposed federated coordination system: a way to organize project context, tasks, handoffs, permissions, decisions, and evidence while each project keeps authority over its own code, data, and canonical records.

AG-S is an early-stage project. Its integrated workflow has so far been exercised only in the author's local development environment. The complete canonical working environment is maintained separately and is not published here. This repository is a curated public edition, not a mirror of private working materials or a production-ready platform.

## What AG-S explores

- **Shared context without assumed shared memory:** exchange relevant records and artifacts across independent clients.
- **Project sovereignty:** each project retains its own canonical repository, data, and rules.
- **Human governance:** consequential actions require explicit human approval.
- **Least privilege:** tools and agents receive only the capabilities needed for a defined task.
- **Evidence-led completion:** claims are checked against acceptance criteria and traceable evidence.
- **Interoperability:** versioned records describe projects, tasks, agents, tools, artifacts, and evidence.

No client automatically inherits another client's memory, credentials, tools, or permissions. Actual integration capabilities depend on each host and its permission model.

## Visual atlas

The five original diagrams below are conceptual design artifacts. They describe the intended architecture and control-plane experience; they are not screenshots of a deployed application and do not prove that every represented control is implemented.

<details>
<summary>P-01 · Federated architecture</summary>

![AG-S federated architecture](docs/visual-atlas/arquitetura-ags.svg)

</details>

<details>
<summary>P-02 · Runtime execution and security gates</summary>

![AG-S runtime and security gates](docs/visual-atlas/pagina02-security-gates.svg)

</details>

<details>
<summary>P-03 · Shared-record contracts and MCP</summary>

![AG-S contracts and MCP](docs/visual-atlas/pagina03-contracts-mcp.svg)

</details>

<details>
<summary>P-04 · Source of truth and provenance</summary>

![AG-S provenance and sync](docs/visual-atlas/pagina04-provenance-sync.svg)

</details>

<details>
<summary>P-05 · Control-plane UI concept</summary>

![AG-S control plane UI](docs/visual-atlas/pagina05-control-plane-ui.svg)

</details>

See [the visual atlas guide](docs/DESIGN_CONCEPTS.md) for the purpose and limitations of each page.

## Technical foundation included here

- Federated architecture and governance documentation.
- Shared-record contract v0.1.0 using JSON Schema Draft 2020-12.
- Seven schema documents: a shared envelope and six record types.
- Seven synthetic example records.
- A reproducible Python validator and machine-readable validation output.
- Versioning, provenance, security, and change-control guidance.

The contract covers project profiles, tasks, agent capabilities, MCP server metadata, artifact manifests, and evidence. It is an initial interoperability foundation, not a complete runtime.

Start with the [contract overview](contracts/v0.1.0/README.md) and [validation notes](docs/VALIDATION.md).

## Maturity and limitations

AG-S is an early-stage research and engineering project. The integrated workflow has so far been exercised only on the author's local development environment. This public edition is documentation- and contract-focused; it is not a hosted platform, generally available coordination service, or production agent runtime.

The diagrams are conceptual. This snapshot does not establish general compatibility across AI clients, clean-environment reproducibility of the integrated workflow, or multi-user deployment.

The shared-record contract validator was run from this public snapshot in GitHub Actions on 2026-11-29. The run passed all seven schema checks, all seven synthetic examples, and all 18 negative tests. This validates the contract package only; it does not validate the integrated AG-S workflow or a production service. See the [run and detailed results](docs/VALIDATION.md).

No verified third-party adopters, downstream dependency counts, package-download metrics, or external contributor metrics are claimed.

## Repository map

- [Architecture](docs/ARCHITECTURE.md)
- [Governance and security](docs/GOVERNANCE.md)
- [Execution roadmap](docs/EXECUTION_ROADMAP.md)
- [Current status](docs/STATUS.md)
- [Visual design concepts](docs/DESIGN_CONCEPTS.md)
- [Shared-record contract v0.1.0](contracts/v0.1.0/README.md)
- [Validation evidence and limitations](docs/VALIDATION.md)
- [Snapshot provenance](docs/SOURCE_SNAPSHOT.md)
- [Contribution guide](CONTRIBUTING.md)
- [License scope](LICENSE_STATUS.md)

## License

Project-authored material in this repository is licensed under the Apache License 2.0. See [LICENSE](LICENSE) and [license scope](LICENSE_STATUS.md). External assets, third-party dependencies, trademarks, and excluded private materials are not relicensed by this statement.
