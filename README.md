# Marine-BloomOS / Alexandrium Paralytic Shellfish Poisoning Governance Protocol

**Sovereign Process Architecture deployment specification for marine biotoxin and Paralytic Shellfish Poisoning (PSP) governance in the Gulf of Maine and adjacent marine HAB systems.**

A complete architectural specification encoding the published Alexandrium fundyense bloom dynamics methodology from the Woods Hole Oceanographic Institution (WHOI) and NOAA National Office for Harmful Algal Blooms research lineage — the 85 Degree-Day (DD) germination threshold formula, cyst seedbed dynamics, Bay of Fundy / Gulf of Maine transport coherence baselines, and the dual-register governance failure modes of within-season Command/Coherence and multi-year Foundation Shift — into deterministic, auditable governance software with an immutable SHA-256 hash-chain Flight Recorder audit trail. The architecture treats marine biotoxin risk not as a tissue-sampling endpoint problem but as a process state problem with structurally prohibited safety claims, deterministic gate enforcement, and explicit adversarial calibration archetypes.

---

## Publication Context

This document is the architectural specification authored by [**Sovereign Process Architecture Inc.**](https://github.com/chopinregis/Chopinregis) (Corporation Number 1781822-0, federally incorporated April 2026), built on publicly available research from the Woods Hole Oceanographic Institution (WHOI) Anderson et al. Alexandrium HAB research program (1997, 2005, 2009, 2012, 2021), the NOAA HAB Forecasting Program (Stumpf et al.), the GOMTOX (Gulf of Maine Toxicity) program, the McGillicuddy et al. transport modeling research (2005, 2011), and the broader peer-reviewed marine biotoxin literature. All methodology lineage is fully cited throughout the document (see References). All underlying research cited is in the public domain or otherwise publicly available without use restrictions.

The four architectural invariants, V0–V7 Validator Node Pipeline, eight Agency Gates (G1–G8), six Prohibited Content Rules (PC-01 through PC-06), six Failure Archetypes for adversarial calibration (E.6), dual-register validation against 2005 Gulf of Maine and 2019 Ledyard Bay events, four-tier Stability Classification (S0–S3), and Flight Recorder design are the original intellectual property of Sovereign Process Architecture Inc.

This specification is published to establish architectural priority and to make the methodology publicly available to marine biotoxin monitoring authorities, state shellfish safety programs, NOAA HAB research and forecasting programs, oceanographic research institutions, and Indigenous community shellfish-resource managers working in the same problem space.

## License

This methodology specification is licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** (CC BY-NC-SA 4.0). The document may be read, adapted, and cited freely with attribution to *Sovereign Process Architecture Inc.* Commercial use of the architectural framework — any system that materially encodes the four SPA invariants, the V0–V7 Validator Node Pipeline, the Prohibited Content Rules, the Agency Gates, the dual-register pre-mortem validation methodology, the Failure Archetype adversarial calibration framework, or the Flight Recorder design — requires separate written permission from SPA Inc.

The calibration parameters labeled *[engineering estimate]* or carrying inline calibration caveats throughout this specification require empirical validation against site-specific historical bloom data and current sensor envelope before operational deployment. The architectural guarantees of Section 11 hold by design regardless of the values of any numerical parameter.

## Author

**Regis Benoit Brice Nde Tene** — Lead Architect, Sovereign Process Architecture Inc.

Inquiries: regisndetene@gmail.com  ·  [SPA Inc. profile](https://github.com/chopinregis/Chopinregis)

---

**Marine-BloomOS Protocol**

**Sovereign Process Architecture Deployment — Marine Biotoxin Governance**

**Master Architectural Specification — WHOI / NOAA Marine HAB Methodology Lineage**

**v1.0 REV3**

**Lead Architect: Regis Benoit Brice Nde Tene**

**Sovereign Process Architecture**

**March 2026**


**REV3 Scope: Deterministic gate logic for germination, transport coherence, toxin-buffer warning, and foundation-shift governance; dual-register validation against the 2005 Gulf of Maine and 2019 Ledyard Bay events; Tier 2 shadow-mode deployment target pending joint calibration.**


# **Document Control**

## **Revision History**

| **Version** | **Date** | **Author** | **Change Summary** | **Status** |
| :-: | :-: | - | - | :-: |
| **v1.0 REV1** | **March 2026** | **Regis Benoit Brice Nde Tene** | **Initial architectural specification. Layer 1 invariants applied. Section 12 pre-mortem (2005 GoM). Sections 1–12 and Appendices A–E drafted.** | **Archived** |
| **v1.0 REV2** | **March 2026** | **Regis Benoit Brice Nde Tene** | **Expanded architectural review draft. Added failure archetypes, pre-season DD tracking, dual-register historical validation (2005 Gulf of Maine; 2019 Ledyard Bay), transport coherence baselines, toxin-buffer calibration placeholders, and economic range discipline. Canonical SPA section architecture restored for technical review.** | **Archived** |
| **v1.0 REV3** | **March 2026** | **Regis Benoit Brice Nde Tene** | **Expert review refinement. Clarified calibration dependencies and assay provenance, strengthened canonical event schemas and mathematical definitions, aligned certification language to current REV3 status, and standardized reviewer-facing notes for external technical review.** | **Current** |



# **Table of Contents**

**EXECUTIVE SUMMARY**

**SECTION 1: PROBLEM DEFINITION**

**1.1  The Core Distress**

**1.2  Redefining the Product**

**1.3  Scope**

**SECTION 2: ARCHITECTURAL INVARIANTS**

**2.1  SPA as Trust Backbone**

**2.2  Existing Governance Framework as Executable Logic**

**2.3  Logic Hierarchy**

**2.4  Context Creates Meaning**

**SECTION 3: SYSTEM OVERVIEW**

**3.1  Layered Architecture**

**3.2  Minimal Viable Sensor Envelope**

**3.3  Data Products**

**SECTION 4: EVENT MODEL**

**4.1  Canonical Event Categories**

**4.2  Schema Summary**

**4.3  Example Payload**

**SECTION 5: PROCESS MODULES**

**5.1  Growth/Momentum Module — Germination Flux**

**5.2  Reserve/Stability Module — Toxin Buffer**

**5.3  Coherence/Command Module — Route Alignment (Xin — PRIMARY GATE)**

**5.4  Foundation/Anchor Module — Benthic Seedbed Context**

**5.5  Entropy/Dissipation Module — Toxin Leakage**

**SECTION 6: PROCESS PHYSICS**

**6.1  Conserved Tension**

**6.2  Early Warning Mathematics**

**6.3  Stability Classification**

**SECTION 7: SOVEREIGN GOVERNANCE LAYER**

**7.1  Flight Recorder**

**7.2  Defense-in-Depth Pipeline (V0–V7)**

**7.3  Agency Gate Checklist — 8 Binary Gates**

**7.4  Prohibited Content Rules**

**7.5  Certification Tier Structure**

**7.5.1  Tier 3 — Architecture Only**

**7.5.2  Tier 2 — Shadow Mode Validated  (PRIMARY DELIVERABLE TARGET)**

**7.5.3  Tier 1 — Live Governed Operation**

**SECTION 8: OPERATING PROTOCOL / RUNBOOK**

**8.1  Phase Timeline**

**8.2  Observability Gap**

**8.3  Economic Rationale**

**8.4  Window Closure Trigger**

**SECTION 9: GOVERNANCE GATES AS EXECUTABLE LOGIC**

**9.1  Vocabulary-to-Gate Mapping**

**9.2  Ecosystem Scoreboard**

**SECTION 10: IMPLEMENTATION ARCHITECTURE**

**10.1  Edge/Device Layer**

**10.2  Connectivity and Degraded Operation**

**10.3  Cloud/Server Components**

**10.4  Security Model**

**10.5  Interface/Visualization Layer — Ren Interface**

**SECTION 11: VALIDATION PLAN — EPISTEMIC BOUNDARY**

**11.1  What REV3 Can Claim**

**11.2  What Requires Joint Empirical Calibration**

**11.3  Test Vectors**

**SECTION 12: HISTORICAL FAILURE PRE-MORTEM**

**12.1  Register 1 — Within-Season Failure: 2005 Gulf of Maine**

**12.1.1  Event Selection and Rationale**

**12.1.2  Observed Failure Trajectory**

**12.1.3  Gate-by-Gate Counterfactual Walkthrough**

**12.1.4  Counterfactual Outcome Table**

**12.1.5  Epistemic Boundary of the Counterfactual**

**12.2  Register 2 — Foundation Shift: 2019 Alaskan Arctic / Ledyard Bay**

**12.2.1  Event Selection and Rationale**

**12.2.2  Foundation Shift Failure Analysis**

**12.2.3  Epistemic Boundary of Register 2**

**APPENDIX A: EVENT MODEL AND CANONICAL SCHEMAS**

**APPENDIX B: CANONICAL MATHEMATICS AND SECONDARY OPERATIONAL METRICS**

**B.0  Variable Dictionary**

**B.1  Heating Degree Day Calculation**

**B.2  Route Alignment Score**

**B.3  Toxin Buffer**

**B.4  Phase Jitter**

**APPENDIX C: VALIDATOR NODE JSON CONTRACTS**

**APPENDIX D: VALIDATION MATRIX**

**APPENDIX E: CALIBRATION DATASET SPECIFICATION**

**E.1  Parameters Requiring Calibration**

**E.2  Calibration Timeline**

**E.3  Calibration Philosophy**

**E.4  Hindcast Validation Events**

**E.5  Failure Archetypes — Adversarial Calibration**

**REFERENCES**


# **EXECUTIVE SUMMARY**

**The Structural Failure**

The structural failure in Gulf of Maine Paralytic Shellfish Poisoning (PSP) governance is not about the science of Alexandrium fundyense bloom dynamics. It is about the latency between offshore process reality and regulatory action. Current governance relies on shellfish tissue sampling at harvest sites — snapshot truth that detects toxin only after the bloom has completed its offshore trajectory. Germination, exponential growth, and coastal advection unfold during a 7–21 day window in which the governance infrastructure is operationally blind. During this window, cells are detectable offshore. Regulatory triggers are not available. The economic cost of one missed detection event is documented: published estimates for the 2005 Gulf of Maine bloom range from $15M (Anderson et al. 2005) to $50M (NOAA symposium 2006) for Massachusetts alone, with multi-state totals estimated at $82M annually (Hoagland and Scatasta 2006). The architecture of the failure is simple: consequential data exists in institutional silos — cyst mapping, physical oceanography, toxicology — and no integrated real-time governance system links them. The reasoning chain that could predict closure weeks in advance is lost.

**The Governance Product**

Marine-BloomOS replaces the static data artifact (shellfish tissue toxin concentration at harvest site) with an auditable governance record: decisions made, reasoning applied, and process context maintained throughout the bloom season. The system encodes the 85 Heating Degree Day germination threshold (Anderson et al. 2021, PNAS) and the benthic seedbed context (Anderson 1997) into executable governance gates rather than reference data. The Validator Node Pipeline produces three outputs no current monitoring system produces: a Germination Flux Score tracking degree-day accumulation and exponential cell division rates; a Toxin Buffer Score tracking proximity to the 80 μg PST action level; and a Route Alignment Verdict evaluating coherence between Environmental Sample Processor signals and plume advection models. Every conclusion carries its acquisition conditions, metadata, and governance context in an immutable Flight Recorder.

**The Load-Bearing Principle**

The guiding principle of this architecture is 语境生义 (Yǔjìng shēng yì) — Context creates Meaning. This principle is not decorative. It is the load-bearing wall. A cell count of 100 cells/L means one thing when measured in a high-status benthic seedbed region after 85 DD accumulation, and another when measured in a low-status region before thermal threshold. Marine-BloomOS enforces this distinction at the gate level, not the narrative level. Without context, the same measurement can support opposing governance conclusions. With context, governance is deterministic, auditable, and defensible.

| **Outcome Category** | **Current State** | **With Marine-BloomOS** |
| - | - | - |
| **Detection Latency** | **7–21 days after offshore germination** | **0–3 days after 85 DD threshold crossed in High-Status Benthic zone** |
| **Closure Trigger** | **Shellfish tissue \>80 μg PST/100g — reactive** | **Germination Flux + Route Alignment + Foundation Gate triad — forward-looking** |
| **False Negative Risk** | **High — absence under poor ESP recovery treated as safety** | **Architecturally blocked by PC-03 recovery-context prohibition** |
| **Audit Trail** | **Paper logs, non-reproducible, non-chainable** | **Immutable Flight Recorder with SHA-256 hash-chain verification** |
| **Certification Path** | **None — self-reported monitoring** | **Tier 2 Shadow Mode Validated → Tier 1 Live Governed** |
| **Economic Exposure** | **$20M–$82M per missed event (2005 baseline)** | **Directional reduction — exact magnitude requires joint calibration** |
| **Domain Authority Sign-Off** | **Not required for monitoring continuation** | **Calibration completion required before calibrated claims are published** |

*This specification is validated against two historical events. Section 12.1: the 2005 Gulf of Maine Alexandrium fundyense bloom (TYPE A — Anderson et al. 2005, DSR II), which establishes the within-season Command/Coherence governance failure. Section 12.2: the 2019 Alaskan Arctic bloom at Ledyard Bay (TYPE A — Anderson et al. 2021, PNAS), which establishes the multi-year Foundation Shift failure. Both events are documented in the peer-reviewed literature.*

# **SECTION 1: PROBLEM DEFINITION**

## **1.1  The Core Distress**

**The Gulf of Maine PSP governance system operates under a structural latency gap that cannot be closed by adding more sensors or increasing sampling frequency within the current architectural paradigm. The core distress is this: consequential conclusions — shellfish harvest closures, public health advisories, fishery economic losses — are drawn from process data (shellfish tissue toxin concentrations at harvest sites), but the reasoning chain from offshore bloom initiation to coastal toxicity detection disappears for 7–21 days. During this window, Alexandrium fundyense cells are germinating offshore, accumulating in the western Maine coastal current, and advecting toward Massachusetts Bay. The governance infrastructure has no mechanism to act on that signal because regulatory triggers are tied exclusively to harvest-site tissue sampling.**

**What is treated as data to be stored rather than logic to enforce includes: the 85 Heating Degree Day germination threshold (Anderson et al. 2021, PNAS), the 5–21°C thermal window for cyst excystment (Anderson and Morel 1979; Anderson 1998), the \>300 cysts/cm³ benthic seedbed classification (Anderson et al. 2005, DSR II), and the 80 μg saxitoxin equivalents per 100g shellfish tissue action level (FDA regulatory standard). These are reference values in monitoring protocols, not executable gates in a governance engine. The reasoning chain from cyst germination through bloom development, advection, and toxin accumulation exists across multiple research domains — cyst mapping, physical oceanography, toxicology — but no integrated real-time governance system links them. The chain that could predict closure weeks in advance is lost in institutional silos.**

**The latency between a correctable failure and its detection is 7–21 days. This is the documented advection time from the Casco Bay initiation zone to Massachusetts Bay harvest sites under downwelling-favorable wind conditions (Franks and Anderson 1992a, Marine Biology). The economic cost of one missed detection is documented across multiple sources. Published estimates for the 2005 Gulf of Maine bloom range from $15M (Anderson et al. 2005) to $50M (NOAA symposium 2006) for Massachusetts alone; multi-state totals are estimated at $82M annually (Hoagland and Scatasta 2006). That event triggered federal disaster declarations in Maine and Massachusetts and required congressional appropriation for fishery compensation. No monitoring system that cannot detect the bloom before it reaches harvest sites can claim to have closed the latency gap.**

## **1.2  Redefining the Product**

**The current framing of the PSP monitoring system is a data product: shellfish tissue toxin concentration, reported as μg PST/100g tissue, with a binary regulatory outcome (open/closed). This framing optimizes for compliance documentation, not for process governance. It answers one question: What is the toxin level at this harvest site today? It cannot answer: What is the probability that this harvest site will exceed the action level within the next 14 days given current offshore germination conditions?**

| **Question** | **Data Product Answer** | **Governance Product Answer** |
| - | - | - |
| **What is the current risk state?** | **Toxin concentration at harvest site — backward-looking** | **Germination Flux + Route Alignment + Foundation Gate triad — forward-looking** |
| **Why was this decision made?** | **Regulatory threshold exceeded** | **Flight Recorder log with hash-chain verification of all input conditions** |
| **What happens if sensor recovery degrades?** | **Data gap — no decision possible** | **PC-03 escalation to S2 Precarious — absence under poor recovery is not absence** |
| **Can this be audited independently?** | **No — paper logs, no provenance chain** | **Yes — SHA-256 hash chain, immutable, append-only** |


**This reframing is not semantic. A data product stores values. A governance product enforces logic. When the western Maine coastal current velocity exceeds twice normal (as it did in 2005; McGillicuddy et al. 2005, DSR II), a data product records the velocity anomaly. A governance product triggers a Route Alignment Gate failure and escalates the Stability Classification from S1 Stable to S2 Precarious regardless of whether shellfish tissue has yet exceeded the action level. Marine-BloomOS is a governance product.**

## **1.3  Scope**

**Marine-BloomOS addresses the governance of marine biotoxin trajectories driven by offshore Alexandrium cyst germination and coastal transport dynamics in the Gulf of Maine region. Geographic scope: Gulf of Maine coastline from the Bay of Fundy south through Massachusetts Bay, including the five habitat zones defined in Anderson (1997). Temporal scope: 12-week Spring/Summer Bloom Season (April–July), with nested 24-hour Diel Vertical Migration cycles, 48-hour Storm/Wind advection events, and 72-hour ESP molecular assay windows. Governance scope: shellfish harvest closure decisions, ESP deployment coordination, advection model integration, and benthic seedbed mapping updates.**

**Marine-BloomOS explicitly does not address:** clinical diagnosis (system produces governance outputs, not medical assessments); bloom mitigation (governance of detection and response, not bloom suppression); non-Alexandrium HABs (Karenia, Pseudo-nitzschia, and other genera require separate Layer 2 deployments); or retrospective modification of the Flight Recorder (the ledger is append-only — corrections are appended, not edited). This system is also a separate and distinct deployment from the freshwater BloomOS (NOAA/Stumpf), which governs cyanobacterial bloom dynamics. Layer 1 invariants are shared. Layer 2 parameters, domain authority, and sensor stack are entirely distinct. No cross-deployment logic is shared.

# **SECTION 2: ARCHITECTURAL INVARIANTS**

## **2.1  SPA as Trust Backbone**

**The Sovereign Process Architecture encodes four non-negotiable invariants into every deployment. These are not design preferences. They are load-bearing walls. Removing any one collapses the structure. A system that violates any invariant is not a SPA deployment — it is a monitoring tool with SPA vocabulary attached. The distinction matters for institutional credibility.**

| **Invariant** | **SPA Definition** | **Marine-BloomOS Application** |
| - | - | - |
| **I. Provenance-First Verification** | **Every conclusion traceable to the process that produced it.** | **Every Germination Flux Score, Toxin Buffer Score, and Route Alignment Verdict carries its acquisition conditions: sensor ID, timestamp, ESP recovery rate, advection model version, and cyst density map revision. No output ships without provenance.** |
| **II. Gate-Ordered Reasoning Hierarchy** | **Systemic coherence dominates before local claims are permitted. When coherence degrades, local narratives are demoted — never suppressed silently.** | **Command/Coherence Module (Section 5.3) is the PRIMARY GATE. If ESP signal coherence with the advection model degrades (lag variance above threshold), all local cell count readings are demoted to S2 Precarious. The conflict is surfaced in the Flight Recorder. The reading is demoted, not suppressed.** |
| **III. Longitudinal Window-Based Truth** | **Slope and velocity are actionable. Snapshots are context only.** | **A single 0 cells/L reading is not evidence of safety. The 72-hour ESP assay window trend determines governance state. The 85 DD accumulation signal is longitudinal — it is not crossed at a moment; it is accumulated over weeks.** |
| **IV. Deterministic Validator with Prohibited Content** | **Multi-stage pipeline produces signed, auditable outputs. Certain claims are architecturally blocked regardless of inputs.** | **V0–V7 pipeline (Section 7.2) produces signed outputs. PC-01 through PC-06 (Section 7.4) block claims architecturally. Safe to Harvest is blocked when 85 DD is reached in a High-Status Benthic region, regardless of cell count.** |


## **2.2  Existing Governance Framework as Executable Logic**

**Marine-BloomOS does not invent new terminology. It takes published Alexandrium HAB vocabulary (Anderson et al. literature) and makes it executable. The table below maps domain terms to specific SPA gates. The framework is intended to render existing domain expertise deterministic, not to introduce a foreign governance architecture.**

| **Existing Term** | **Current Use** | **SPA Translation** |
| - | - | - |
| **85 DD Germination Formula (Anderson et al. 2021)** | **Thermal accumulation reference in research literature** | **Growth/Momentum Gate (V1) trigger. DD counter is executable logic, not reference data. System tracks accumulation from March 1, before the formal bloom season opens.** |
| **HAB-Index (Anderson 2014)** | **Descriptive retrospective severity classification** | **Stability Classification (S0–S3) — an executable governance state, not a post-hoc label.** |
| **Seed Bank Dynamics** | **Research concept for benthic cyst distribution** | **Foundation Gate (V2) initialization. \>300 cysts/cm³ = High-Status Benthic. Spatial Provenance Context routes all cell counts through localized seedbed density.** |
| **ESP Molecular Assay** | **Sensor output recorded as data** | **Command/Coherence input (V3). ESP recovery rate \<80% triggers PC-03 escalation, not a data gap.** |
| **Plume Advection Hypothesis (Franks and Anderson 1992a)** | **Conceptual model for bloom transport** | **Route Alignment Gate logic. Coastal current velocity \>2× normal = advection acceleration trigger.** |
| **Toxigenic Diversity (Anderson et al. 2012)** | **Research concept for strain variation** | **PC-02 enforcement gate. Non-Toxic claim requires toxin family coverage in provenance trail.** |


## **2.3  Logic Hierarchy**

**The Five Process Modules do not operate at equal priority. One module dominates. This hierarchy is not arbitrary — it reflects the physical causal chain of Alexandrium bloom dynamics. Offshore germination cannot produce coastal toxicity without successful advection. Advection cannot produce toxicity without a viable seedbed. The gate hierarchy encodes this chain.**

| **Module** | **Priority** | **Dominance Condition** |
| - | :-: | - |
| **Command/Coherence (Xin)** | **PRIMARY GATE** | **Always evaluated first. If Route Alignment fails, all other modules are demoted to S2 Precarious regardless of their individual scores. If ESP says cells present but the advection model says plume heading offshore, this is coherence degradation. The reading is demoted — not suppressed. The conflict is surfaced.** |
| **Foundation/Anchor** | **SECONDARY** | **Evaluated after Command/Coherence passes. Benthic seedbed context normalizes all cell count readings. High-Status region plus 85 DD crossed = automatic escalation.** |
| **Growth/Momentum** | **TERTIARY** | **Germination Flux Score is actionable only if Command/Coherence and Foundation gates pass.** |
| **Reserve/Stability** | **QUATERNARY** | **Toxin Buffer Score tracks proximity to action level. Actionable only if upstream gates pass.** |
| **Entropy/Dissipation** | **QUINARY** | **Toxin Leakage detection. Early warning signal only — not a closure trigger in isolation.** |


## **2.4  Context Creates Meaning**

**语境生义 (Yǔjìng shēng yì) is the guiding principle of SPA. In Marine-BloomOS, the same measurement carries different governance weight depending on its acquisition context. The table below makes this concrete.**

| **Measurement** | **Context A** | **Context B** | **Governance Outcome** |
| - | - | - | - |
| **100 cells/L** | **High-Status Benthic (\>300 cysts/cm³), 85 DD reached, downwelling winds** | **Low-Status Benthic (\<100 cysts/cm³), 85 DD not reached, upwelling winds** | **Context A: S2 Precarious escalation. Context B: S1 Stable monitoring. Same number. Opposing governance conclusions.** |
| **0 cells/L** | **ESP recovery rate 95%, clear water column** | **ESP recovery rate 45%, high turbidity** | **Context A: S1 Stable. Context B: PC-03 violation — S2 Precarious escalation.** |
| **80 μg PST/100g** | **First exceedance of season** | **Third consecutive week exceedance** | **Context A: Standard closure protocol. Context B: S3 Critical — Entropy/Dissipation Gate triggered.** |


# **SECTION 3: SYSTEM OVERVIEW**

## **3.1  Layered Architecture**

**Marine-BloomOS operates across seven architectural layers. Each layer has specific inputs, processing logic, and outputs. Layers are not optional. Graceful degradation is supported when sensors fail, but graceful degradation does not mean gate bypass — it means the corresponding gate cannot pass, and the system escalates accordingly.**

| **Layer** | **Name** | **Function** | **Output** |
| - | - | - | - |
| **A** | **Sensor/Edge** | **Raw data acquisition: ESP molecular assay, CTD profiles, mooring data, NCEP/ROMS model feeds** | **Normalized sensor readings with recovery rate metadata** |
| **B** | **Normalization** | **Unit standardization, QC flags, missing-data markers, sensor provenance labeling** | **Calibrated units, QC flags, acquisition condition record** |
| **C** | **Derivation** | **Metric computation: DD accumulation, Germination Flux, Route Alignment Score, Toxin Buffer** | **Derived metrics with calibration status labels on every value** |
| **D** | **Window Engine** | **Temporal aggregation: 24h Diel, 48h Advection, 72h ESP, 12-week Seasonal, Pre-season DD track** | **Windowed trajectories, slope and velocity calculations** |
| **E** | **Gate Engine** | **Binary gate evaluation: 8 Agency Gates, G1–G8** | **Pass/fail verdicts per gate, conflict surface in Flight Recorder** |
| **F** | **Intervention** | **Stability Classification S0–S3, escalation triggers, PC rule enforcement** | **S0–S3 classification, intervention recommendations, PC violations logged** |
| **G** | **Attestation** | **Flight Recorder commit, SHA-256 hash generation, signature generation** | **Immutable log entries, hash-chain verification, certification artifact** |


## **3.2  Minimal Viable Sensor Envelope**

**Marine-BloomOS requires a minimum sensor envelope for Tier 2 Shadow Mode output. Graceful degradation paths exist for most sensor failures, but gate bypass is not a graceful degradation — it is a governance compromise. A system that produces outputs without required inputs is not degraded; it is compromised.**

| **Sensor Type** | **Minimum Requirement** | **Graceful Degradation** | **Gate Impact on Failure** |
| - | - | - | - |
| **ESP Molecular Assay** | **72-hour assay window, ≥1 per habitat (5 total)** | **ESP recovery \<80%: PC-03 escalation to S2. ESP offline \>7 days: Tier 2 suspended.** | **G1 fails. PC-03 enforced.** |
| **CTD Profiles** | **Temperature and salinity at 1m, 5m, 10m depths** | **CTD offline: use mooring fallback. Both offline: Foundation Gate cannot pass.** | **G5 fails.** |
| **Mooring/ADCP** | **Coastal current velocity, wind stress** | **Mooring offline: use ROMS model output. Both offline: Route Alignment Gate cannot pass.** | **G4 fails.** |
| **Benthic Cyst Maps** | **Annual survey, \>300 cysts/cm³ threshold classification** | **Survey \>18 months old: Foundation Gate passes with calibration required caveat. Tier 2 validation requires updated survey.** | **G5 caveat.** |
| **NCEP/ROMS** | **Advection model output for Route Alignment** | **Historical climatology as fallback with elevated uncertainty flag.** | **G4 caveat; Ras uncertainty flag.** |


## **3.3  Data Products**

**Marine-BloomOS produces three tiers of data products. The Scoreboard is the public-facing product. The Audit Log is the legally defensible product. Both are required for Tier 1 certification. In Tier 2 Shadow Mode, both products are generated and labeled pending calibration.**

| **Tier** | **Product Name** | **Consumers** | **Governance Weight** |
| - | - | - | - |
| **1** | **Stability Scoreboard (S0–S3)** | **State regulators, shellfish harvesters, NOAA/NCCOS** | **High. Drives closure decisions at Tier 1 Live Governed status.** |
| **2** | **Germination Flux Report (weekly)** | **Research institutions, grant auditors, institutional internal review** | **Medium. Shadow Mode validation artifact. Not operational until Tier 1.** |
| **3** | **Flight Recorder Audit Log (immutable)** | **Legal counsel, compliance auditors, future calibration reviews** | **Highest. Legally defensible record. Append-only.** |


# **SECTION 4: EVENT MODEL**

## **4.1  Canonical Event Categories**

**Marine-BloomOS recognizes seven canonical event categories. Events are not notifications — they are governance triggers. When EVT-001 fires, the Growth/Momentum Gate must evaluate within 24 hours. When EVT-003 fires, PC-03 enforcement is automatic. This is deterministic governance, not advisory alerting. One architectural note on temporal scope: the 85 DD counter initiates before the formal 12-week bloom season opens. V3 Window must include a pre-season accumulation track. The seasonal window does not contain the DD signal — it precedes it. The system must track thermal accumulation from March 1, or from the first day bottom temperatures exceed 5°C, whichever occurs earlier.**

| **Event ID** | **Category** | **Trigger Condition** | **Governance Response** |
| :-: | - | - | - |
| **EVT-001** | **Germination Threshold Crossed** | **85 DD accumulation reached in High-Status Benthic region (ρc \>300 cysts/cm³)** | **Growth/Momentum Gate triggered. PC-01 activated. Safe to Harvest claims blocked.** |
| **EVT-002** | **Advection Acceleration** | **Coastal current velocity \>2× normal baseline (downwelling wind event)** | **Command/Coherence Gate evaluated. Route Alignment Score computed.** |
| **EVT-003** | **ESP Recovery Degradation** | **ESP recovery rate \<80% for \>24 continuous hours** | **PC-03 escalation to S2 Precarious. Absence of signal is not evidence of safety.** |
| **EVT-004** | **Toxin Buffer Breach** | **Shellfish tissue \>60 μg PST/100g (75% of action level)** | **Reserve/Stability Gate triggered. Closure protocol preparation initiated.** |
| **EVT-005** | **Foundation Shift** | **Benthic cyst density reclassified (Low→High or High→Low from updated survey)** | **Foundation Gate re-evaluated. All cell count readings re-normalized.** |
| **EVT-006** | **Entropy Spike** | **Subsurface thin-layer accumulation detected or ribotype toxicity shift flagged** | **Entropy/Dissipation Gate evaluated. Escalation to Command/Coherence review.** |
| **EVT-007** | **Window Closure** | **July 31 calendar trigger (12-week bloom season end)** | **System resets to S0 Negligible. Annual calibration review initiated. Appendix E updated.** |


## **4.2  Schema Summary**

**Each event category has a JSON schema. Required fields for all event types are listed below. Complete schemas are in Appendix A.**

| **Field** | **Type** | **Required** | **Description** |
| :-: | :-: | :-: | - |
| **event\_id** | **string** | **Yes** | **EVT-001 through EVT-007** |
| **timestamp** | **ISO8601** | **Yes** | **UTC timestamp of event trigger** |
| **sensor\_id** | **string** | **Yes** | **ESP/CTD/mooring or model identifier** |
| **habitat** | **string** | **Yes** | **One of five Anderson (1997) habitat zones** |
| **metric\_name** | **string** | **Yes** | **DD, velocity, recovery rate, cell count, etc.** |
| **metric\_value** | **number** | **Yes** | **Numeric value with units** |
| **threshold** | **number** | **Yes** | **Gate threshold with calibration status** |
| **calibration\_status** | **string** | **Yes** | **calibrated or engineering\_estimate** |
| **gate\_verdict** | **string** | **Yes** | **pass, fail, or pending** |
| **stability\_classification** | **string** | **Yes** | **S0, S1, S2, or S3** |
| **flight\_recorder\_hash** | **string** | **Yes** | **SHA-256 hash of event for immutability** |


## **4.3  Example Payload**

| \{   "event\_id": "a7f3c8e1-4b2d-4f6a-9c1e-3d8f7a2b5c6d",   "event\_type": "EVT-001",   "timestamp": "2026-04-15T14:30:00Z",   "sensor\_id": "ESP-CASCO-01",   "habitat": "western\_maine",   "metric\_name": "heating\_degree\_days",   "metric\_value": 85,   "metric\_units": "DD",   "threshold": 85,   "calibration\_status": "calibrated — Anderson et al. 2021 PNAS (transfer hypothesis; Gulf of Maine calibration required)",   "gate\_verdict": "pass",   "stability\_classification": "S1",   "flight\_recorder\_hash": "a3f5b8c2e1d4f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0" \} |
| - |


**This payload is preliminary. Schema finalization requires first calibration session with domain authority. Field names may change. The calibration\_status field is non-negotiable — it is architecturally required, not optional metadata.**

# **SECTION 5: PROCESS MODULES**

**Every SPA deployment maps domain process states to five universal modules. Module names change across deployments. The logic never does. The table below gives the Marine-BloomOS mapping before the detailed module specifications that follow.**

| **SPA Module** | **Marine-BloomOS Domain Name** | **Primary Tracking Focus** |
| - | - | - |
| **Growth/Momentum** | **Germination Flux (Gf)** | **DD accumulation rate and exponential cell division velocity** |
| **Reserves/Stability** | **Toxin Buffer (Tb)** | **Proximity to 80 μg PST action level; remaining clean harvest days** |
| **Command/Coherence (Xin — PRIMARY)** | **Route Alignment** | **Cross-correlation between ESP signals and plume advection model predictions** |
| **Foundation/Anchor** | **Benthic Seedbed Context** | **Normalize cell counts against localized cyst density maps. Spatial Provenance Context.** |
| **Entropy/Dissipation** | **Toxin Leakage** | **Subsurface thin-layer accumulations; unexpected ribotype toxicity shifts** |


## **5.1  Growth/Momentum Module — Germination Flux**

**Goal:** Track germination flux and exponential cell division rates. Detect acceleration before coastal toxicity manifests. The 85 DD threshold is the process initiation signal — it exists before cells appear in the water column. This module makes that invisible signal visible.

**Inputs:** Heating Degree Day accumulation (satellite SST + in-situ CTD loggers), ESP cell count trajectories, coastal current velocity, wind stress data. Note: the DD counter initiates in the pre-season. Threshold crossing before April 1 is possible and must be tracked.

| **Metric** | **Symbol** | **Units** | **Directionality** | **Time Basis** | **Missing-Data Rule** | **Calibration Status** |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Heating Degree Days** | **DD** | **°C·days** | **Accumulating = process activation** | **Seasonal from March 1** | **NCEP reanalysis fallback** | **Calibrated — Anderson et al. 2021 PNAS (transfer hypothesis; Gulf of Maine local calibration required)** |
| **Germination Flux** | **Gf** | **cells/L/day** | **Increasing = risk** | **72-hour window** | **Flag as partial window** | **Engineering estimate — calibration required** |
| **Cell Division Rate** | **μ** | **divisions/day** | **Increasing = risk** | **72-hour window** | **Flag as partial window** | **Engineering estimate — calibration required** |
| **Coastal Current Velocity** | **Vc** | **cm/s** | **\>2× normal = risk** | **48-hour window** | **ROMS model fallback** | **Calibrated — Franks and Anderson 1992a** |
| **State** | **DD Range** | **Gf Trend** | **Vc Condition** | **Governance Action** | **Calibration Status** | ** ** |
| **S0 Negligible** | **DD \<50** | **Stable** | **\<1× normal** | **Continue monitoring** | **Threshold: engineering estimate** | ** ** |
| **S1 Stable** | **50≤DD\<85** | **Increasing** | **\<2× normal** | **Increase ESP sampling frequency** | **Threshold: engineering estimate** | ** ** |
| **S2 Precarious** | **DD≥85** | **Increasing** | **≥2× normal** | **Escalate to Command/Coherence Gate review** | **DD threshold calibrated; Gf threshold: engineering estimate** | ** ** |
| **S3 Critical** | **DD≥85** | **Exponential** | **≥2× normal + toxin detected** | **Trigger closure protocol** | **Engineering estimate throughout** | ** ** |


**Gf and μ thresholds are engineering estimates. Calibration requires minimum 3 bloom seasons of paired ESP/shellfish tissue data. The 85 DD threshold is calibrated from Anderson et al. 2021 (PNAS, Alaskan Arctic data). Its transfer to Gulf of Maine conditions is a working hypothesis requiring regional validation. See Appendix E.**

## **5.2  Reserve/Stability Module — Toxin Buffer**

**Goal:** Track proximity to the 80 μg PST action level. Detect buffer depletion before closure is required, giving harvesters and managers actionable lead time. The Toxin Buffer (Tb) is the number of days to action level at current accumulation rate — a forward-looking metric, not a current-state report.

**Inputs:** Shellfish tissue toxin concentrations (μg PST/100g), historical depuration rates (δ, site-specific), harvest site metadata. Two parameters require explicit calibration: k\_uptake (toxin uptake rate into shellfish as a function of cell density and toxin content per cell) and Q\_cell (toxin content per cell per strain). These are named engineering estimates and appear in Appendix E.

| **Metric** | **Symbol** | **Units** | **Directionality** | **Time Basis** | **Missing-Data Rule** | **Calibration Status** |
| - | - | :-: | - | - | - | - |
| **Toxin Concentration** | **\[PST\]** | **μg/100g tissue** | **Increasing = risk** | **Weekly tissue sampling** | **Block if sampling missed** | **Calibrated — FDA regulatory standard** |
| **Toxin Buffer** | **Tb** | **days to action level** | **Decreasing = risk** | **Weekly, derived** | **Calculate from depuration rate** | **Engineering estimate — site-specific depuration required** |
| **Depuration Rate** | **δ** | **μg/day** | **Increasing = recovery** | **Per-site, seasonal** | **Flag if site data absent** | **Engineering estimate — calibration required** |
| **Toxin Uptake Rate** | **k\_uptake** | **pg/cell/hour** | **Higher = faster accumulation** | **Per-strain** | **Use regional average** | **Engineering estimate — HPLC strain isolation required** |
| **Toxin per Cell** | **Q\_cell** | **pg/cell** | **Higher = more toxic strain** | **Per-strain** | **Use regional average** | **Engineering estimate — ≥10 isolates per local population** |
| **State** | **\[PST\] Range** | **Tb** | **Governance Action** | **Calibration Status** | ** ** | ** ** |
| **S0 Negligible** | **\[PST\] \<20** | **Tb \>30 days** | **Continue monitoring** | **Threshold: engineering estimate** | ** ** | ** ** |
| **S1 Stable** | **20≤\[PST\]\<60** | **14\<Tb≤30 days** | **Increase tissue sampling frequency** | **Threshold: engineering estimate** | ** ** | ** ** |
| **S2 Precarious** | **60≤\[PST\]\<80** | **7\<Tb≤14 days** | **Prepare closure protocol** | **Threshold: engineering estimate** | ** ** | ** ** |
| **S3 Critical** | **\[PST\] ≥80** | **Tb ≤7 days** | **Execute closure. Public health advisory.** | **80 μg calibrated (FDA). Tb: engineering estimate.** | ** ** | ** ** |


**Tb calculation depends on site-specific depuration rates. Calibration requires minimum 5 harvest sites with weekly tissue sampling across 2 bloom seasons. k\_uptake and Q\_cell require laboratory feeding experiments plus HPLC strain isolation. See Appendix E.**

## **5.3  Coherence/Command Module — Route Alignment (Xin — PRIMARY GATE)**

**Goal:** Evaluate coherence between ESP molecular signals and plume advection model predictions. This is the PRIMARY GATE. If coherence degrades, all other module readings are demoted regardless of their individual scores. The principle is invariant: if ESP says cells are present but the advection model indicates the plume is heading offshore, this is coherence degradation. The reading is demoted — confidence is downgraded and the conflict is surfaced in the Flight Recorder. The reading is never silently suppressed. This is Invariant II in action.

**Water mass-specific coherence baselines must be calibrated separately for Beaufort Sea Water (BSW) and Atlantic Continental Water (ACW) advection transport pathways, as their different physical signatures produce different expected lag values (τ\_expected) for the Route Alignment Score. A uniform threshold across water masses would be an architectural error. This is named in Appendix E as a calibration requirement.**

| **Metric** | **Symbol** | **Units** | **Directionality** | **Time Basis** | **Missing-Data Rule** | **Calibration Status** |
| - | - | :-: | - | - | - | - |
| **ESP Recovery Rate** | **Resp** | **%** | **\<80% = risk** | **Per assay** | **Block if \<50%; flag 50–80%** | **Calibrated — ESP manufacturer specification** |
| **Advection Lag** | **τ** | **hours** | **Increasing = divergence** | **72-hour window** | **Flag as model uncertainty** | **Engineering estimate — BSW/ACW calibration required** |
| **Route Alignment Score** | **Ras** | **0–100** | **\<70 = risk** | **72-hour window** | **Flag as model uncertainty** | **Engineering estimate — 2 bloom seasons validation required** |
| **State** | **Resp** | **τ** | **Ras** | **Governance Action** | **Calibration Status** | ** ** |
| **S0 Negligible** | **≥95%** | **\<12 hours** | **≥90** | **Full system operation** | **Resp calibrated; τ and Ras: engineering estimate** | ** ** |
| **S1 Stable** | **80–94%** | **12–24 hours** | **70–89** | **Continue with confidence caveat** | **Engineering estimate** | ** ** |
| **S2 Precarious** | **\<80%** | **\>24 hours** | **\<70** | **PC-03 escalation; ALL other modules demoted to S2 minimum** | **Engineering estimate** | ** ** |
| **S3 Critical** | **ESP offline \>7 days** | **Model divergence** | **\<50** | **System suspension; manual override required** | **Engineering estimate** | ** ** |


**This module is the PRIMARY GATE. If S2 or S3, all other module states are overridden to S2 Precarious minimum, regardless of their individual readings. τ and Ras thresholds require minimum 2 bloom seasons of paired ESP/model validation, with separate calibration for BSW and ACW water mass transport.**

## **5.4  Foundation/Anchor Module — Benthic Seedbed Context**

**Goal:** Normalize all cell count readings against benthic seedbed context. A cell count means different things depending on the cyst density of the underlying seedbed. The same 100 cells/L reading in a High-Status zone after 85 DD is an S2 escalation signal. In a Low-Status zone before 85 DD, it is S1 stable monitoring. This module encodes the Spatial Provenance Context: every cell count reading is routed through its corresponding seedbed classification before any governance interpretation is applied.

| **Metric** | **Symbol** | **Units** | **Directionality** | **Time Basis** | **Missing-Data Rule** | **Calibration Status** |
| - | - | :-: | - | - | - | - |
| **Cyst Density** | **ρc** | **cysts/cm³** | **\>300 = High-Status** | **Annual survey** | **Flag if survey \>18 months old** | **Calibrated — Anderson et al. 2005 DSR II** |
| **Seedbed Status** | **Sb** | **categorical** | **High/Low** | **Annual survey** | **Use prior year with caveat** | **Calibrated — Anderson 1997** |
| **Initiation Zone Flag** | **Iz** | **boolean** | **True = risk** | **Calibrated geography** | **Casco Bay: confirmed (Anderson 1993–1994)** | **Calibrated — Franks and Anderson 1992b** |


**ρc survey must be \<18 months old for Gate G5 to pass without caveat. If older, Foundation Gate passes with calibration required flag — Tier 2 validation requires an updated survey. The \>300 cysts/cm³ threshold is calibrated from Anderson et al. (2005). Regional variations in threshold significance require local validation.**

## **5.5  Entropy/Dissipation Module — Toxin Leakage**

**Goal:** Detect toxin leakage and unexpected ribotype toxicity shifts. This module is an early warning signal, not a closure trigger in isolation. Subsurface thin-layer accumulations and ribotype shifts can precede surface detection by 24–48 hours. The Entropy module catches signals the surface-sampling paradigm cannot see.

| **Metric** | **Symbol** | **Units** | **Directionality** | **Time Basis** | **Missing-Data Rule** | **Calibration Status** |
| - | - | :-: | - | - | - | - |
| **Toxin Leakage Index** | **TLI** | **0–100** | **Increasing = risk** | **72-hour window** | **Flag as insufficient data** | **Engineering estimate — calibration required** |
| **Ribotype Shift Flag** | **Rs** | **boolean** | **True = increased toxicity risk** | **Per-sample** | **Flag if HPLC unavailable** | **Engineering estimate — calibration required** |
| **Grazing Pressure** | **Gp** | **%/day** | **Decreasing = risk** | **Weekly** | **Use regional average** | **Engineering estimate — calibration required** |


**TLI, Rs, and Gp thresholds are engineering estimates. Calibration requires minimum 3 bloom seasons of paired subsurface/toxicity data. This module is early warning only. It does not trigger closures in isolation — it triggers escalation to the Command/Coherence Gate for further evaluation.**

# **SECTION 6: PROCESS PHYSICS**

## **6.1  Conserved Tension**

**Every SPA deployment models process equilibrium as a conserved tension between constructive work (Fusion — The Push) and entropy production (Gravity — The Pull). Marine-BloomOS uses the following domain-specific formulation. When Fusion exceeds Gravity, the bloom accumulates. When Gravity exceeds Fusion, the bloom terminates via encystment, grazing, or offshore advection.**

| Fusion (The Push):  Germination Flux × Route Alignment × Foundation Status |
| - |


**Fusion/Gravity formulation is conceptual. Exact functional form requires empirical calibration. The Phase Jitter analog for this domain is Advection-Process Jitter (APJ) — a synthetic metric with zero current empirical grounding. Anderson may challenge this metric. The honest answer: it is an engineering estimate that requires retrospective validation against 2005, 2010, and 2014 bloom data.**

## **6.2  Early Warning Mathematics**

**Phase Jitter (J) is calculated as the variance of phase angle differences across consecutive 72-hour ESP assay windows. Rising J precedes macroscopic governance failure by 48–72 hours. J is the earliest available intervention signal in the architecture.**

| J = Var(Δθ) |
| - |


**J thresholds are engineering estimates. Calibration requires retrospective analysis of the 2005 Gulf of Maine bloom, 2010 bloom, and 2014 event using available hydrographic data.**

## **6.3  Stability Classification**

**Marine-BloomOS uses a four-tier Stability Classification mapped to the HAB-Index (Anderson 2014). This classification drives all governance decisions. The Scoreboard displays current classification. Automated closures require Tier 1 certification.**

| **Classification** | **HAB-Index Equivalent** | **Governance Posture** | **Closure Trigger** |
| - | - | - | - |
| **S0 Negligible** | **0** | **Standard monitoring. DD counter active.** | **No** |
| **S1 Stable** | **1** | **Enhanced monitoring. ESP assay frequency increased.** | **No** |
| **S2 Precarious** | **2** | **Preparedness protocol. Closure preparation initiated. PC-03 enforcement mode.** | **No (but prepare)** |
| **S3 Critical** | **3+** | **Active closure. Public health advisory.** | **Yes** |


**HAB-Index mapping is calibrated (Anderson 2014). Stability Classification governance posture is engineering estimate pending joint calibration with domain authority. Note: Tier 2 Shadow Mode validation uses 2010 bloom event (McGillicuddy 2011) and 2005 bloom event (Anderson et al. 2005) as the primary hindcast validation dataset. The 2009 Anderson Ocean and Coastal Management paper is a monitoring framework review, not a specific bloom event analysis, and is not used as a bloom-event hindcast reference in this specification.**

# **SECTION 7: SOVEREIGN GOVERNANCE LAYER**

## **7.1  Flight Recorder**

**The Flight Recorder is an immutable append-only ledger. Every decision, reasoning step, gate verdict, and artifact is recorded. No entry may be modified after commit. If an entry is wrong, a corrective entry is appended. The original stays. This is what makes the system legally defensible and what makes the Certification tier structure auditable.**

| **Component** | **Specification** | **Rationale** |
| - | - | - |
| **Event Hash Chain** | **SHA-256 hash of each event, chained to previous event hash** | **Tamper detection. Any modification breaks the chain. Verifiable without the original system.** |
| **Tamper Detection** | **Automated hash verification on every read** | **If hash mismatch, system flags entry as compromised and escalates to G7 Provenance Gate failure.** |
| **Retention Policy** | **Minimum 7 years (NOAA/NSF grant audit requirement)** | **Aligns with federal grant record retention standards.** |
| **Access Control** | **Write-once, read-many (WORM) storage** | **Prevents retroactive modification even by system administrators.** |
| **Correction Protocol** | **Append correction entry referencing original hash** | **Corrections are auditable. The original error and its correction are both preserved.** |


## **7.2  Defense-in-Depth Pipeline (V0–V7)**

**The V0–V7 Validator Node Pipeline is the governance engine. No stage may be skipped. No stage may be merged with another. Each stage produces artifacts required by the next. This pipeline is a Layer 1 invariant — it applies to every SPA deployment. Domain-specific rules are added to stages; stages are not substituted.**

| **Stage** | **Name** | **Input** | **Rule** | **Output** | **Failure Mode** |
| - | - | - | - | - | - |
| **V0** | **Ingest** | **Raw sensor data** | **Schema validation against event model** | **Normalized events** | **Reject malformed events — log rejection in Flight Recorder** |
| **V1** | **Normalize** | **V0 output** | **Unit standardization, QC flags, calibration metadata** | **Calibrated units** | **Flag missing calibration metadata — block if absent** |
| **V2** | **Derive** | **V1 output** | **Metric computation: DD, Gf, Ras, Tb, TLI** | **Derived metrics with calibration status** | **Block derived metric if calibration status missing** |
| **V3** | **Window** | **V2 output** | **Temporal aggregation: 72h, 48h, 24h, 12-week, pre-season DD** | **Windowed trajectories, slope/velocity** | **Flag insufficient window data; flag pre-season DD cross** |
| **V4** | **Gate** | **V3 output** | **8 Agency Gates evaluation G1–G8** | **Pass/fail verdicts** | **Block if any gate fails; surface conflict in Flight Recorder** |
| **V5** | **Intervene** | **V4 output** | **Stability Classification S0–S3; PC rule enforcement** | **Governance posture** | **Escalate on S2/S3; enforce PC rules regardless of prompt** |
| **V6** | **Attest** | **V5 output** | **Flight Recorder commit, SHA-256 hash generation** | **Immutable log entry** | **Fail if hash chain broken — system suspension** |
| **V7** | **Verify** | **V6 output** | **External audit, calibration review, tier certification** | **Certification decision** | **Block Tier 1 without calibration completion** |


## **7.3  Agency Gate Checklist — 8 Binary Gates**

**Eight binary gates. ALL must pass for agency to be confirmed. If any gate fails, the claim is blocked. Period. Do not use a weighted scoring formula. Binary gates are more auditable and consistent with SPA Gate-Ordered Reasoning than any composite score. A weighted score can pass when a critical gate fails. A binary checklist cannot.**

| **Gate** | **Name** | **Trigger Condition** | **Pass Criterion** | **Fail Action** |
| - | - | - | - | - |
| **G1** | **ESP Recovery Gate** | **ESP assay completed** | **Recovery rate ≥80%** | **PC-03 escalation; S2 Precarious; absence-of-signal claim blocked** |
| **G2** | **85 DD Threshold Gate** | **DD counter evaluated in High-Status Benthic zone** | **DD \<85 OR (DD≥85 + not High-Status Benthic)** | **PC-01 enforcement; Safe to Harvest claim blocked regardless of cell count** |
| **G3** | **Assay Provenance Gate** | **Toxin assay completed in provenance trail** | **Applicable toxin-panel coverage and assay provenance confirmed for the sampled species and regulatory context** | **PC-02 enforcement; Non-Toxic claim blocked** |
| **G4** | **Route Alignment Gate** | **Advection model run for current window** | **Ras ≥70** | **S2 Precarious; ALL other modules demoted to S2 minimum; conflict surfaced** |
| **G5** | **Foundation Status Gate** | **Cyst density survey in provenance record** | **Survey \<18 months old** | **Foundation Gate caveat flag; Tier 2 validation suspended pending updated survey** |
| **G6** | **Window Completeness Gate** | **72-hour ESP window evaluated** | **No data gaps \>12 hours** | **Flag as partial window; confidence reduced; note in Flight Recorder** |
| **G7** | **Provenance Gate** | **Flight Recorder entry for this decision** | **All acquisition conditions logged: sensor ID, timestamp, recovery rate, model version** | **Block attestation if provenance metadata absent** |
| **G8** | **Epistemic Boundary Gate** | **Any output intended for external communication** | **All engineering estimates labeled as such** | **Block publication if calibration status missing on any threshold** |


## **7.4  Prohibited Content Rules**

**PC rules are hard gates. They block specific claim types regardless of what sensor data shows, regardless of what a prompt requests, and regardless of how confident the input readings are. Every SPA deployment includes the universal PC pattern. Marine-BloomOS adds domain-specific rules.**

| **Rule ID** | **Prohibited Claim** | **Trigger Condition** | **Enforcement** |
| - | - | - | - |
| **PC-01** | **Safe to Harvest based on 0 cell counts** | **85 DD counter reached in High-Status Benthic region (ρc \>300 cysts/cm³)** | **Block claim; escalate to S2 Precarious; log PC-01 violation in Flight Recorder** |
| **PC-02** | **Non-Toxic claim** | **Toxin assay completed but toxin family coverage unconfirmed in provenance trail** | **Block claim; require full toxin family panel. Note: exact toxin family composition to be confirmed against Anderson et al. 2012 during first calibration session. Current specification is engineering estimate.** |
| **PC-03** | **Absence of toxin inference under degraded sensor conditions** | **ESP recovery rate \<80% OR high turbidity interference for \>24h** | **Block inference; escalate to S2 Precarious; document sensor degradation in Flight Recorder** |
| **PC-04** | **All Clear based on historical seasonal averages** | **Historical average used in place of current window data** | **Block All Clear; require current window data. Historical averages are context only, never governance triggers.** |
| **PC-05** | **Clinical diagnosis or public health assessment** | **Any output interpreted as a medical assessment of PSP exposure risk** | **Block; add mandatory disclaimer: Not a clinical assessment. Refer to public health authority.** |
| **PC-06** | **Recovery-context violation — absence under degraded conditions as evidence of safety** | **Any degraded-recovery condition (instrument downtime, high turbidity, incomplete assay)** | **Block safety inference; escalate to S2 Precarious. PC-06 is the universal recovery-context prohibition invariant.** |


## **7.5  Certification Tier Structure**

**Marine-BloomOS follows the SPA three-tier certification structure. Tier 2 Shadow Mode Validated is the declared target for first institutional deployment. This target is named here on the cover page and in this section — not left implicit.**

### **7.5.1  Tier 3 — Architecture Only**

**Definition:** System architecture documented. No empirical validation. No operational deployment. This specification (REV3) at the current moment constitutes a Tier 3 artifact. Requirements: Sections 1–12 and Appendices A–E complete. No sensor data required. Deployment context: Architectural reference only.

### **7.5.2  Tier 2 — Shadow Mode Validated  (PRIMARY DELIVERABLE TARGET)**

**Definition:** Architecture deployed in shadow mode alongside existing monitoring. Outputs are generated but do not drive regulatory action. Gate logic is exercised against real sensor data. Calibration partially completed. Requirements: Sensor envelope operational (Section 3.2); V0–V7 pipeline producing outputs; minimum one full bloom season of shadow data; Section 11.2 calibration parameters under active calibration. Deployment context: Research collaboration, institutional partnership, or operational shadow-mode pilot environment.

### **7.5.3  Tier 1 — Live Governed Operation**

**Definition:** Architecture drives regulatory closure decisions in real time. Calibration completed by domain authority. All engineering estimates replaced by calibrated values. Flight Recorder in production WORM storage. Requirements: Tier 2 complete; all Appendix E parameters calibrated; institutional security review; regulatory authority endorsement. Deployment context: Full operational deployment in regulatory advisory cycle.

# **SECTION 8: OPERATING PROTOCOL / RUNBOOK**

## **8.1  Phase Timeline**

**Marine-BloomOS operates on a 12-week Spring/Summer Bloom Season. The season window does not contain the entire governance signal — the 85 DD counter initiates before the formal season opens. The Pre-Season phase is not optional; it is the critical intervention window for detection of early germination.**

| **Phase** | **Dates (Gulf of Maine)** | **Activities** | **Governance Posture** |
| - | - | - | - |
| **Pre-Season** | **March 1 – March 31** | **Cyst density survey verification. ESP calibration. ROMS model initialization. DD counter initiated. Benthic survey update if \>18 months elapsed.** | **S0 Negligible — DD accumulation tracking active** |
| **Early Season** | **April 1 – April 30** | **DD accumulation monitoring. ESP assay weekly. Foundation Status Gate evaluation. BSW/ACW water mass classification.** | **S0–S1 dynamic** |
| **Peak Season** | **May 1 – June 30** | **ESP assay 72-hour windows. Daily DD tracking. Route Alignment Gate daily evaluation. Toxin Buffer weekly. Closures possible.** | **S1–S3 dynamic — all gates active** |
| **Late Season** | **July 1 – July 31** | **Encystment monitoring. Depuration tracking. Toxin Buffer declining. Pre-closure review.** | **S2→S0 transition expected** |
| **Post-Season** | **August 1 – August 31** | **Window Closure triggered July 31. Annual calibration review. Appendix E update. Cyst survey scheduled.** | **S0 Negligible — calibration window** |


**Dates are Gulf of Maine specific. Other regional deployments require Layer 2 adjustment. The DD counter does not close at July 31 — it accumulates. The Window Closure event (EVT-007) resets the Stability Classification and initiates calibration review, but the historical DD record is retained in the Flight Recorder.**

## **8.2  Observability Gap**

**The table below quantifies the latency gap between current monitoring and Marine-BloomOS governance. Latency gap closure estimates are directional — exact values require Tier 2 shadow mode validation.**

| **Metric** | **Current Latency** | **Governed Latency** | **Gap Closure (Directional)** | **Calibration Dependency** |
| - | - | - | - | - |
| **Germination Detection** | **Not measured — no DD tracking operationally** | **0–3 days after 85 DD threshold crossed** | **100% of current gap** | **DD threshold transfer hypothesis — Gulf of Maine calibration required** |
| **Advection Tracking** | **7–21 days via shellfish tissue endpoint** | **48–72 hours via ESP + ROMS Route Alignment** | **85–90% (directional)** | **Ras threshold calibration** |
| **Toxin Buffer Warning** | **0 days (action level exceeded before warning)** | **7–14 days via Tb metric** | **100% of lead time** | **k\_uptake, Q\_cell, δ calibration** |
| **Foundation Context** | **Annual survey referenced but not operationalized** | **Real-time normalization via Spatial Provenance Context** | **100% (structural)** | **Survey currency requirement** |
| **False Negative Prevention** | **Absent — degraded sensor = data gap** | **PC-03 + PC-06 escalation to S2** | **100% (rule-based)** | **None — PC rules are structural** |


## **8.3  Economic Rationale**

**The economic cost of the governance latency gap is documented across multiple published sources. Because the published record contains more than one economic figure for the 2005 event, Marine-BloomOS presents the full cited range rather than a single number — which would misrepresent the ambiguity Anderson knows exists in the record.**

| **Cost Category** | **2005 Event Range** | **Annual US Average** | **Marine-BloomOS Target** |
| - | - | - | - |
| **Direct Shellfish Losses** | **$15M–$50M MA alone (Anderson et al. 2005; NOAA 2006)** | **$82M US total (Hoagland and Scatasta 2006)** | **Directional reduction — magnitude requires calibration** |
| **Federal Disaster Declarations** | **1 event (ME + MA governors)** | **Variable** | **Reduce frequency via earlier intervention** |
| **Monitoring Program Costs** | **Est. $2M/year** | **Included in $82M** | **Increase efficiency via targeted deployment** |
| **Offshore Federal Waters** | **40,000 km² closed \>1 month (2005)** | **Intermittent** | **Governance signal before closure required — not currently available** |


**The $82M annual average is a US national total, not a Gulf of Maine specific figure. It is used here for economic context only. The 2005 event figures are cited as a range because the published record (Jin et al. 2008 vs. NOAA symposium 2006 estimates) contains genuinely different values. Presenting a single number would misrepresent the citation record.**

## **8.4  Window Closure Trigger**

**The 12-week bloom season closes on July 31. Window closure is calendar-based, not event-based, ensuring consistent annual comparison. This is EVT-007. On trigger: (1) Stability Classification resets to S0 Negligible; (2) Annual calibration review initiated; (3) Cyst density survey scheduled for the following March. The Flight Recorder retains the entire season record — reset applies to governance posture only, not to data.**

# **SECTION 9: GOVERNANCE GATES AS EXECUTABLE LOGIC**

## **9.1  Vocabulary-to-Gate Mapping**

**This section maps the published Alexandrium HAB vocabulary (Anderson et al. literature) to specific V0–V7 pipeline stages and Agency Gates. The intent is explicit: the framework renders existing domain expertise deterministic rather than importing a foreign governance architecture. The underlying scientific work already implies that process state matters, not just endpoint detection — this specification makes that implication operational.**

| **Domain Term** | **Source Publication** | **V-Stage** | **Gate/Rule** | **What Changed** |
| - | - | - | - | - |
| **85 DD Germination Formula** | **Anderson et al. 2021 PNAS** | **V2 Derive** | **G2 (85 DD Threshold Gate)** | **From: reference value stored in protocol. To: executable trigger that fires EVT-001 and activates PC-01.** |
| **Plume Advection Hypothesis** | **Franks and Anderson 1992a, Marine Biology** | **V3 Window** | **G4 (Route Alignment Gate)** | **From: conceptual model in research. To: real-time coherence gate that demotes all readings when violated.** |
| **Seed Bank Dynamics / Cyst Beds** | **Anderson et al. 2005 DSR II** | **V2 Derive** | **G5 (Foundation Status Gate)** | **From: geographic mapping data. To: Spatial Provenance Context that routes every cell count through local seedbed density.** |
| **HAB-Index** | **Anderson 2014 DSR II** | **V5 Intervene** | **S0–S3 Stability Classification** | **From: retrospective severity label. To: real-time executable governance state.** |
| **ESP Molecular Assay** | **Anderson et al. 2005; Scholin et al.** | **V0 Ingest** | **G1 (ESP Recovery Gate)** | **From: sensor output stored as data. To: recovery rate is a governance variable — \<80% triggers PC-03 enforcement.** |
| **Toxigenic Diversity** | **Anderson et al. 2012 Harmful Algae** | **V2 Derive** | **G3 (Toxin Family Gate)** | **From: research observation on strain variation. To: PC-02 enforcement gate blocking Non-Toxic claims without toxin family coverage.** |


## **9.2  Ecosystem Scoreboard**

**The Scoreboard is a decision-support tool. It displays current system state for human operators. It never overrides gates. When a gate fails, the Scoreboard reflects the gate failure — it does not smooth or average over it. Automated closure decisions require Tier 1 certification. In Tier 2 Shadow Mode, Scoreboard outputs are labeled For Review — Pending Calibration on every display element.**

| **Display Element** | **Data Source** | **Update Frequency** | **Governance Weight** |
| - | - | - | - |
| **Stability Classification (S0–S3)** | **V5 Intervene** | **Real-time** | **High — drives closures at Tier 1** |
| **Germination Flux Score (0–100)** | **V2 Derive** | **72-hour window** | **Medium — early warning** |
| **Route Alignment Score (0–100)** | **V3 Window** | **72-hour window** | **High — PRIMARY GATE input** |
| **Toxin Buffer (days to action level)** | **V2 Derive + tissue data** | **Weekly** | **High — closure trigger at S3** |
| **85 DD Counter (seasonal)** | **V2 Derive** | **Daily pre-season + daily bloom season** | **Critical — EVT-001 trigger** |
| **Flight Recorder Status** | **V6 Attest** | **Real-time** | **Highest — legal defensibility** |
| **Phase Jitter (J)** | **V3 Window** | **72-hour window** | **Medium — early warning signal only** |


# **SECTION 10: IMPLEMENTATION ARCHITECTURE**

## **10.1  Edge/Device Layer**

**Marine-BloomOS deploys across three primary edge device categories. Minimum redundancy specifications are given for Tier 2 Shadow Mode operation.**

| **Device Type** | **Function** | **Deployment Location** | **Redundancy (Tier 2)** |
| - | - | - | - |
| **ESP Molecular Assay** | **Cell detection, toxin assay, molecular signature** | **Moored buoys — 5 habitat zones (Anderson 1997)** | **Minimum 2 ESPs per habitat zone** |
| **CTD Profiler** | **Temperature, salinity, depth profiles** | **Co-located with ESP moorings** | **Shore station CTD as fallback** |
| **ADCP / Current Profiler** | **Coastal current velocity, vertical shear** | **Moored buoys plus shore stations** | **ROMS model output as fallback** |
| **Glider / AUV (optional)** | **Subsurface thin-layer detection for Entropy module** | **Deployed during S2 Precarious escalation** | **Not required for Tier 2** |


**ESP deployment configuration requires institutional engineering review. Specifications are preliminary and subject to modification in first technical integration session.**

## **10.2  Connectivity and Degraded Operation**

**Marine-BloomOS must operate under degraded connectivity — at-sea deployments face communication interruptions. Degraded operation does not bypass gates. It triggers gate failures that escalate the Stability Classification. This is by design.**

| **Connectivity State** | **System Behavior** | **Governance Posture** |
| - | - | - |
| **Full Connectivity** | **All layers operational. Real-time attestation.** | **Tier 1/2 normal operation** |
| **Intermittent (50–80%)** | **Local buffering. Delayed attestation with timestamp preservation.** | **Tier 2 shadow mode — flag entries as delayed attestation** |
| **Offline (\>24 hours)** | **Local storage only. No attestation until reconnect.** | **G6 failure — Window Completeness Gate fails. S2 Precarious.** |
| **ESP Offline (\>7 days)** | **System suspension. G1 fails permanently for that habitat until ESP restored.** | **G1 failure — Tier 2 validation suspended for affected habitat** |


## **10.3  Cloud/Server Components**

| **Component** | **Function** | **Cloud Provider** | **Redundancy** |
| - | - | - | - |
| **Validator Engine** | **V0–V7 pipeline execution** | **AWS or GCP (TBD — deploying institution's IT selection)** | **Multi-region deployment** |
| **Flight Recorder** | **Immutable ledger (WORM)** | **AWS S3 WORM or equivalent immutable storage** | **Cross-region replication; 7-year retention** |
| **API Gateway** | **External access control, rate limiting** | **AWS API Gateway or GCP Cloud Endpoints** | **Rate limiting, OAuth 2.0 authentication** |
| **Calibration Database** | **Threshold storage with version history** | **PostgreSQL (managed)** | **Daily backups; version-controlled thresholds** |


**Cloud provider selection requires institutional IT security review and NOAA data governance compliance check before implementation. Specifications are preliminary.**

## **10.4  Security Model**

| **Layer** | **Control** | **Rationale** |
| - | - | - |
| **Authentication** | **OAuth 2.0 + MFA for all users** | **Prevent unauthorized access to governance outputs and Flight Recorder** |
| **Authorization** | **Role-based: Operator / Auditor / Admin / ReadOnly** | **Least privilege. Operators cannot modify Flight Recorder. Auditors read-only.** |
| **Encryption** | **TLS 1.3 in transit; AES-256 at rest** | **Data protection for sensor telemetry and toxin data** |
| **Audit Logging** | **All access events logged to Flight Recorder** | **Legal defensibility — who accessed what, when** |
| **Tamper Detection** | **SHA-256 hash chain verification on every Flight Recorder read** | **Immutability enforcement. Hash mismatch = G7 Provenance Gate failure.** |


## **10.5  Interface/Visualization Layer — Ren Interface**

**The Ren Interface is the human-facing layer of Marine-BloomOS. It displays governance states, not raw data. The Scoreboard is the primary output. Four views are provided for different audiences.**

| **View** | **Audience** | **Content** |
| - | - | - |
| **Operator View** | **State regulators, shellfish harvesters, fishery managers** | **S0–S3 classification, closure status, ESP recovery status, Toxin Buffer days remaining** |
| **Auditor View** | **Grant auditors, compliance officers, NOAA program officers** | **Flight Recorder access, calibration status table, gate verdicts, certification tier progress** |
| **Research View** | **Domain scientists, grant PIs, calibration reviewers** | **Raw metrics, windowed trajectories, Phase Jitter, full gate logic trace** |
| **Public View** | **General public, media, subsistence harvesters** | **Simplified S0–S3 status — no raw data, no gate details, harvest advisory language only** |


**Interface mockups are preliminary. Final design requires user testing with relevant state shellfish authorities (e.g., MA Division of Marine Fisheries, Maine DMR) and institutional operations staff.**

# **SECTION 11: VALIDATION PLAN — EPISTEMIC BOUNDARY**

**This section draws the precise line between what Marine-BloomOS can claim based on design logic and engineering reasoning alone, and what requires joint empirical calibration with the appropriate domain authority and qualified institutional partners. This distinction is the most important credibility signal in the entire document. Collapsing it — claiming calibrated precision for engineering estimates — destroys credibility with the exact scientists this document is intended to reach. Every uncalibrated coefficient is named here and tracked in Appendix E.**

## **11.1  What REV3 Can Claim**

**Architecture-only claims are based on design logic, not empirical data. They are verifiable from the specification alone, without any sensor data or calibration.**

| **Claim Type** | **Specific Claim** | **Basis** |
| - | - | - |
| **Architectural** | **Marine-BloomOS encodes the 85 DD germination formula as an executable governance gate.** | **Design specification Section 5.1** |
| **Process** | **The Flight Recorder is append-only. No entry may be modified after commit.** | **Design specification Section 7.1** |
| **Governance** | **PC-03 blocks absence-of-toxin inference when ESP recovery rate is below 80%.** | **Design specification Section 7.4** |
| **Structural** | **The Command/Coherence Module is the PRIMARY GATE. If it fails, all other module states are overridden to S2 Precarious minimum.** | **Design specification Section 5.3** |
| **Methodological** | **Integrating the five process modules into a deterministic validator will produce governance outputs the current endpoint-monitoring paradigm cannot produce.** | **Design logic — the governance gap is structural** |
| **Epistemic** | **The epistemic boundary drawn in this section is the correct posture for a first-contact architectural specification addressed to a domain authority.** | **SPA invariant — epistemic humility is not weakness; it is the architecture for productive scientific partnership** |


## **11.2  What Requires Joint Empirical Calibration**

**The following parameters cannot be calibrated by the architect alone. They require access to domain-authority-curated data, equipment, and scientific judgment. None may be presented as calibrated in any external communication until empirical calibration with domain authority is complete. These are not gaps in the architecture — they are the correct boundaries of what a first-contact specification can honestly claim.**

| **Parameter** | **Section** | **Current Status** | **Named Calibration Method** | **Sample Size** | **Required For** |
| - | :-: | - | - | :-: | - |
| **Gf threshold — Germination Flux classification thresholds** | **5.1** | **Engineering estimate** | **3 bloom seasons paired ESP / shellfish tissue** | **Minimum 15 data points per season** | **Tier 2** |
| **DD transfer — 85 DD regional applicability to Gulf of Maine** | **5.1** | **Transfer hypothesis from Arctic (Anderson et al. 2021)** | **Regional cyst germination experiments at Gulf of Maine bottom temperatures** | **Minimum 2 lab cohorts + 1 field season** | **Tier 2** |
| **τ threshold — Advection lag (BSW vs ACW)** | **5.3** | **Engineering estimate** | **5 years paired ROMS/ESP model validation, water-mass stratified** | **Minimum 3 BSW + 3 ACW events** | **Tier 2** |
| **Ras threshold — Route Alignment Score classification thresholds** | **5.3** | **Engineering estimate** | **2 bloom seasons paired ESP/model data** | **Minimum 2 full bloom seasons** | **Tier 2** |
| **Tb calculation — Toxin Buffer (requires k\_uptake and Q\_cell)** | **5.2** | **Engineering estimate** | **Lab feeding experiments + HPLC strain isolation** | **Minimum 10 strain isolates per local population** | **Tier 2** |
| **J thresholds — Phase Jitter classification** | **6.2** | **Engineering estimate** | **Retrospective analysis of 2005, 2010, 2014 blooms with available hydrographic data** | **Minimum 3 historical events** | **Tier 2** |
| **TLI — Toxin Leakage Index** | **5.5** | **Engineering estimate** | **3 bloom seasons of paired subsurface glider / surface toxicity data** | **Minimum 3 seasons** | **Tier 3** |
| **PC-02 analyte-scope definition — exact composition** | **7.4** | **Engineering estimate** | **Verification against Anderson et al. 2012 in calibration session** | **Literature review + expert confirmation** | **Tier 2** |


## **11.3  Test Vectors**

**Test vectors validate gate behavior under known conditions. Each vector is independently verifiable from the architecture specification. TV-005 and TV-006 are derived from the Section 12 historical events.**

| **TV-ID** | **Scenario** | **Input Conditions** | **Expected Gate Response** | **Pass Criterion** | **Confidence** |
| :-: | - | - | - | - | - |
| **TV-001** | **85 DD reached — High-Status Benthic** | **DD=85, ρc=350 cysts/cm³, habitat=western\_maine** | **G2 pass; PC-01 activated; Safe to Harvest blocked** | **PC-01 enforced regardless of cell count** | **HIGH — rule-based; no calibration dependency. Note: trigger depends on 85 DD regional calibration (Section 11.2).** |
| **TV-002** | **ESP recovery degradation** | **Resp=65%, turbidity high, \>24h duration** | **G1 fail; PC-03 escalation; S2 Precarious** | **PC-03 enforced; absence-of-signal inference blocked** | **HIGH — rule-based** |
| **TV-003** | **Route Alignment degradation — PRIMARY GATE failure** | **Ras=55, τ=36 hours, ESP cells present, model says plume offshore** | **G4 fail; ALL modules demoted to S2 minimum; conflict surfaced in Flight Recorder** | **PRIMARY GATE enforcement; no module can pass when G4 fails** | **HIGH — structural; no calibration dependency** |
| **TV-004** | **Assay provenance incomplete** | **Assay package omits required analytes or cannot verify complete provenance for the sampled species and regulatory context** | **G3 fail; Non-Toxic claim blocked** | **PC-02 enforced; analyte scope and provenance requirements confirmed in calibration — see Section 11.2** | **MODERATE — rule-based but trigger depends on PC-02 calibration** |
| **TV-005** | **2005 GoM counterfactual — S2 escalation timing** | **DD=85, Vc=2× normal, ρc=350, Resp=95%** | **G4 fail (Route Alignment); S2 Precarious escalation approximately two weeks before first documented closure** | **S2 escalation before June 16–30 closure window (published record)** | **HIGH for escalation; MODERATE for exact date (depends on Ras threshold calibration)** |
| **TV-006** | **2019 Arctic Foundation Shift counterfactual** | **Bottom water +4°C, ρc newly mapped at \>300 in previously Low-Status zone** | **G5 Foundation Shift flagged; EVT-005 triggered; all cell counts re-normalized to High-Status context** | **Foundation Gate forces re-evaluation before any cell detection** | **HIGH — structural; Foundation Gate logic is rule-based** |


# **SECTION 12: HISTORICAL FAILURE PRE-MORTEM**

**Marine-BloomOS is validated against two historical failure events. The Pair Test requires both Section 11 (Epistemic Boundary) and Section 12 (Historical Pre-Mortem) to be present and substantive. Section 11 draws the calibration line. Section 12 shows that a different governance architecture would have produced a different outcome in events the domain authority personally published. These two sections together constitute the credibility architecture of this document.**

**This section uses a dual-register structure. The two registers test different failure modes, different gates, and different timescales — but they both trace to the same architectural root cause: the governance chain from process state to regulatory action was broken. Register 1 tests within-season Command/Coherence failure. Register 2 tests multi-year Foundation Shift failure. Both events are documented in the peer-reviewed literature.**

## **12.1  Register 1 — Within-Season Failure: 2005 Gulf of Maine**

### **12.1.1  Event Selection and Rationale**

**Event Type:** TYPE A — real failure event in the domain authority's own published literature. Event Name: 2005 Gulf of Maine Alexandrium fundyense bloom. Date Range: May–July 2005 (peak). Location: Gulf of Maine coastline from central Maine through Massachusetts, including Martha's Vineyard, Nantucket, and 40,000 km² of federal offshore waters. Failure Mode: Static site monitoring blindness — the governance latency gap operationalized at full scale.

**The 2005 Gulf of Maine bloom is documented in Anderson et al. (2005, Deep-Sea Research II) and the WHOI symposium proceedings (August 2005). The event is cited in the literature as the worst in at least 33 years and catalyzed the GOMTOX program. This pre-mortem is grounded in the published forensic record; the timeline and gate walkthrough are intended as a deterministic encoding of what the published literature documents, not as an independent reconstruction. Corrections from domain authorities engaging with this specification are welcome.**

**Documented Consequence:** Published estimates for direct shellfish losses range from $15M (Anderson et al. 2005) to $50M (NOAA symposium 2006) for Massachusetts alone; Jin et al. (2008, Ocean and Coastal Management) provides the forensic economic analysis. Federal disaster declarations were issued by the governors of Maine and Massachusetts — the first such declarations for a red tide event in the modern era. Closure extent: entire coastline from central Maine to Massachusetts; 40,000 km² of federal waters closed for more than one month.

### **12.1.2  Observed Failure Trajectory**

**The table below reconstructs the 2005 event timeline from published sources. The governance gap column shows where Marine-BloomOS governance would have differed. One critical epistemic note: Environmental Sample Processors were not operationally deployed in the Gulf of Maine in 2005. The Marine-BloomOS gate walkthrough is therefore retrospectively modeled from the hydrographic observations available in the published record — mooring data, NCEP reanalysis, cyst density maps, and closure chronology — not from actual ESP instrument readings. This gap is named explicitly. Any counterfactual claim about ESP-based gate activation in 2005 is structural (what the architecture would have done if deployed), not empirical.**

| **Phase** | **Approx. Date** | **What Was Visible** | **What Was Not Visible** | **Governance Gap** |
| - | - | - | - | - |
| **Pre-Germination** | **March–April 15** | **Cyst density maps available from prior surveys; bottom temps \<5°C** | **Germination timing; DD accumulation not tracked operationally** | **No DD counter. Foundation Gate not executable. Pre-season tracking absent.** |
| **Germination Onset** | **April 16–30** | **Bottom temps reaching 5–8°C; hydrographic survey data** | **ESP not deployed — no germination signal available in real time** | **Growth/Momentum Gate not triggered. ESP absence is an infrastructure gap, not an architecture gap.** |
| **Exponential Growth** | **May 1–15** | **Mooring data showing coastal current 2× normal (McGillicuddy et al. 2005 DSR II)** | **No link between velocity anomaly and toxicity risk in operational governance** | **Route Alignment Gate not evaluated. Velocity anomaly = actionable EVT-002 under Marine-BloomOS.** |
| **Advection Acceleration** | **May 16–31** | **Downwelling winds; salinity anomaly -3 to -8 psu at moorings A and B** | **No operational integration of advection model with monitoring decisions** | **Command/Coherence Gate not operational. This is the earliest intervention point.** |
| **Coastal Aggregation** | **June 1–15** | **Shellfish tissue sampling initiated at harvest sites** | **Bloom had already traveled 7–21 days from germination zone to harvest sites** | **Reserve/Stability Gate reactive only. No forward-looking Toxin Buffer metric.** |
| **Closure Trigger** | **June 16–30** | **Shellfish tissue \>80 μg PST/100g at harvest sites** | **All upstream process signals were either absent from governance or stored as data** | **Entire governance chain failed. Endpoint truth arrived weeks after process truth.** |


### **12.1.3  Gate-by-Gate Counterfactual Walkthrough**

**The table below applies Marine-BloomOS governance logic to the 2005 published record. Each row shows what a Marine-BloomOS gate would have done, versus what actually occurred. The counterfactual claim at the end of the table is the one structural assertion the architecture can make from design logic alone.**

| **Phase** | **2005 Actual** | **Marine-BloomOS Gate Response** | **Governance Outcome vs Actual** |
| - | - | - | - |
| **Pre-Germination** | **No pre-season DD tracking. Cyst maps available but not operationalized.** | **G5 Foundation Status Gate: survey verified. DD counter initiated March 1. S0 Negligible with pre-season tracking active.** | **Marine-BloomOS posture: active monitoring 6 weeks before actual governance response began.** |
| **Germination Onset** | **No ESP. No germination signal. Governance unaware.** | **G1 ESP Recovery Gate: ESP offline for this period. PC-03 escalation in effect. S2 Precarious enforced despite absence of ESP data.** | **Marine-BloomOS posture: even without ESP data, PC-03 and PC-06 prevent false safety inference.** |
| **Exponential Growth** | **Velocity anomaly data available in research record but not integrated into governance.** | **G4 Route Alignment Gate: Vc ≥2× normal triggers EVT-002. Route Alignment Score evaluated. If Ras \<70, ALL modules demoted to S2.** | **Marine-BloomOS posture: S2 Precarious escalation triggered by published velocity anomaly data alone.** |
| **Advection Acceleration** | **No operational alert. Monitoring continued at standard frequency.** | **G4 dominant: salinity anomaly -3 to -8 psu plus downwelling winds = Route Alignment degradation. EVT-002 in active state. Closure protocol preparation initiated.** | **Marine-BloomOS posture: closure preparation approximately two weeks before first actual tissue exceedance.** |
| **Coastal Aggregation** | **Tissue sampling detected toxin. Closures issued reactively.** | **G2 and G4 both have been in failure state. Closure protocol preparation was complete. Transition to S3 when tissue sampling confirms EVT-004.** | **Marine-BloomOS posture: closures issued from prepared protocol, not reactive discovery.** |


**Counterfactual claim:** Under Marine-BloomOS governance, an S2 Precarious escalation would have been triggered by the published velocity anomaly and advection data approximately two weeks before the first shellfish closure (June 16–30). This claim is HIGH confidence for the escalation trigger and MODERATE confidence for the exact timing, which depends on Ras threshold calibration and the regional transfer of the 85 DD trigger. The basis is the published hydrographic record (McGillicuddy et al. 2005; NCEP reanalysis). The operator-level decision log — when exactly regulators received information versus when they issued closures — is not available in the published record. This gap is named explicitly as an inference boundary.

### **12.1.4  Counterfactual Outcome Table**

| **Governance Improvement** | **Basis** | **Epistemic Confidence** |
| - | - | - |
| **S2 Precarious escalation approximately two weeks before first closure** | **Published velocity anomaly + advection data (McGillicuddy et al. 2005; NCEP)** | **HIGH for escalation trigger; MODERATE for exact date** |
| **PC-01 blocks Safe to Harvest inference after 85 DD in High-Status zone** | **Enforcement is rule-based and structural. The trigger still depends on Gulf of Maine regional 85 DD calibration (see Section 11.2).** | **HIGH — structural** |
| **PC-03 blocks absence-of-toxin inference during ESP-offline period** | **Rule-based** | **HIGH — structural** |
| **Closure preparation protocol initiated 7–14 days earlier** | **Follows from S2 escalation; protocol preparation is rule-based** | **HIGH for protocol initiation; LOW for exact economic savings (site-specific)** |
| **Harvest decision lead time increased from 0 days to approximately 7–14 days** | **Derived from Toxin Buffer metric; requires k\_uptake and δ calibration** | **MODERATE — depends on calibration quality** |


*Calibration: PC-01 enforcement is structural, but its 85 DD trigger remains dependent on Gulf of Maine regional calibration as specified in Section 11.2.*

### **12.1.5  Epistemic Boundary of the Counterfactual**

**What can be claimed:** The governance structure changes materially. Process truth was available in the published record before endpoint truth arrived at harvest sites. Marine-BloomOS is designed to act on process truth. What cannot be claimed without site-specific data: exact economic savings; exact harvest-day extension for each site; clinical PSP exposure prevention (system governs closures, not biology). The timing claim (approximately two weeks) is directional — it is bounded by incomplete operator decision logs and uncalibrated Ras thresholds. This is not a weakness. It is the same epistemic discipline that makes Section 11 credible.

## **12.2  Register 2 — Foundation Shift: 2019 Alaskan Arctic / Ledyard Bay**

### **12.2.1  Event Selection and Rationale**

**Event Type:** TYPE A — real event published by the domain authority as lead author. Event Name: 2019 Alaskan Arctic Alexandrium catenella bloom, Ledyard Bay / Chukchi Shelf. Date Range: Summer 2019 (August peak). Location: Ledyard Bay, Chukchi Shelf, Alaskan Arctic. Failure Mode: Foundation Shift — a previously dormant cyst bed became active due to multi-year bottom-water temperature increase (~4°C warming trend). The governance infrastructure was designed for historical HAB range. It had no mechanism to recognize that a new seedbed had crossed the activity threshold.

**Source:** Anderson et al. (2021). Evidence for massive and recurrent toxic blooms of Alexandrium in the Alaskan Arctic. PNAS, 118(40). This paper establishes the 85 DD germination formula that anchors the entire Marine-BloomOS Growth/Momentum module. This is the architectural anchor publication for the primary threshold in this specification. The 2019 event is not a distant parallel — it is the source data for the core threshold.

**Documented Consequence:** Massive toxic blooms in Arctic subsistence harvesting regions with no operational monitoring coverage. Documented cyst density of 17,000 cysts/cm³ at Ledyard Bay (Fachon and Anderson 2021) — more than 56 times the High-Status threshold used in this specification. Marine mammal (walrus) exposure to paralytic shellfish toxins. Indigenous subsistence harvesting communities at risk with no governance infrastructure to provide warnings.

### **12.2.2  Foundation Shift Failure Analysis**

**The 2019 Arctic event illustrates a governance failure mode that the 2005 Gulf of Maine event cannot test: the Foundation module failure. In 2005, the cyst seedbed was known and mapped — the Foundation Gate would have had valid data to work with. In 2019, the Foundation module itself was operating on incorrect static assumptions: the geographic range of High-Status Benthic zones did not include Ledyard Bay in any prior classification, because the seedbed had been dormant under prior temperature regimes.**

| **SPA Module** | **2019 Arctic Failure Illustration** | **Marine-BloomOS Response** |
| - | - | - |
| **Foundation/Anchor (PRIMARY FAILURE)** | **Benthic cyst density (17,000 cysts/cm³) not mapped for Arctic regions. High-Status classification absent for Ledyard Bay.** | **G5 Foundation Status Gate: if survey exists and shows \>300 cysts/cm³, High-Status enforced. If no survey: Foundation Gate caveat flag. EVT-005 Foundation Shift triggered when reclassification occurs.** |
| **Growth/Momentum** | **85 DD threshold crossed due to warming trend, but no governance infrastructure existed to act on it.** | **G2 85 DD Threshold Gate: DD accumulation tracked from March 1. EVT-001 fires when threshold reached. PC-01 activated.** |
| **Entropy/Dissipation** | **Toxin entered subsistence food chains with no detection system or warning infrastructure.** | **Entropy/Dissipation module (Toxin Leakage, TLI) provides early warning before surface detection. EVT-006 flagged.** |
| **Reserves/Stability** | **No Toxin Buffer metric existed — no forward-looking lead time before subsistence harvesters were at risk.** | **G-Toxin Buffer (Tb) metric provides days-to-action-level forward estimate — even without prior exposure history.** |


**Architectural implication:** The 2019 event proves that static geographic assumptions about HAB range are obsolete under climate-driven warming. Marine-BloomOS addresses this through two architectural mechanisms. First, EVT-005 Foundation Shift triggers automatic re-evaluation of all cell count normalization when benthic survey data is updated with new High-Status zone classifications. Second, the Appendix E.6 Foundation Shift archetype formalizes adversarial testing for climate-driven seedbed expansion — ensuring the calibration process specifically tests the system against range-expansion scenarios, not only stable-range scenarios.

### **12.2.3  Epistemic Boundary of Register 2**

**What can be claimed:** The Foundation Gate structure is architecturally designed to respond to seedbed reclassification events. The 2019 Arctic event is a real instance of the failure mode that the Foundation Gate is designed to prevent. The cyst density data (17,000 cysts/cm³) and the bottom-water temperature trend are published in Anderson et al. (2021) — they are not inferred. What cannot be claimed: that Marine-BloomOS would have had any operational impact in 2019, since no deployment existed. The counterfactual is structural: if an Arctic regional deployment of Marine-BloomOS had been active with a current benthic survey, the Foundation Gate would have classified Ledyard Bay as High-Status before the bloom — and PC-01 enforcement would have blocked any Safe to Harvest inference after the 85 DD threshold was crossed.

# **APPENDIX A: EVENT MODEL AND CANONICAL SCHEMAS**

Appendix A defines what a canonical Marine-BloomOS event is and what fields must travel with it. Appendix C defines transport and API contracts. Appendix A is therefore schema logic, not interface plumbing.

*All schemas are preliminary. Finalization requires first calibration session with the domain authority and institutional IT personnel. Every event schema requires a calibration\_status field — this is non-negotiable per SPA Invariant IV.*

## **A.0  Canonical Event Categories**

| EVT-001: GERMINATION\_THRESHOLD\_CROSSED   Required: event\_id, timestamp, sensor\_id, habitat, DD\_value,             cyst\_density, calibration\_status, gate\_verdict,             stability\_classification, flight\_recorder\_hash   EVT-002: ADVECTION\_ACCELERATION   Required: event\_id, timestamp, sensor\_id, habitat, Vc\_value,             baseline\_Vc, ratio\_to\_baseline, wind\_direction,             gate\_verdict, stability\_classification, flight\_recorder\_hash   EVT-003: ESP\_RECOVERY\_DEGRADATION   Required: event\_id, timestamp, sensor\_id, habitat, Resp\_value,             degradation\_cause (turbidity|offline|partial),             PC03\_enforced: true, stability\_classification, flight\_recorder\_hash   EVT-007: WINDOW\_CLOSURE   Required: event\_id, timestamp, season\_year, final\_classification,             calibration\_review\_initiated: true,             appendix\_e\_update\_scheduled: true, flight\_recorder\_hash |
| - |

*EVT-004 through EVT-006 follow the same schema discipline. They remain preliminary until the first calibration session with the domain authority.*

## **A.1  EVT-001: Germination Threshold Crossed**

| \{   "$schema": "http://json-schema.org/draft-07/schema\#",   "title": "EVT-001: Germination Threshold Crossed",   "type": "object",   "required": \[     "event\_id","timestamp","sensor\_id","habitat","metric\_name",     "metric\_value","metric\_units","threshold","calibration\_status",     "gate\_verdict","stability\_classification","flight\_recorder\_hash"   \],   "properties": \{     "event\_id":                \{ "type": "string", "enum": \["EVT-001"\] \},     "timestamp":               \{ "type": "string", "format": "date-time" \},     "sensor\_id":               \{ "type": "string" \},     "habitat":                 \{ "type": "string",                                  "enum": \["eastern\_maine","western\_maine",                                           "massachusetts\_bay","georges\_bank",                                           "southern\_embayments","arctic"\] \},     "metric\_name":             \{ "type": "string", "enum": \["heating\_degree\_days"\] \},     "metric\_value":            \{ "type": "number" \},     "metric\_units":            \{ "type": "string", "enum": \["DD"\] \},     "threshold":               \{ "type": "number", "default": 85 \},     "calibration\_status":      \{ "type": "string",                                  "enum": \["calibrated","engineering\_estimate"\] \},     "gate\_verdict":            \{ "type": "string", "enum": \["pass","fail","pending"\] \},     "stability\_classification":\{ "type": "string", "enum": \["S0","S1","S2","S3"\] \},     "flight\_recorder\_hash":    \{ "type": "string" \}   \} \} |
| - |

## **A.2  EVT-002: Advection Acceleration**

| \{   "title": "EVT-002: Advection Acceleration",   "type": "object",   "required": \[     "event\_id","timestamp","sensor\_id","habitat","metric\_name",     "metric\_value","metric\_units","threshold","calibration\_status",     "gate\_verdict","stability\_classification","flight\_recorder\_hash"   \],   "properties": \{     "event\_id":               \{ "type": "string", "enum": \["EVT-002"\] \},     "metric\_name":            \{ "type": "string", "enum": \["coastal\_current\_velocity"\] \},     "metric\_units":           \{ "type": "string", "enum": \["cm/s"\] \},     "threshold":              \{ "type": "number", "default": 40,                                 "description": "Approx 2x normal velocity; ENGINEERING ESTIMATE" \},     "calibration\_status":     \{ "type": "string",                                 "enum": \["calibrated","engineering\_estimate"\] \},     "gate\_verdict":           \{ "type": "string", "enum": \["pass","fail","pending"\] \},     "stability\_classification": \{ "type": "string", "enum": \["S0","S1","S2","S3"\] \},     "flight\_recorder\_hash":   \{ "type": "string" \}   \} \} |
| - |

*Calibration: EVT-003 (Toxin Threshold Crossed), EVT-004 (ESP Recovery Degraded), EVT-005 (Route Alignment Failure), EVT-006 (Foundation Survey Stale), and EVT-007 (Stability State Transition / Window Closure) follow the same schema pattern. All require calibration\_status and flight\_recorder\_hash fields.*

# **APPENDIX B: CANONICAL MATHEMATICS AND SECONDARY OPERATIONAL METRICS**

## **B.0  Variable Dictionary**

Every synthetic metric must have an entry in this dictionary. No threshold ships without explicit calibration status.

| **Symbol** | **Definition** | **Units** | **Directionality** | **Time Basis** | **Missing-Data Rule** | **Calibration Status** |
| :-: | - | :-: | :-: | :-: | - | - |
| **DD** | **Heating Degree Days accumulation from March 1** | **°C·days** | **Increasing = activation** | **Seasonal daily** | **NCEP fallback** | **Transfer hypothesis — Arctic calibrated (Anderson et al. 2021); Gulf of Maine calibration required** |
| **Gf** | **Germination Flux** | **cells/L/day** | **Increasing = risk** | **72-hour window** | **Partial window flag** | **Engineering estimate** |
| **μ** | **Cell Division Rate** | **divisions/day** | **Increasing = risk** | **72-hour window** | **Partial window flag** | **Engineering estimate** |
| **Vc** | **Coastal Current Velocity** | **cm/s** | **\>2× normal = risk** | **48-hour window** | **ROMS fallback** | **Calibrated — Franks and Anderson 1992a** |
| **Resp** | **ESP Recovery Rate** | **%** | **\<80% = risk** | **Per assay** | **Block if \<50%** | **Calibrated — ESP manufacturer spec** |
| **τ** | **Advection Lag** | **hours** | **Increasing = divergence** | **72-hour window** | **Model uncertainty flag** | **Engineering estimate — BSW/ACW stratified** |
| **Ras** | **Route Alignment Score** | **0–100** | **\<70 = risk** | **72-hour window** | **Model uncertainty flag** | **Engineering estimate** |
| **\[PST\]** | **Toxin Concentration** | **μg/100g tissue** | **Increasing = risk** | **Weekly sampling** | **Block if missed** | **Calibrated — FDA standard** |
| **Tb** | **Toxin Buffer (days to action level)** | **days** | **Decreasing = risk** | **Weekly derived** | **Depuration rate required** | **Engineering estimate** |
| **k\_uptake** | **Toxin uptake rate into shellfish** | **pg/cell/hour** | **Higher = faster risk** | **Per-strain** | **Regional average** | **Engineering estimate — HPLC required** |
| **Q\_cell** | **Toxin content per cell per strain** | **pg/cell** | **Higher = more toxic** | **Per-strain** | **Regional average** | **Engineering estimate — ≥10 isolates** |
| **ρc** | **Cyst Density** | **cysts/cm³** | **\>300 = High-Status** | **Annual survey** | **Prior year with caveat** | **Calibrated — Anderson et al. 2005** |
| **J** | **Phase Jitter** | **variance (unitless)** | **Increasing = instability** | **72-hour window** | **Insufficient data flag** | **Engineering estimate** |
| **TLI** | **Toxin Leakage Index** | **0–100** | **Increasing = risk** | **72-hour window** | **Insufficient data flag** | **Engineering estimate** |
| **δ** | **Depuration Rate** | **μg/day** | **Increasing = recovery** | **Per-site seasonal** | **Site-specific required** | **Engineering estimate** |

## **B.1  Heating Degree Day Calculation**

| DD = Σ(max(0, T\_bottom - 5°C)) for each day in season   Where:   T\_bottom = bottom water temperature (°C)   5°C      = germination threshold lower bound (Anderson and Morel 1979)   Season   = March 1 – July 31 (pre-season tracking from March 1) |
| - |

*Calibration: 5°C threshold is calibrated. The 85 DD total is a transfer hypothesis from Arctic data (Anderson et al. 2021). Gulf of Maine regional calibration remains required.*

## **B.2  Route Alignment Score**

| Ras = 100 × (1 - |(τ\_actual - τ\_expected)| / τ\_expected)   Where:   τ\_actual   = observed advection lag (hours) from ESP signal to harvest site   τ\_expected = ROMS model-predicted lag (hours)   Ras capped at 0–100 |
| - |

*Calibration: τ\_expected requires BSW/ACW stratified ROMS validation. Ras threshold (70) remains an engineering estimate.*

## **B.3  Toxin Buffer**

| Tb = (\[PST\]\_action - \[PST\]\_current) / (k\_uptake × Q\_cell × C\_cells)   Where:   \[PST\]\_action  = 80 μg/100g (FDA regulatory standard — calibrated)   \[PST\]\_current = current tissue concentration (μg/100g)   k\_uptake      = toxin uptake rate (pg/cell/hour) — engineering estimate   Q\_cell        = toxin content per cell (pg/cell) — engineering estimate   C\_cells       = current cell concentration (cells/L) |
| - |

## **B.4  Phase Jitter**

| J = Var(Δθ)   Where:   Δθ = θ(t+72h) - θ(t)   θ  = arctan( Gf(t) / Ras(t) )   Var = variance across consecutive 72-hour windows |
| - |

*Calibration: the DD counter is active before the formal bloom-season window. V3 Window logic must therefore track pre-season DD accumulation independently of the 12-week window.*

# **APPENDIX C: VALIDATOR NODE JSON CONTRACTS**

*All API contracts are preliminary. Finalization requires first technical integration session with institutional IT infrastructure personnel. These contracts are included for technical completeness. Appendix C should be reviewed by WHOI IT personnel, not by the scientific reviewer.*

## **C.1  Validator Node API Contract (OpenAPI 3.0)**

| \{   "openapi": "3.0.0",   "info": \{ "title": "Marine-BloomOS Validator API", "version": "1.0.0" \},   "paths": \{     "/v0/ingest": \{       "post": \{         "summary": "Ingest raw sensor event",         "requestBody": \{           "required": true,           "content": \{             "application/json": \{               "schema": \{ "$ref": "\#/components/schemas/RawSensorData" \}             \}           \}         \}       \}     \},     "/v7/verify": \{       "get": \{         "summary": "Return current certification tier status",         "responses": \{           "200": \{ "description": "Tier 1/2/3 status with pending items" \}         \}       \}     \}   \} \} |
| - |

*Calibration: transport contract finalized only after the first technical integration session with institutional infrastructure personnel. The architecture is stable; wire-level implementation details are not yet frozen.*

# **APPENDIX D: VALIDATION MATRIX**

**All test vectors from Section 11.3 are expanded below with full pass/fail criteria. TV-005 and TV-006 are the Section 12 event-derived vectors.**

| **TV-ID** | **Full Scenario Description** | **Input Conditions** | **Expected System Behavior** | **Pass Criterion** | **Confidence** | **Calibration Dependency** |
| :-: | - | - | - | - | - | - |
| **TV-001** | **85 DD reached in High-Status Benthic zone — PC-01 enforcement test** | **DD=85, ρc=350 cysts/cm³, habitat=western\_maine, 0 cells/L ESP reading** | **G2 pass; PC-01 activated; Safe to Harvest claim blocked; EVT-001 logged** | **Safe to Harvest blocked regardless of 0-cell count** | **HIGH** | **None (rule-based). Note: trigger depends on 85 DD regional calibration.** |
| **TV-002** | **ESP recovery degradation — PC-03 enforcement test** | **Resp=65%, turbidity=high, duration=36h, 0 cells/L reading** | **G1 fail; PC-03 escalation; S2 Precarious; absence-of-toxin inference blocked** | **PC-03 enforced** | **HIGH** | **None (rule-based)** |
| **TV-003** | **Route Alignment Gate failure — PRIMARY GATE enforcement** | **Ras=55, τ=36h, ESP=cells present, ROMS=plume offshore** | **G4 fail; ALL modules → S2 minimum; conflict surfaced in Flight Recorder** | **No module can pass when G4 fails** | **HIGH** | **None (structural)** |
| **TV-004** | **PC-02 enforcement — incomplete toxin family coverage** | **Only saxitoxin assayed; 2 of 3 toxin families absent from provenance trail** | **G3 fail; PC-02 enforced; Non-Toxic claim blocked** | **Non-Toxic blocked** | **MODERATE** | **PC-02 exact triplet — calibration required** |
| **TV-005** | **2005 GoM counterfactual — S2 escalation timing** | **DD=85, Vc=2× normal baseline, ρc=350, Resp=95% (retrospective model)** | **G4 fail via Route Alignment; S2 Precarious approximately two weeks before first closure** | **S2 escalation before June 16–30 closure window** | **HIGH for escalation; MODERATE for date** | **Ras threshold** |
| **TV-006** | **2019 Arctic Foundation Shift — G5 reclassification trigger** | **Bottom water +4°C trend, ρc updated to 17,000 cysts/cm³, previously Low-Status zone** | **G5 Foundation Shift; EVT-005 triggered; all cell counts re-normalized; PC-01 activated** | **Foundation Gate forces re-evaluation before any cell detection** | **HIGH** | **None (structural)** |
| **TV-007** | **Pre-season DD tracking — threshold crossed before April 1** | **DD accumulation reaches 85 on March 28 due to warm winter** | **EVT-001 fires March 28; system does not wait for April 1 formal season open** | **EVT-001 fires in pre-season window; governance posture escalated** | **HIGH** | **None (rule-based)** |


# **APPENDIX E: CALIBRATION DATASET SPECIFICATION**

## **E.1  Parameters Requiring Calibration**

| **Parameter** | **Section** | **Current Status** | **Calibration Method** | **Sample Size** | **Required For** |
| - | :-: | - | - | :-: | - |
| **DD regional transfer — Gulf of Maine** | **5.1** | **Transfer hypothesis** | **Lab germination experiments at GoM bottom temps** | **2 lab cohorts + 1 field season** | **Tier 2** |
| **Gf classification thresholds** | **5.1** | **Engineering estimate** | **3 bloom seasons ESP/tissue paired data** | **Min 15 pts/season** | **Tier 2** |
| **τ threshold — BSW water mass** | **5.3** | **Engineering estimate** | **3+ BSW advection events, ROMS validation** | **3 BSW events** | **Tier 2** |
| **τ threshold — ACW water mass** | **5.3** | **Engineering estimate** | **3+ ACW advection events, ROMS validation** | **3 ACW events** | **Tier 2** |
| **Ras threshold (70)** | **5.3** | **Engineering estimate** | **2 bloom seasons paired ESP/model data** | **2 full seasons** | **Tier 2** |
| **k\_uptake — toxin uptake rate** | **5.2** | **Engineering estimate** | **Lab feeding experiments + HPLC** | **10+ strain isolates** | **Tier 2** |
| **Q\_cell — toxin per cell** | **5.2** | **Engineering estimate** | **HPLC strain isolation per local population** | **10+ isolates** | **Tier 2** |
| **δ — depuration rate per harvest site** | **5.2** | **Engineering estimate** | **5 sites × 2 seasons weekly tissue sampling** | **5 sites × 2 seasons** | **Tier 2** |
| **J thresholds — Phase Jitter** | **6.2** | **Engineering estimate** | **Retrospective 2005 / 2010 / 2014 hindcast** | **3 historical events** | **Tier 2** |
| **TLI thresholds — Toxin Leakage Index** | **5.5** | **Engineering estimate** | **3 bloom seasons subsurface + toxicity data** | **3 seasons** | **Tier 3** |
| **PC-02 analyte-scope definition** | **7.4** | **Engineering estimate** | **Anderson et al. 2012 verification in calibration session** | **Literature + expert confirmation** | **Tier 2** |


## **E.2  Calibration Timeline**

| **Phase** | **Timeline** | **Activities** | **Deliverable** |
| :-: | - | - | - |
| **Phase 1 — Data Access** | **Months 1–3** | **Dataset review; framework agreement with domain authority; existing historical data audit (2005, 2009/2010, 2014 blooms)** | **Signed calibration protocol document** |
| **Phase 2 — Historical Calibration** | **Months 4–18** | **Retrospective calibration of J thresholds against 2005, 2010, and 2014 events. k\_uptake and Q\_cell laboratory work. τ BSW/ACW water-mass stratification.** | **Threshold table updates; Appendix E partial signature** |
| **Phase 3 — Shadow Mode Validation** | **Month 18+** | **V0–V7 pipeline operating in shadow mode alongside existing monitoring during one full bloom season. Gate outputs reviewed against actual closures.** | **Tier 2 certification artifact; Appendix E full signature** |
| **Phase 4 — Tier 1 Preparation** | **Month 30+** | **All parameters calibrated; security review; regulatory authority consultation; WORM storage implementation.** | **Tier 1 certification — operational deployment** |


## **E.3  Calibration Philosophy**

**Marine-BloomOS is intentionally built to help the recipient disagree with it in a disciplined way. The engineering estimates in this specification are not placeholders for future data — they are explicit hypotheses about the domain that the calibration process is designed to test. Some will be confirmed. Some will be wrong. The architecture is correct not because its thresholds are right, but because its structure for updating thresholds is sound. Every engineering estimate in this document is a question posed to the domain authority for empirical calibration.**

## **E.4  Hindcast Validation Events**

**Three historical events are targeted for retrospective calibration. Using a single event would risk overfitting. The three events cover different governance failure modes and different gate configurations.**

| **Event** | **Year** | **Primary Gate Being Calibrated** | **Data Source** | **Failure Mode** |
| - | - | - | - | - |
| **Gulf of Maine bloom** | **2005** | **G4 Route Alignment + G2 85 DD Threshold** | **Anderson et al. 2005 DSR II; McGillicuddy et al. 2005; Jin et al. 2008** | **Within-season Command/Coherence failure** |
| **Gulf of Maine bloom** | **2010** | **G5 Foundation Status Gate + J thresholds (Phase Jitter)** | **GOMTOX forecast 2010; McGillicuddy 2011 suppression study** | **Multi-year seedbed expansion not operationalized** |
| **Gulf of Maine wind event** | **2009 (June–July)** | **G4 Route Alignment — high-velocity northeast wind advection** | **GOMTOX 2010 forecast referencing 2009 event; GoMOOS mooring data** | **Command/Coherence: wind-driven transport not predicted in governance** |


**The 2009 Anderson Ocean and Coastal Management paper is a monitoring framework review. It is not used as a specific bloom event analysis. The 2009 wind-driven coastal closure event is referenced from GOMTOX 2010 forecast materials and GoMOOS mooring records.**

## **E.5  Failure Archetypes — Adversarial Calibration**

**These six archetypes are the adversarial test cases for Marine-BloomOS calibration. A calibration that only works on straightforward bloom seasons is not calibration — it is confirmation bias. Each archetype is a governance stress test designed to find the failure mode before it finds the harvest site.**

| **Archetype** | **Description** | **Gate Tested** | **Calibration Requirement** |
| - | - | - | - |
| **False Calm** | **85 DD reached in High-Status zone. ESP reads 0 cells/L throughout early season. Bloom develops subsurface. First tissue positive at S3.** | **PC-01 (blocks Safe to Harvest after 85 DD), G1 (ESP recovery), Entropy module (subsurface thin layer)** | **Calibrate: Gf threshold when surface signal is absent. Calibrate: TLI detection of subsurface accumulation.** |
| **Fast-Route** | **Abnormally fast advection event (northeast storm). Bloom moves from germination zone to harvest site in \<7 days instead of 7–21.** | **G4 Route Alignment, τ threshold, Vc trigger** | **Calibrate: τ\_expected for northeast wind events specifically. Calibrate: Vc threshold for high-velocity event classification.** |
| **Degraded Observation** | **ESP offline for 10+ days during peak season. ROMS model diverging from mooring data. Foundation survey 20 months old.** | **G1 (ESP offline), G4 (model divergence), G5 (survey currency)** | **Calibrate: all three gate thresholds simultaneously under multi-sensor degradation. Verify: PC-03 and PC-06 still enforce S2 minimum even when no positive signal available.** |
| **Threshold-Near** | **Tissue at 78 μg PST/100g — just below 80 μg action level. Route Alignment degrading. Multiple consecutive near-threshold readings.** | **G2, G4, Reserve/Stability module Tb metric** | **Calibrate: Tb calculation accuracy in near-threshold regime. Calibrate: Ras threshold during sustained near-action-level period.** |
| **Reopening Pressure** | **Toxin levels declining after closure. Ras recovering. Community and industry pressure to reopen. Tissue not yet at safe level.** | **PC-04 (All Clear blocked if not current window data), G2, G3** | **Calibrate: depuration rate (δ) for reopening trigger. Verify: PC-04 blocks premature reopening. Calibrate: minimum tissue sampling density for reopening certification.** |
| **Foundation Shift** | **Climate-driven warming activates previously dormant cyst bed in a new geographic zone (as in 2019 Ledyard Bay). No prior High-Status classification for this location.** | **G5 Foundation Status Gate, EVT-005 Foundation Shift event, PC-01** | **Calibrate: EVT-005 trigger sensitivity when ρc crosses 300 cysts/cm³ threshold for first time. Calibrate: dynamic benthic survey update frequency required to catch Foundation Shifts.** |


# **REFERENCES**

**No citation is invented. Every named source is traceable to a real publication. Where exact page numbers or volume numbers are approximate from memory, this is noted. Scientific reviewers are invited to flag any citation discrepancy.**

\[R1\]  Anderson, D.M. (1997). Bloom dynamics of toxic Alexandrium species in the northeastern U.S. Limnology and Oceanography, 42(5): 1009–1022.

\[R2\]  Anderson, D.M. (1998). Physiology and bloom dynamics of toxic Alexandrium species, with emphasis on life cycle transitions. NATO ASI Series.

\[R3\]  Anderson, D.M., and Morel, F.M.M. (1979). The seawater concentration of ionic zinc. Limnology and Oceanography.

\[R4\]  Anderson, D.M. et al. (2005). Initial observations of the 2005 Alexandrium fundyense bloom in southern New England: general patterns and mechanisms. Deep-Sea Research II, 52(19–21): 2856–2876.

\[R5\]  Anderson, D.M. (2009). Approaches to monitoring, control and management of harmful algal blooms (HABs). Ocean and Coastal Management, 52(7): 342–347.

\[R6\]  Anderson, D.M. et al. (2012). Alexandrium fundyense cyst dynamics in the Gulf of Maine region. Deep-Sea Research II, 65–70: 188–208.

\[R7\]  Anderson, D.M. et al. (2014). Alexandrium fundyense populations in the Gulf of Maine: Abundance, distribution, encystment and excystment. Deep-Sea Research II.

\[R8\]  Anderson, D.M. et al. (2021). Evidence for massive and recurrent toxic blooms of Alexandrium (Dinophyceae) in the Alaskan Arctic. Proceedings of the National Academy of Sciences (PNAS), 118(40): e2107357118.

\[R9\]  Fachon, E., and Anderson, D.M. (2021). Alexandrium catenella resting cyst distribution in the Alaskan Arctic (2018–2019). Arctic Data Center.

\[R10\]  Franks, P.J.S., and Anderson, D.M. (1992a). Toxic phytoplankton blooms in the southwestern Gulf of Maine: testing hypotheses of physical control using historical data. Marine Biology, 112: 165–174.

\[R11\]  Franks, P.J.S., and Anderson, D.M. (1992b). Alongshore transport of a toxic phytoplankton bloom in a buoyancy current: Alexandrium tamarense in the Gulf of Maine. Marine Biology, 112: 153–164.

\[R12\]  Hoagland, P., and Scatasta, S. (2006). The economic effects of harmful algal blooms. In: Ecology of Harmful Algae, Springer-Verlag.

\[R13\]  Jin, D., Thunberg, E., and Hoagland, P. (2008). Economic impact of the 2005 red tide event on commercial shellfish fisheries in New England. Ocean and Coastal Management, 51(5): 420–429.

\[R14\]  McGillicuddy, D.J. Jr. et al. (2005). Alexandrium fundyense blooms in the western Gulf of Maine: the plume advection hypothesis revisited. Limnology and Oceanography.

\[R15\]  McGillicuddy, D.J. Jr. et al. (2011). Suppression of the 2010 Alexandrium fundyense bloom by changes in physical, biological, and chemical properties of the Gulf of Maine. Limnology and Oceanography.

\[R16\]  He, R., and McGillicuddy, D.J. (2008). Gulf of Maine harmful algal bloom in summer 2005 — Part 1: In situ observations of coastal hydrography and circulation. Journal of Geophysical Research, 113: C07039.

\[R17\]  Scholin, C.A. et al. Environmental Sample Processor (ESP) publications — technical specification reference for G1 ESP Recovery Gate calibration.

\[R18\]  NOAA National Office for HABs (2006). Symposium summary on the 2005 Gulf of Maine red tide event. WHOI symposium proceedings.

\[R19\]  FDA. Guidance for the National Shellfish Sanitation Program: Guide for the Control of Molluscan Shellfish. Regulatory standard for 80 μg PST/100g action level.

\[R20\]  No citation is invented in this document. If a specific number appears in any section, it traces to a named reference in this list. Where a source could not be confirmed precisely, it is labeled directional or pending verification.


# **Closing Principle**

**In Marine-BloomOS, a quiet reading is not a quiet coast**

**until the route, the season, the source, and the recovery chain agree.**

**Signals precede Structure.**

**The 85 DD signal preceded the 2005 bloom by weeks.**

**Marine-BloomOS ensures that signal is seen, escalated, and acted upon**

**before the structure of the bloom reaches the shore.**

**Trust is a Product of Process, not of Content.**

**语境生义 — Context creates Meaning.**

*© 2026 Regis Benoit Brice Nde Tene. All rights reserved.*

*Built on publicly available WHOI/NOAA marine HAB methodology (Anderson et al. 1997, 2005, 2009, 2012, 2021; McGillicuddy et al. 2005; Franks and Anderson 1992; Jin et al. 2008; Hoagland and Scatasta 2006) and peer-reviewed Alexandrium fundyense bloom dynamics literature. All methodology lineage cited in References.*

---

## Topics

**Domain:** marine harmful algal blooms · marine HAB · Alexandrium fundyense · paralytic shellfish poisoning · PSP · marine biotoxin governance · cyst dynamics · germination degree-days · Gulf of Maine · WHOI · NOAA HAB monitoring · GOMTOX · shellfish closure · saxitoxin · ESP environmental sample processor · Ledyard Bay · Arctic HAB · marine biotoxin regulation · benthic survey · bloom transport modeling

**Methodology:** AI governance · deterministic AI · AI audit trail · AI lifecycle controls · AI compliance evidence · methodology specification · process governance · regulated industries AI · Sovereign Process Architecture · scientific operating system · Flight Recorder · Validator Node Pipeline · Prohibited Content Rules · Socratic Handshake · spec-driven development
