# AG-S visual design concepts

The five SVG files in [visual-atlas/](visual-atlas/) form a conceptual atlas for the proposed AG-S architecture and human-facing control plane. They are included in their original form, without edits.

**Important:** these pages are design artifacts. They are not screenshots of a functioning AG-S application, and the visual presence of a control does not prove that the corresponding backend behavior exists. Some diagrams include internal project labels and operational details; their inclusion is intentional and was explicitly authorized by the project owner.

## P-01 — Federated architecture

**Question:** How are the system boundaries intended to work?

Shows independent AI clients and development tools, the AG-S governance layer, handoffs, and canonical project sources.

[Open the original SVG](visual-atlas/arquitetura-ags.svg)

## P-02 — Runtime execution and security gates

**Question:** How should a task move through controlled execution?

Shows pre-flight checks, workspace boundaries, permission gates, human decisions, and audit evidence. This is a design representation, not proof that every gate is universally enforced by the connected tools.

[Open the original SVG](visual-atlas/pagina02-security-gates.svg)

## P-03 — Shared-record contracts and MCP

**Question:** How can independent clients exchange structured coordination context?

Shows contract governance, canonical record structures, an MCP registry, and a restricted adapter concept.

[Open the original SVG](visual-atlas/pagina03-contracts-mcp.svg)

## P-04 — Source of truth and provenance

**Question:** Where did a decision, artifact, or status claim come from?

Shows canonical repositories, snapshots, provenance, staged proposals, and human-reviewed promotion.

[Open the original SVG](visual-atlas/pagina04-provenance-sync.svg)

## P-05 — Control-plane UI

**Question:** What might a human-facing oversight interface look like?

Presents a proposed read-only dashboard and proposal inbox for reviewing project status, evidence, pending approvals, and blocked items.

[Open the original SVG](visual-atlas/pagina05-control-plane-ui.svg)

## Relationship to implementation

The five pages are visual specifications and communication artifacts. They can guide later implementation and review, but must remain clearly labeled as concepts until their represented workflows are implemented, tested, and supported by evidence.

The current public technical foundation is the shared-record contract v0.1.0. See [the contract package](../contracts/v0.1.0/README.md) and [the execution roadmap](EXECUTION_ROADMAP.md).
