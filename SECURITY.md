# Security Policy

## Veil Routing Protocol (VRP) — Jumping VPN

**Author & Architect:** Vitalijus Riabovas

**Security Model:** Continuity-First / Zero Trust

**Classification:** Public Security Policy

---

## 1. Purpose

This document defines the security reporting policy, responsible disclosure process, and authorized evaluation boundaries for the official VRP public website.

VRP is an independently developed networking architecture focused on transport-independent session continuity, authority integrity, deterministic recovery, and secure distributed communication.

The fundamental architectural principle is:

**SESSION ≠ TRANSPORT**

Security claims must remain bounded by verified evidence, declared assumptions, and documented limitations.

---

## 2. Scope

This repository contains:

- The official VRP public website.
- Public project documentation.
- A conceptual interactive demonstration.
- Public engineering information.
- Website deployment infrastructure.
- Proprietary licensing information.

This repository does not distribute the Protected Core, private protocol implementation, or production VPN runtime.

The public website must not be interpreted as a deployed VPN service or an unrestricted protocol testing environment.

---

## 3. Supported Versions

Security maintenance applies to the current public website and the current main branch of this repository.

| Component | Security Scope |
|---|---|
| Current public website | Supported |
| Current main branch | Supported |
| Historical website versions | Not actively maintained |
| Conceptual browser laboratory | Public demonstration |
| Protected Core | Private and separately controlled |
| External evaluation environments | Explicit authorization required |

Support does not constitute a commercial service-level agreement or a guarantee of uninterrupted availability.

---

## 4. Responsible Vulnerability Disclosure

Security researchers are encouraged to report suspected vulnerabilities privately and responsibly.

Relevant reports may include:

- Cross-site scripting.
- Malicious content injection.
- Unsafe external dependencies.
- Website integrity violations.
- Unauthorized information exposure.
- Deployment integrity failures.
- Authentication or authorization weaknesses within authorized evaluation environments.
- Evidence tampering or verification inconsistencies.
- Violations of publicly declared security invariants.

Reports should distinguish confirmed observations from assumptions and unverified hypotheses.

---

## 5. Reporting a Vulnerability

Primary security contact:

**jumpingvpn@proton.me**

Secondary contact:

**riabovasvitalijus@gmail.com**

Recommended email subject:

`[VRP SECURITY] Responsible Vulnerability Disclosure`

Where possible, include:

- A concise vulnerability description.
- The affected public component.
- The affected URL or repository revision.
- Date and time of observation.
- Reproducible, non-destructive steps.
- Expected and observed behavior.
- Potential security impact.
- Relevant sanitized evidence.
- Suggested mitigation, if available.

Do not include credentials, private keys, access tokens, personal information, or unrelated confidential material.

Sensitive evidence should be shared only through a mutually agreed secure communication channel.

---

## 6. Authorized Testing Boundaries

Public availability does not constitute unrestricted authorization to conduct security testing.

Permitted activities, subject to applicable law and platform terms, include:

- Passive inspection of publicly available content.
- Non-destructive review of public documentation.
- Local execution of explicitly distributed validation tools within their documented scope and applicable license terms.
- Responsible reporting of observed security weaknesses.

Separate written authorization is required for intrusive testing, controlled adversarial evaluation, and access to private evaluation infrastructure.

This policy does not authorize:

- Denial-of-service attacks.
- Resource exhaustion against public infrastructure.
- Unauthorized access attempts.
- Credential attacks.
- Unauthorized scanning of private infrastructure.
- Data extraction or modification without permission.
- Interference with third-party systems.
- Attempts to obtain confidential implementation materials.
- Testing outside an explicitly authorized evaluation scope.

GitHub infrastructure remains subject to GitHub's applicable security policies and terms.

Nothing in this policy grants authorization on behalf of GitHub or any other third party.

---

## 7. Protected Core

The VRP Protected Core is proprietary and confidential.

Protected materials may include:

- Non-public implementation details.
- Internal protocol algorithms.
- Continuity and authority mechanisms.
- Private runtime components.
- Internal security controls.
- Confidential engineering evidence.
- Private evaluation infrastructure.
- Credentials and cryptographic material.
- Non-public technical documentation.

Public documentation, conceptual demonstrations, and observable protocol behavior do not grant access to confidential implementation materials.

Security reporting does not create an entitlement to source code, private repositories, internal algorithms, or unrestricted evaluation access.

Any authorized disclosure of protected material requires separate written agreement.

---

## 8. Independent Security Evaluation

Independent technical evaluation is an important part of the VRP engineering process.

External evaluation may be conducted through separately authorized environments with defined:

- Evaluation scope.
- Access boundaries.
- Permitted test scenarios.
- Evidence requirements.
- Confidentiality obligations.
- Reporting procedures.
- Access duration and revocation conditions.

Evaluation access is subject to approval by the project owner.

Public validation results must not be interpreted as proof of unrestricted production readiness.

---

## 9. Evidence Integrity

VRP follows an evidence-driven engineering approach.

Security findings should be evaluated using:

- Reproducible observations.
- Clearly identified test conditions.
- Explicit verification criteria.
- Traceable engineering evidence.
- Documented limitations.
- Cryptographic integrity checks where applicable.

The following must remain distinguishable:

- Confirmed security findings.
- Experimental observations.
- Conceptual demonstrations.
- Unverified hypotheses.
- Declared architectural objectives.

Transport recovery alone does not establish logical session continuity.

Successful component tests alone do not establish end-to-end protocol security.

---

## 10. Coordinated Disclosure

Researchers are requested to provide a reasonable opportunity for investigation and remediation before publicly disclosing unresolved vulnerabilities.

The project owner may:

- Request additional evidence.
- Reproduce reported behavior.
- Assess the affected security boundary.
- Determine the validity and impact of the finding.
- Prepare appropriate remediation.
- Coordinate publication of verified findings.

Public acknowledgments may be provided by mutual agreement.

No specific response time, remediation deadline, financial reward, or bug bounty is guaranteed by this policy.

Nothing in this section restricts legally protected reporting or mandatory disclosure obligations.

---

## 11. Website Deployment Integrity

The official public website uses an automated GitHub Pages deployment workflow.

The deployment process is designed to:

- Publish the designated public HTML artifact.
- Separate website publication from private development infrastructure.
- Limit workflow permissions to required operations.
- Preserve public repository integrity.
- Support verification of deployed content.

A successful website deployment establishes publication status only.

It does not establish protocol implementation correctness, runtime security, logical session continuity, or production readiness.

---

## 12. Public Demonstration Boundary

The interactive browser laboratory is a conceptual demonstration.

Synthetic events, counters, measurements, and visualizations must not be interpreted as live VRP runtime evidence unless explicitly identified and independently supported.

The public website does not expose the Protected Core or provide a production VPN service.

Engineering claims remain subject to their documented verification scope and limitations.

---

## 13. Intellectual Property

This repository is governed by its proprietary LICENSE.

Security evaluation, vulnerability reporting, and public access do not grant additional intellectual property rights or commercial implementation rights.

Nothing in this policy overrides mandatory statutory rights, applicable third-party licenses, or legally protected security research.

See:

[LICENSE](LICENSE)

---

## 14. Official Resources

### Official VRP Website

https://endless33.github.io/Engless33.github.io/

### VRP Specification

https://github.com/Endless33/VRP-specification

### External Validation Kit

https://github.com/Endless33/vrp-validation-kit

### VRP Public Window

https://endless33.github.io/vrp-countdown/vrp-countdown/final-public-window.html

### Engineering Evaluation

https://tally.so/r/ZjQLN0

### Official GitHub Profile

https://github.com/Endless33

---

## 15. Security Principles

- Continuity first.
- Explicit authorization.
- Fail-closed behavior.
- Authority integrity.
- Replay containment.
- Canonical state protection.
- Evidence before claims.
- Least privilege.
- Confidentiality by design.
- Responsible disclosure.

---

**SESSION ≠ TRANSPORT**

Failure is an event.

It should never define the session.

---

Copyright (c) 2026 Vitalijus Riabovas.

Veil Routing Protocol (VRP) / Jumping VPN.

All Rights Reserved.