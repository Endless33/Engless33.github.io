# Veil Routing Protocol (VRP) / Jumping VPN

### Continuity-First Network Architecture

**SESSION ≠ TRANSPORT**

Proprietary technology developed by Vitalijus Riabovas.

[![License](https://img.shields.io/badge/License-Proprietary-red)](LICENSE)
![Architecture](https://img.shields.io/badge/Architecture-Continuity--First-blue)
![Security](https://img.shields.io/badge/Security-Zero%20Trust-darkgreen)
![Validation](https://img.shields.io/badge/Validation-Evidence--Driven-orange)
![Protected Core](https://img.shields.io/badge/Protected%20Core-Confidential-black)

---

## Overview

Veil Routing Protocol (VRP) is an independently
developed, proprietary network protocol architecture
designed to address logical session continuity,
transport independence, security, and resilience
under changing network conditions.

Jumping VPN is an associated technology exploring
the practical application of continuity-first
communication principles.

The project challenges a fundamental assumption
in conventional network architectures:

A logical session should not be defined solely
by the lifetime of its underlying transport.

**SESSION ≠ TRANSPORT**

Transport may change.

Endpoints may change.

Network paths may disappear and recover.

Logical session identity must be evaluated
independently of these events.

---

## Architectural Objectives

VRP is designed around the following objectives:

- Transport-independent logical session identity.
- Continuity preservation across network disruption.
- Controlled transport replacement.
- Authority integrity.
- Replay containment.
- Duplicate commitment rejection.
- Stale authority rejection.
- Epoch rollback rejection.
- Canonical history protection.
- Fail-closed security behavior.
- Reproducible evidence generation.
- Zero Trust architectural principles.

These objectives define the intended architectural
contract and must not be interpreted as universal
production guarantees.

---

## Continuity-First Architecture

Conventional network recovery and logical session
continuity are not equivalent.

Successful reconnection does not independently
prove preservation of the original session.

The following observations alone are insufficient
to establish logical session continuity:

- Socket recovery.
- Endpoint replacement.
- Process survival.
- Successful transport reconnection.
- Resumed packet transmission.
- Re-established application connectivity.

VRP treats logical session identity as a separate
architectural concern requiring explicit,
independent verification.

---

## Zero Trust Security

VRP explores a continuity-first approach to
Zero Trust communication.

Network availability, transport connectivity,
endpoint familiarity, and successful packet
delivery must not independently establish
session authority or trust.

Security qualification addresses:

- Replay resistance.
- Authority integrity.
- Unauthorized state transitions.
- Stale authority.
- Conflicting authority.
- Duplicate commitments.
- Invalid recovery attempts.
- Malformed traffic.
- Concurrent state transitions.
- Evidence integrity.

Security properties are evaluated within
explicitly defined experimental scopes.

---

## Engineering and Validation

The project follows an evidence-driven
engineering methodology.

Qualification activities include:

- Functional verification.
- Regression testing.
- Concurrency and race detection.
- Adversarial validation.
- Native runtime experiments.
- Independent black-box observation.
- Application delivery verification.
- Logical session identity verification.
- Evidence integrity verification.
- Reproducible measurement collection.

Experimental scenarios include:

- Endpoint churn.
- NAT rebinding.
- Transport replacement.
- Packet loss.
- Packet duplication.
- Packet reordering.
- Network blackout and recovery.
- High latency and jitter.
- Replay attempts.
- Stale authority attempts.
- Concurrent recovery conditions.
- Compound network faults.

Individual test results are valid only within
their documented execution conditions,
environment, and qualification scope.

---

## Evidence Standards

VRP distinguishes between:

- Implementation correctness.
- Transport availability.
- Application delivery.
- Transport recovery.
- Logical session continuity.
- Authority integrity.
- Security qualification.
- Production readiness.

These properties are not interchangeable.

A successful component test does not establish
end-to-end protocol correctness.

Successful transport recovery does not establish
preservation of logical session identity.

A verified evidence manifest establishes artifact
integrity, not the correctness of every claim
contained within those artifacts.

Evidence classifications:

- PROVEN
- NOT_PROVEN
- LIMITATION

Experimental conclusions must remain bounded
by independently verifiable observations.

PASS, FAIL, or INCOMPLETE:

The evidence determines the verdict.

---

## Current Development Status

VRP and Jumping VPN are under active engineering,
integration, security hardening, and qualification.

The current development priorities include:

- Native runtime integration.
- Independent session identity verification.
- Application delivery before and after disruption.
- Real network blackout and recovery qualification.
- Controlled transport replacement.
- Adversarial security validation.
- Independent black-box evaluation.
- Enterprise pilot preparation.
- Release qualification.

Completion of individual engineering stages
does not imply unrestricted production readiness.

No universal continuity, security, availability,
or performance guarantees are asserted.

---

## Protected Core

VRP and Jumping VPN are proprietary technologies.

The internal implementation is confidential
and designated as Protected Core.

This public repository does not grant access
to the Protected Core.

Public materials may include:

- Architectural principles.
- Declared protocol invariants.
- Public specifications.
- Threat models.
- Black-box observations.
- Qualified experimental results.
- Aggregated measurements.
- Evidence verification procedures.
- Documented limitations.

Confidential implementation materials are not
authorized for public disclosure.

Publication of architectural principles or
experimental evidence does not grant permission
to reproduce protected implementation materials.

---

## Independent Evaluation

Independent technical evaluation is an important
part of the project's qualification strategy.

Evaluation may be conducted through separately
authorized environments, controlled interfaces,
and approved evidence verification procedures.

Access to an evaluation environment does not
constitute authorization to access the
Protected Core.

Evaluation access does not grant commercial,
production, redistribution, or implementation
rights.

All restricted evaluation activities are subject
to their applicable written authorization terms.

---

## Enterprise and Commercial Licensing

VRP and Jumping VPN are proprietary technologies.

Commercial licensing, enterprise integration,
production deployment, technology transfer,
and access to proprietary implementation
materials require separate written authorization
where applicable intellectual property rights
or contractual restrictions apply.

Potential engagement categories include:

- Enterprise pilot programs.
- Independent security evaluation.
- Infrastructure research.
- Telecommunications research.
- Resilient network architecture evaluation.
- Controlled technology integration.
- Strategic technology licensing.

No commercial rights are granted by the public
availability of this repository.

---

## Public Repository

This repository represents a limited public
information surface of the project.

It is not an open-source distribution of VRP
or Jumping VPN.

It is not a distribution of the Protected Core.

It is not an unrestricted implementation license.

Public accessibility does not constitute
commercial authorization.

For applicable terms, see:

[Proprietary License](LICENSE)

---

## Official Website

https://endless33.github.io/Engless33.github.io/

## Official GitHub

https://github.com/Endless33

---

## Contact

**Vitalijus Riabovas**

Creator and Architect of Veil Routing Protocol
(VRP) and Jumping VPN.

For enterprise licensing, authorized evaluation,
technical collaboration, and research inquiries:

**Project and licensing inquiries:**

[jumpingvpn@proton.me](mailto:jumpingvpn@proton.me)

**Direct professional contact:**

[riabovasvitalijus@gmail.com](mailto:riabovasvitalijus@gmail.com)

---

## Intellectual Property

Copyright (c) 2026 Vitalijus Riabovas.

All Rights Reserved.

SPDX-License-Identifier: LicenseRef-VRP-Proprietary

No express or implied patent license is granted.

All applicable intellectual property rights
are reserved.

Mandatory statutory rights, applicable platform
terms, and third-party licenses remain unaffected.

See [LICENSE](LICENSE) for applicable terms.

---

**VEIL ROUTING PROTOCOL**

**JUMPING VPN**

**CONTINUITY-FIRST ARCHITECTURE**

**ZERO TRUST**

**EVIDENCE OVER ASSUMPTIONS**

**SESSION ≠ TRANSPORT**

---

Independent research and engineering.

Designed and developed by Vitalijus Riabovas.

Proprietary Technology. All Rights Reserved.