# Privacy-First Email Intelligence (Public Overview)

![Status](https://img.shields.io/badge/status-public--safe-brightgreen)
![Scope](https://img.shields.io/badge/scope-redacted-blue)
![License](https://img.shields.io/badge/license-proprietary-lightgrey)

Privacy-preserving inbox automation with auditability, rollback, and PII boundaries. This public repo is a safe overview focused on governance design, not production code.

## What This Is
- Privacy-by-design data handling
- Auditable automation with rollback
- Safe AI usage with PII redaction

## Framework Alignment
- SOC 2: CC2, CC6, CC7
- NIST CSF: PR.DS, PR.AC, DE.CM
- ISO 27001: A.5, A.8, A.12, A.18

## High-Level Architecture (Redacted)

```mermaid
flowchart LR
  Inbox[Mailbox] --> Connector[Connector]
  Connector --> Classifier[Rules + AI]
  Classifier --> Actions[Tag/Route]
  Classifier --> Audit[Audit Log]
  Actions --> Inbox
```

## Governance Flow (Redacted)

```mermaid
sequenceDiagram
  participant Mailbox
  participant Classifier
  participant Audit
  participant Rollback
  Mailbox->>Classifier: New message
  Classifier->>Audit: Log decision
  Classifier->>Mailbox: Apply action
  Audit-->>Rollback: Enable reversal
```

## Threat Model (Redacted)

```mermaid
flowchart LR
  Mailbox --> Connector
  Connector --> Classifier
  Classifier --> Audit[(Audit Log)]
  Audit --> Rollback
```

## Compliance Mapping (Sample)

| Control | Evidence Signal | Purpose |
| --- | --- | --- |
| SOC2 CC2 | Audit trail | Change transparency |
| NIST PR.DS | PII redaction | Data protection |
| ISO A.12 | Log retention | Auditability |

## Example Outputs
- `examples/classification-summary.md`

## Scope and Redaction
- Includes architecture summary, privacy boundaries, and example outputs.
- No connectors, credentials, or production pipelines.
- Examples are synthetic and non-client.

## Key Decisions
- PII redaction before AI processing.
- All actions logged with rollback.
- Redacted public outputs to protect IP and privacy.

## Disclaimer
This is a public-safe overview. Do not use as a production system. No client data, proprietary logic, or production infrastructure details are included.
