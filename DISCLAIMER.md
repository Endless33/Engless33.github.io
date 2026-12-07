# Public Demonstration and Engineering Disclaimer

## Veil Routing Protocol (VRP) — Jumping VPN

**Author & Architect:** Vitalijus Riabovas

**Classification:** Public Documentation

**Architecture:** Continuity-First / Zero Trust

---

## 1. Purpose

This document defines the interpretation boundaries, engineering limitations, intellectual property conditions, and intended use of the official VRP public website.

Veil Routing Protocol (VRP) is an independently developed networking architecture focused on transport-independent logical session continuity, secure recovery, authority integrity, and resilient distributed communication.

The fundamental architectural principle is:

**SESSION ≠ TRANSPORT**

Public information is provided for technical awareness, research communication, engineering evaluation, and professional engagement.

---

## 2. Public Website Scope

The official VRP website presents:

- Architectural principles.
- Public engineering information.
- Selected qualification results.
- Research objectives.
- Development milestones.
- Conceptual interactive demonstrations.
- Independent evaluation opportunities.
- Enterprise and commercial engagement information.

The website is not a production VPN service, a commercial service endpoint, or an unrestricted protocol execution environment.

Accessing the website does not establish a VPN connection or provide access to the VRP Protected Core.

---

## 3. Interactive Laboratory

The interactive browser laboratory is a conceptual demonstration of selected continuity-first networking principles.

Its purpose is to illustrate the distinction between logical session identity and replaceable transport.

The laboratory may contain:

- Synthetic network events.
- Simulated transport interruptions.
- Conceptual recovery scenarios.
- Illustrative session transitions.
- Synthetic counters and measurements.
- Interactive visualizations.
- Generated demonstration reports.

These elements are educational and explanatory.

They do not execute the proprietary VRP runtime and must not be interpreted as native protocol qualification results.

Browser-generated events and reports are not independent engineering evidence.

---

## 4. Synthetic Data and Engineering Evidence

Synthetic demonstration data and measured engineering evidence are separate categories.

Synthetic data illustrates intended behavior under conceptual conditions.

Engineering evidence describes observations obtained under identified test conditions and defined verification criteria.

Public engineering results must be interpreted according to their original:

- Repository revision.
- Execution environment.
- Test configuration.
- Verification scope.
- Measurement methodology.
- Evidence provenance.
- Documented limitations.

Synthetic demonstration results must not be combined with measured engineering results to produce unsupported performance, security, or reliability claims.

---

## 5. Evidence Interpretation

VRP follows an evidence-driven engineering methodology.

The following categories must remain distinguishable:

### PROVEN

A result supported by evidence within a defined verification scope.

### NOT PROVEN

A property that has not yet been established by sufficient evidence.

### LIMITATION

A documented restriction affecting the interpretation or applicability of a result.

### CONCEPTUAL

An architectural illustration or synthetic demonstration that does not constitute implementation qualification.

### HYPOTHESIS

A proposed explanation or expected behavior requiring further verification.

A successful result in one environment does not automatically establish equivalent behavior in another environment.

---

## 6. Logical Session Continuity

The architectural principle of VRP is:

**SESSION ≠ TRANSPORT**

However, successful transport recovery alone does not establish logical session continuity.

The following observations are not independently sufficient to prove preservation of the original logical session:

- An unchanged process identifier.
- An unchanged socket.
- A replacement socket.
- Successful transport reconnection.
- Endpoint migration.
- Restored packet delivery.
- Successful application delivery without identity verification.
- Repeated presentation of an unverified session identifier.

A qualified continuity claim requires evidence appropriate to the declared scenario, including independent logical session identity verification and application delivery confirmation where applicable.

Continuity claims must remain bounded by the conditions actually tested.

---

## 7. Security and Zero Trust

Zero Trust describes an architectural security approach and development objective.

References to Zero Trust, replay resistance, authority integrity, fail-closed behavior, or secure recovery do not constitute an unconditional guarantee of security.

No software or networking architecture should be assumed immune to:

- Implementation defects.
- Configuration errors.
- Operational failures.
- Resource exhaustion.
- Previously unknown vulnerabilities.
- Compromised dependencies.
- Adversarial conditions outside the verified scope.

Security properties require continued verification, maintenance, and independent evaluation.

---

## 8. Performance and Reliability

Published measurements may describe selected experimental results involving:

- Application delivery.
- Transport behavior.
- Protocol rotation.
- Runtime execution.
- Recovery behavior.
- Concurrency testing.
- Race detection.
- Adversarial validation.
- Evidence integrity.

These measurements apply only to their documented conditions.

They must not be interpreted as universal performance guarantees, guaranteed recovery times, guaranteed availability, or guaranteed behavior under arbitrary network conditions.

Experimental results do not establish commercial service-level agreements.

---

## 9. Development and Qualification Status

VRP is under active engineering development and qualification.

Publicly available documentation, validation resources, demonstrations, and enterprise evaluation materials do not establish unrestricted production readiness.

Development activities may include:

- Runtime hardening.
- Transport integration.
- Independent session identity verification.
- Authority integrity validation.
- Replay resistance testing.
- Native runtime qualification.
- Compound fault testing.
- Long-duration stability evaluation.
- Independent black-box assessment.
- Release preparation.

The completion of individual engineering stages does not imply completion of the entire protocol qualification program.

---

## 10. Independent Evaluation

Independent technical evaluation is encouraged within explicitly authorized boundaries.

Public documentation and validation resources may support external assessment of declared architectural properties and observable behavior.

Access to private evaluation environments requires separate authorization.

Public demonstrations must not be described as independent third-party certifications or independent security audits unless such assessments have actually been completed and documented.

No independent endorsement is implied by public access, professional engagement, or participation in technical discussions.

---

## 11. Research and Industry Applications

References to potential application domains may include:

- Distributed systems.
- Enterprise infrastructure.
- Mobile networking.
- Financial infrastructure.
- Industrial and operational technology.
- Satellite communications.
- Healthcare infrastructure.
- Resilient communication systems.

These references describe potential research and evaluation areas.

They do not imply:

- Existing commercial deployments.
- Confirmed customer relationships.
- Industry partnerships.
- Regulatory approval.
- Government endorsement.
- Military qualification.
- Medical certification.
- Financial infrastructure certification.

Such claims require separate, verifiable evidence.

---

## 12. Public Window and Development Milestones

The VRP Public Window and countdown resources communicate project timelines, research milestones, and engagement opportunities.

Countdown timers may depend on the visitor's browser clock.

Published timelines are planning and communication instruments.

They do not constitute:

- Guaranteed release dates.
- Binding delivery commitments.
- Guaranteed commercial availability.
- Guaranteed completion of engineering qualification.
- Contractual obligations.

Engineering readiness is determined by verified results rather than countdown expiration.

Official VRP Public Window:

https://endless33.github.io/vrp-countdown/vrp-countdown/final-public-window.html

---

## 13. Protected Core and Confidentiality

The VRP Protected Core remains proprietary and confidential.

Public materials may describe:

- Architectural objectives.
- Declared invariants.
- Threat models.
- Observable behavior.
- Black-box evaluation methods.
- Aggregated measurements.
- Qualification results.
- Documented limitations.

Public materials do not grant access to confidential implementation details, proprietary algorithms, private runtime components, or protected engineering resources.

The publication of architectural principles does not constitute disclosure of the complete implementation.

Public access does not grant additional intellectual property rights or commercial implementation rights.

All applicable rights and restrictions are governed by the repository LICENSE, separate written agreements, and applicable law.

---

## 14. Commercial and Enterprise Engagement

References to enterprise evaluation, pilot programs, commercial licensing, or engineering collaboration are provided for informational purposes.

They do not constitute a binding commercial offer or guarantee of acceptance into an evaluation program.

Commercial use, enterprise integration, and access to proprietary implementation materials require separate written authorization and applicable agreements.

Pricing, licensing conditions, evaluation scope, support obligations, and commercial commitments are established only through applicable agreements.

Engineering Evaluation:

https://tally.so/r/ZjQLN0

---

## 15. Website Deployment Integrity

The official VRP website uses an automated GitHub Pages deployment workflow.

The publication process is designed to separate the designated public website artifact from private development infrastructure.

Successful deployment and content integrity verification establish that the designated website artifact has been published.

They do not establish:

- Protocol implementation correctness.
- Runtime security.
- Logical session continuity.
- Independent security certification.
- Enterprise production readiness.
- Complete browser compatibility.

Website publication qualification and protocol qualification are separate engineering activities.

---

## 16. External Resources

The website and repository may reference external platforms, documentation, communication channels, and evaluation resources.

External services are subject to their respective terms, availability, privacy practices, and security policies.

References to third-party services do not imply endorsement, partnership, certification, or control over those services.

The project owner does not guarantee uninterrupted availability or continued accuracy of external resources.

---

## 17. No Warranty

To the maximum extent permitted by applicable law, public materials, documentation, demonstrations, and informational resources are provided on an "AS IS" and "AS AVAILABLE" basis.

No express or implied warranty is provided regarding:

- Accuracy.
- Completeness.
- Availability.
- Fitness for a particular purpose.
- Merchantability.
- Security.
- Reliability.
- Operational suitability.

Nothing in this disclaimer excludes warranties, obligations, or rights that cannot lawfully be excluded.

---

## 18. Limitation of Liability

To the maximum extent permitted by applicable law, the author and project owner shall not be liable for losses or damages arising from reliance on public demonstrations, informational materials, experimental results, or unauthorized use of project resources.

Users are responsible for conducting appropriate independent technical, operational, legal, and security assessments before relying on any technology in production or safety-critical environments.

Nothing in this disclaimer excludes or limits liability where such exclusion or limitation is prohibited by applicable law.

---

## 19. Intellectual Property and Governing Terms

Veil Routing Protocol (VRP), Jumping VPN, and associated original proprietary materials are subject to applicable intellectual property protections.

This disclaimer supplements the repository LICENSE and SECURITY policy.

It does not replace, expand, or independently grant rights under the LICENSE.

Applicable mandatory legal rights and valid third-party license terms remain unaffected.

Related documents:

- [LICENSE](LICENSE)
- [SECURITY.md](SECURITY.md)
- [README.md](README.md)

---

## 20. Official Resources

### VRP Official Website

https://endless33.github.io/Engless33.github.io/

### Veil Routing Protocol

https://github.com/Endless33/Veil-Routing-Protocol

### VRP Specification

https://github.com/Endless33/VRP-specification

### VRP External Validation Kit

https://github.com/Endless33/vrp-validation-kit

### VRP Public Demo

https://github.com/Endless33/vrp-public-demo

### VRP Runtime Boundary Preview

https://github.com/Endless33/vrp-runtime-boundary-preview

### VRP Public Window — Countdown

https://endless33.github.io/vrp-countdown/vrp-countdown/final-public-window.html

### Engineering Evaluation

https://tally.so/r/ZjQLN0

### Official GitHub Profile

https://github.com/Endless33

---

## 21. Contact

### VRP / Enterprise / Security

jumpingvpn@proton.me

### Engineering Opportunities

riabovasvitalijus@gmail.com

### Author & Architect

Vitalijus Riabovas

---

## 22. Engineering Statement

Architecture defines the intended properties.

Implementation determines actual behavior.

Verification establishes the supported evidence.

Independent evaluation strengthens confidence.

Documented limitations define the boundaries of every claim.

Engineering over marketing.

Evidence before claims.

Continuity before transport dependency.

---

**CONTINUITY FIRST.**

**SESSION ≠ TRANSPORT**

Failure is an event.

It should never define the session.

---

Copyright (c) 2026 Vitalijus Riabovas.

Veil Routing Protocol (VRP) / Jumping VPN.

All Rights Reserved.