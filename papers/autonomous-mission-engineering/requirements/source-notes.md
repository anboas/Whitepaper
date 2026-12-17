# Autonomous Mission Engineering source notes

## Status controls

- Autonomous Mission Engineering is a proposed architecture and executable demonstration agenda.
- Authority to Iterate is a proposed governing construct.
- The Software Release Evidence Profile is a proposed implementation component, not an adopted government schema or standard.
- The JSON release profile and distributed maintenance-support scenario are illustrative.
- The paper reports no demonstrated Autonomous Mission Engineering result.
- ACP-RA and CAF-RA remain proposed AdamBoas.com reference architectures.

## Primary public sources

1. Adam Boas, “Agent Control Plane Reference Architecture”
   - https://www.adamboas.com/writing/acp-ra/
   - Used for actor identity, delegated authority, tool and action mediation, Action Envelopes, the doing boundary, execution lineage, and evidence-first releases.

2. Adam Boas, “Continuous Assurance Fabric Reference Architecture”
   - https://www.adamboas.com/writing/caf-ra/
   - Used for independent evidence handling, continuous assurance, decision records, enforcement points, verified remediation, and evidence validity.

3. Adam Boas, “The Agentic Information Enterprise”
   - https://www.adamboas.com/writing/agentic-information-enterprise/
   - Used for Work Units, institutional ownership, acceptance, reserved human decisions, operating states, and capacity measurement.

4. Adam Boas, “The Next Software Bottleneck Is the Capacity to Absorb Change”
   - https://www.adamboas.com/writing/capacity-to-absorb-change/
   - Used for the distinction between produced output and accepted operational change, evidence reuse, and the capacity burden of faster production.

5. Department of War Instruction 8430.01, “Accelerated Mission Software,” September 8, 2026
   - https://www.esd.whs.mil/Portals/54/Documents/DD/issuances/dodi/843001p.pdf
   - Verified claims used in the paper:
     - §1.2: software as an enduring capability; measurable and testable requirements traceable to mission-critical functions.
     - §§3.2-3.3: iterative delivery, recurring user feedback, automated delivery data, and the complete value stream through operational use.
     - §3.4(d): platforms and factories produce and share machine-readable evidence; authorizing officials accept standard evidence for reciprocity where appropriate.
     - §3.5(a)-(d): composition, build integrity, application security, trusted sources, provenance and attestations, integrated DT&E/OT&E, continuous mission-capability and resilience assessment, and periodic independent government cyber testing.
     - §3.6 table-of-contents titles: human responsibility and accountability, government data, security validation of AI-generated code, approved AI services and environments, reliable AI, AI component transparency, AI training, and design and implementation with AI.
   - Source limitation: the official public PDF extract available during review exposed §3.6 headings but not the complete operative subsection text. The paper therefore does not paraphrase unverified §3.6 requirements. It also does not claim that DoWI establishes the proposed release profile or requires rollback.

6. Executive Order 14434, “Inaugurating the Era of Super Intelligence,” September 29, 2026
   - https://www.whitehouse.gov/presidential-actions/2026/09/inaugurating-the-era-of-super-intelligence/
   - Used for current Federal terminology: Super Intelligence and SI in place of Artificial Intelligence and AI, while preserving historical source titles.

7. Department of War memorandum, “Reforming the Joint Requirements Process to Accelerate Fielding of Warfighting Capabilities,” November 7, 2025
   - https://media.defense.gov/2025/nov/10/2003819442/-1/-1/1/reforming-the-joint-requirements-process-to-accelerate-fielding-of-warfighting-capabilities.pdf
   - Verified direction used in the paper:
     - Effective disestablishment of JCIDS and reorientation of the JROC around annually ranked Joint Force Key Operational Problems.
     - Establishment of the Requirements and Resourcing Alignment Board, Mission Engineering and Integration Activity, and Joint Acceleration Reserve.
     - MEIA responsibilities for early industry engagement, mission-engineering analysis, capability integration, and structured, iterative experimentation campaigns.
     - RRAB authority to recommend program starts, realignments, terminations, other program changes, and JAR allocations synchronized to the budget cycle.
     - JAR implementation beginning with the Fiscal Year 2027 budget cycle.
     - Military Department reviews focused on force design, earlier industry engagement, experimentation-led approaches, performance trades, interoperability, and requirements-resourcing alignment.
   - Source boundary: the memorandum does not establish or endorse Autonomous Mission Engineering, ACP, CAF, Authority to Iterate, or the Software Release Evidence Profile. It supplies authoritative institutional context for the proposed architecture.

## Summit recollection

- Adam’s recollection: Allan Dianic identified “enable patterns of rapid deployment” as something industry needs to provide.
- This is not represented as a transcript, endorsement, commitment, or fuller quotation.

## Defensibility controls added before publication

- The stimulus router defaults to investigation, hold, or escalation when classification is uncertain, evidence is stale, or routes conflict.
- Automatic release is limited to preauthorized change classes with bounded consequences, valid evidence, a known target environment, tested rollback, and no reserved decision.
- Independence is defined through separate identities, roles, pipelines or policy domains, protected tests, evidence ownership, and acceptance authority proportionate to consequence.
- The threat model covers poisoned feedback, compromised dependencies, evaluator capture, permission drift, unsafe rollback, and evidence tampering or replay.
- The implementation-profile section separates the architecture proposal from the schemas, APIs, state machines, evidence rules, separation controls, and conformance tests required to build it.

## Public-boundary controls

- No Sabre or Janus resources were accessed.
- No proprietary assessment, capture strategy, private relationship, or nonpublic implementation detail is included.
- Named audience members are not treated as endorsers or as targets in a public engagement plan.
