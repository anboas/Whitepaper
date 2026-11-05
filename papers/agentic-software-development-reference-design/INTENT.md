# INTENT - Agentic Software Development Reference Design

## 0) Identity
- **Title:** Agentic Software Development
- **Subtitle:** A desk reference for Department of War delivery teams
- **Author name:** Adam Boas
- **Author role:** Cloud Solutions Architect (defense modernization; agentic governance)
- **Date:** November 2026
- **Audience:** DoW software delivery leaders, program managers, product managers, engineers, platform teams, cybersecurity personnel, contracting officers, authorizing officials, and mission owners
- **Distribution:** Internal draft; not for publication
- **Maturity:** Proposed reference design and adoption guide; not validated or approved as Department-wide policy

## 1) Intent (what this paper does)
- Give DoW delivery teams a practical operating model for adding autonomous software engineering agents to real product teams.
- Define how existing roles change, which decisions remain human, which work can be delegated, and which new responsibilities emerge.
- Connect agentic development to DevSecOps, software acquisition, RMF, zero trust, secure software practices, evidence, and mission accountability.
- Use the Sabre Systems and Cognition work to implement Devin at the NAVAIR Cloud Broker as an emerging implementation thread, while clearly separating known facts from details that require confirmation before publication.
- Provide reusable implementation artifacts: a task suitability test, team topology, delivery workflow, authority profile, pilot plan, metrics, and checklists.
- Preserve the established paper style while adopting the recurring structural elements of the DoD CIO reference-design library.
- Define logical interconnects, a minimum conformance profile, permitted tailoring, and the evidence required to advance from proposal to validated design.

## 2) Definition of done
- Authoritative LaTeX source builds locally to PDF and HTML.
- Executive summary is direct and implementation-oriented.
- Role impacts cover leadership, product, engineering, platform, cyber, test, operations, acquisition, and authorization.
- Includes a realistic 30/90/180/365-day adoption path.
- Includes architecture, controls, metrics, anti-patterns, and desk-reference appendices.
- Includes print-readable diagrams for the team operating model, delivery architecture, delegated-work lifecycle, and provisional NAVAIR Cloud Broker implementation hypothesis.
- Explicitly states the document's proposed maturity and does not imply DoW approval or validation.
- Includes purpose, audience, scope, non-scope, strategic alignment, assumptions, constraints, and design principles.
- Includes named interconnects and REQUIRED / PREFERRED / OPTIONAL conformance criteria.
- Includes deployment patterns, tailoring rules, lifecycle inputs and outputs, pilot-validation criteria, lessons learned, and document-control metadata.
- Vendor performance claims are labeled as vendor-reported.
- NAVAIR case details that are not publicly confirmed are marked for pre-publication validation.
- No site publication or public release work is performed.

## 3) Required sections
- Executive Summary
- How to Use This Reference Design
- Document Status, Purpose, and Scope
- Strategic Alignment and Design Basis
- Operating Thesis and Definitions
- Team Operating Model
- Role-by-Role Implications
- Task Delegation and Work Selection
- Agentic Delivery Architecture
- Conformance, Deployment Patterns, and Tailoring
- Delivery Lifecycle and Control Gates
- NAVAIR Cloud Broker Case Thread
- Security, Authorization, and Evidence
- Acquisition and Vendor Requirements
- Measures That Matter
- 30/90/180/365-Day Implementation Path
- Pilot Validation and Lessons Learned
- Failure Modes and Anti-Patterns
- Desk Reference Checklists and Templates
- Document Control and Change History
- Glossary
- References

## 4) Non-negotiables / constraints
- Tone: direct, sober, operational, and useful at the desk.
- Use Department of War in authorial prose while preserving official source titles.
- Do not frame agents as employees, accountable actors, or universal replacements for engineers.
- Do not suggest bypassing human code review, branch protection, test gates, release authority, RMF, or records obligations.
- Do not measure success by lines of code, prompt counts, licenses, or demo quality.
- Keep the Sabre Systems, Cognition, and NAVAIR thread factual and explicitly provisional where public evidence is absent.
- Keep the document labeled as a proposed reference design until representative pilots validate the interconnects, controls, and conformance profile and the appropriate authority approves it.

## 5) Notes / source material
- Related papers: `agentic-force-creation`, `agent-workforce-integration`, `code-as-policy`, and `caf-ra`.
- Practitioner direction supplied on 2026-11-04: Sabre Systems is partnering with Cognition to implement Devin at the NAVAIR Cloud Broker.
- Public Cognition sources state that its government platform is used in the U.S. Navy, Devin is available in AWS GovCloud, and the full platform is FedRAMP High In-Process. Those statements are vendor claims and must be described as such.
- Public Cognition documentation also acknowledges that Devin may hallucinate, introduce bugs, or suggest insecure practices, and recommends code review and branch protections.
