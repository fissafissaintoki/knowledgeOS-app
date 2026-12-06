# KnowledgeOS — Artifact Registry and Governance

**System:** KnowledgeOS / GosseOS / Operator Fischer  
**Purpose:** Artifact registry, semantic knowledge control, drift prevention, and governance-based reuse of knowledge assets.  
**Owner:** Operator Fischer  
**Status:** documented registry / prototype foundation  
**Version:** v1.0  
**Created:** 2026-05-19  

---

## Current implementation scope

The files currently published here are Markdown documentation, YAML registries, governance
templates, and recorded verification examples. This repository does **not** contain a
Next.js application or a runnable Next.js package. The historical repository name
`knowledgeOS-app` is retained to preserve existing links.

The registry and checklists are reusable working material. They do not by themselves
implement automatic retrieval, a database service, model memory, or runtime enforcement.
Existing reports describe their own dated checks; they are not a current end-to-end
validation of every connected KYRON component.

**For reviewers:** start with [the artifact schema](registry/artifact_schema.yaml),
[the artifact registry](registry/artifacts.yaml), and
[the verification checklist](governance/verification_checklist.md).
The later sections describe the workflow and intended extension model.

---

## 1. What This Repository Is

This repository is the documented foundation for **KnowledgeOS**: a structured knowledge-management and artifact-governance layer for the Operator Fischer working architecture.

It is not a loose note collection.

It defines a controlled workflow for:

- registering knowledge artifacts
- preserving reusable patterns
- recording and reviewing terminology and version drift
- connecting artifacts semantically
- tracking canonical, active, deprecated, and archived assets
- specifying the evidence needed to reproduce outputs across AI systems and tools

Core principle:

```text
Human remains owner.
AI remains tool.
KnowledgeOS manages artifacts.
GosseOS manages execution logic.
Governance controls release quality.
```

---

## 2. Why KnowledgeOS Exists

Knowledge work tends to drift over time:

- old names reappear
- newer versions are ignored
- prompts, protocols, workflows, and architectures get mixed
- source locations become unclear
- AI-generated outputs lose connection to the original pattern
- reusable knowledge becomes scattered across chats, files, PDFs, repositories, and memory

KnowledgeOS provides a structured artifact model and review rules intended to reduce these problems. Applying those rules and verifying an outcome remain separate steps.

The standard transformation logic is:

```text
Raw Input
  ↓
Problem Class
  ↓
Mode
  ↓
Artifact
  ↓
Quality Check
  ↓
Governance
  ↓
Reuse
```

---

## 3. Repository Structure

The published documentation is organized into three areas:

- `registry/`: the artifact schema and index, terminology registries, pattern map,
  source registry, and artifact relationships.
- `governance/`: verification, drift, release, audit, risk, and public-safe review
  documents.
- `reports/`: the audit log and folders for drift reports, release records, and
  verification records.

The file links below identify the current documented structure. A report folder
or template is not, by itself, a completed verification or release record.

---

## 4. Core Files

The schema and the registry have separate versions: the schema declares
**v1.0**, while the registry declares **v1.1**. Neither label is a release version
for every file in this repository.

| File | Purpose |
|---|---|
| [registry/artifact_schema.yaml](registry/artifact_schema.yaml) | Metadata fields and allowed values; schema v1.0. |
| [registry/artifacts.yaml](registry/artifacts.yaml) | Artifact index, recorded states, source references, and open governance tasks; registry v1.1. |
| [registry/deprecated_terms.yaml](registry/deprecated_terms.yaml) | Terms to replace or retain only as historical references. |
| [registry/canonical_terms.yaml](registry/canonical_terms.yaml) | Approved terminology and naming guidance. |
| [registry/pattern_map.yaml](registry/pattern_map.yaml) | Reusable patterns and their relationships. |
| [registry/source_registry.yaml](registry/source_registry.yaml) | Source origins, traceability, and reuse conditions. |
| [registry/artifact_relations.yaml](registry/artifact_relations.yaml) | Relationships between registered artifacts. |
| [governance/verification_checklist.md](governance/verification_checklist.md) | Checks required before reuse or release. |
| [governance/drift_report_template.md](governance/drift_report_template.md) | Template for recording drift findings. |
| [governance/release_policy.md](governance/release_policy.md) | Release conditions, field updates, and owner approval. |
| [governance/audit_log_template.md](governance/audit_log_template.md) | Template for recording material changes. |
| [governance/risk_matrix.md](governance/risk_matrix.md) | Risk classification and review guidance. |
| [governance/public_safe_policy.md](governance/public_safe_policy.md) | Review rules for material intended for public presentation. |
| [reports/audit_log.yaml](reports/audit_log.yaml) | Dated audit entries. |
| [reports/drift_reports/README.md](reports/drift_reports/README.md) | Drift-report storage conventions and template. |
| [reports/release_records/README.md](reports/release_records/README.md) | Release-record storage conventions and template. |
| [reports/verification_records/README.md](reports/verification_records/README.md) | Verification-record storage conventions and template. |

---

## 5. Artifact Status Model

The [schema](registry/artifact_schema.yaml) defines two separate fields.
Workflow labels such as “Raw → Draft → Checked → Verified” describe the review
process; they are not all valid values for the same field.

### Lifecycle field: `status`

| Allowed value | Meaning |
|---|---|
| `draft` | Structured but incomplete artifact. |
| `experimental` | Artifact under evaluation; the label does not establish verification. |
| `active` | Artifact in current use, subject to its verification state and reuse limits. |
| `canonical` | Owner-approved source of truth, requiring verified evidence. |
| `deprecated` | Replaced or outdated artifact; historical or migration use only. |
| `archived` | Retained for historical reference. |

### Review field: `verification_status`

| Allowed value | Meaning |
|---|---|
| `unchecked` | Captured but not reviewed. |
| `checked` | Basic checks recorded; reuse remains limited by the documented conditions. |
| `verified` | Required checks recorded as passed for the stated scope. |
| `conflict` | Unresolved source, terminology, drift, or governance problem; reuse is blocked. |

`raw` describes incoming material, not a permitted `status` value. A newly
registered draft can use `status: draft` with `verification_status: unchecked`.
Similarly, `checked`, `verified`, and `conflict` belong in
`verification_status`, not in `status`.

For example, the [release policy](governance/release_policy.md) records a
reviewed artifact in current use as:

```yaml
status: active
verification_status: checked
```

Canonical release additionally requires `verification_status: verified` and
the human owner's approval. Setting a field does not itself perform a review
or grant a release.

---

## 6. Artifact Registry Logic

Each reusable artifact must be represented with metadata such as:

```yaml
artifact_id: "KOS-0001"
title: "Artifact title"
system: "KnowledgeOS / GosseOS / Operator Fischer"
artifact_type: "Prompt | SOP | Framework | Dossier | PDF | Code | Research Note | Checklist | Workflow | Protocol | Architecture | Governance Rule"
status: "canonical | active | draft | experimental | deprecated | archived"
version: "v1.0"
owner: "Operator Fischer"
created_at: "YYYY-MM-DD"
updated_at: "YYYY-MM-DD"
source_location: "GitHub | Datei | Chat | PDF | Memory | Notiz | External Source | Local System"
summary: "Short artifact description"
core_patterns:
  - "Pattern 1"
linked_artifacts:
  - "KOS-0002"
risk_level: "low | medium | high"
drift_risk: "low | medium | high"
verification_status: "unchecked | checked | verified | conflict"
governance_notes: "Release notes, constraints, conflicts, or review requirements"
reuse_rules:
  use_when:
    - "When to use this artifact"
  do_not_use_when:
    - "When not to use this artifact"
```

---

## 7. Drift-Control Logic

The documented review process covers these drift types:

| Drift Type | Meaning |
|---|---|
| Terminology Drift | Old, deprecated, or inconsistent terms reappear. |
| Version Drift | Outdated versions are used instead of current ones. |
| Pattern Drift | Core logic changes without traceability. |
| Source Drift | Source becomes unclear, stale, or unverifiable. |
| Governance Drift | Human-owner principle, risk controls, or release rules weaken. |
| Output Drift | Output no longer follows the required artifact format. |
| Scope Drift | A simple prompt becomes a workflow or architecture without reclassification. |
| Public/Private Drift | Internal terminology leaks into public-facing outputs. |
| Credential Drift | Professional claims become overstated or false. |
| Automation Drift | Tool authority becomes too broad or unaudited. |

---

## 8. Deprecated-Term Governance

The file [registry/deprecated_terms.yaml](registry/deprecated_terms.yaml) controls terms that must not return as active system language.

Examples:

| Deprecated Term | Replacement Direction |
|---|---|
| `AgentOS` | Use `GosseOS`, `KnowledgeOS`, `Agent-Layer`, `Multi-Agent Orchestration`, or `Protocol Layer` depending on context. |
| `AI decides` | Use `AI supports decision preparation`; human owner decides. |
| `autonomous full control` | Use `supervised execution`, `human-approved automation`, or `bounded tool execution`. |
| `Memory dump` | Use `curated memory extract` or `KnowledgeOS artifact entry`. |
| `Prompt only` | Classify correctly as Prompt, Protocol, Skill, Workflow, or Architecture. |

---

## 9. Release Flow

Apply the detailed conditions in the
[release policy](governance/release_policy.md):

1. Capture the input and prepare a draft artifact.
2. Check its schema, sources, terminology, and possible drift.
3. Record the findings and complete the verification checklist.
4. Update the registry with the lifecycle `status` and the separate
   `verification_status` supported by those findings.
5. Obtain the human owner's decision where the release policy requires it,
   including approval before setting `status: canonical`.

A passed review updates `verification_status`; it does not automatically make
an artifact canonical. An unresolved conflict is recorded as
`verification_status: conflict` and blocks reuse.

Canonical release rule:

> AI may recommend a status. Only the human owner approves canonical release.

---

## 10. Current Core Artifacts

The initial core entries below are a subset of the
[artifact registry](registry/artifacts.yaml). The table shows recorded lifecycle
labels; consult each registry entry for its version, source, verification state,
and reuse conditions.

| ID | Artifact | Status |
|---|---|---|
| KOS-0001 | KnowledgeOS Artifact Registry Schema | canonical |
| KOS-0002 | KnowledgeOS Artifact Registry | active |
| KOS-0003 | GosseOS Operator Governance Matrix v1 | canonical |
| KOS-0004 | Multi-Model Cooperation Protocol | active |
| KOS-0005 | Prompterator Master Spec v1.0 | active |
| KOS-0006 | Operator Fischer Harness | active |
| KOS-0007 | Corporate Output Masterprompt v1.1 | canonical |
| KOS-0008 | Operator Fischer Professional Positioning Constraints | canonical |
| KOS-0009 | Supply Chain AI Operating System Masterprompt | active |
| KOS-0010 | AgentOS Legacy Naming | deprecated |

---

## 11. How To Add A New Artifact

1. Create or identify the artifact.
2. Assign a new `artifact_id`.
3. Fill the fields defined in the [artifact schema](registry/artifact_schema.yaml).
4. Add the entry to the [artifact registry](registry/artifacts.yaml).
5. Scan terminology against [deprecated terms](registry/deprecated_terms.yaml).
6. Run the [verification checklist](governance/verification_checklist.md).
7. Create a [drift report](governance/drift_report_template.md) if the artifact is
   reusable or high-impact.
8. Apply the [release policy](governance/release_policy.md).
9. Record both fields separately: `status` must be `canonical`, `active`,
   `draft`, `experimental`, `deprecated`, or `archived`;
   `verification_status` must be `unchecked`, `checked`, `verified`, or
   `conflict`. Use the checks and approval requirements described above.

---

## 12. Quality Gates

A reusable artifact must pass these gates:

- metadata complete
- source traceable
- artifact type correctly classified
- deprecated terms resolved
- linked artifacts reviewed
- drift risk assessed
- reuse and non-use rules defined
- governance notes written
- human owner principle preserved

A canonical artifact additionally requires explicit owner approval.

---

## 13. Existing Extensions and Further Work

The terminology, pattern, source, and relationship registries, the additional
governance documents, and the report folders listed in Sections 3 and 4 are
already present. They should not be read as a list of unimplemented future
directories.

The [artifact registry](registry/artifacts.yaml) records further work under
`open_governance_tasks`, including source consolidation and explicit artifact
files. Those task entries are a planning record, not evidence that the work has
been completed.

The original extension outline also proposes prompt libraries for
masterprompts, handoffs, and validators. Any additional content should be
documented through concrete files, source references, and the existing review
process before it is presented as an implemented capability.

---

## 14. Operating Standard

KnowledgeOS should be used whenever a piece of knowledge is intended to become reusable.

Use simple notes for raw capture.
Use artifacts for anything that must be found, trusted, versioned, governed, or reused.

Operational rule:

```text
No reusable knowledge without ID.
No canonical artifact without verification.
No release without owner approval.
No deprecated term as active system language.
```

---

## 15. Change Log

| Date | Version | Change | Owner |
|---|---|---|---|
| 2026-05-19 | v1.0 | Initial KnowledgeOS repository README created. | Operator Fischer |

