# DIHC-P2

Mobile application to support patients during a prolonged surgical waiting period.

## Problem

Patients on surgical waiting lists may spend months or years without clear information about the stage of their case, the reasons for postponement or the requirements they need to prepare. This uncertainty can lead to repeated calls, unnecessary trips to the hospital and disengagement from the process.

The proposal focuses on patients waiting for surgery. Older adults, people with limited mobility and patients travelling from rural communities face additional barriers when an in-person visit is their main way of obtaining information. Hospital staff also receive repeated enquiries about the same process.

## Proposed solution

A mobile application that brings together information provided by the hospital about the surgical waiting process. Patients can check the current stage, the reason for waiting when available, the latest update and pending or confirmed preparation requirements. They can also review notices, maintain contact details and request administrative guidance.

The intended value is to reduce uncertainty and unnecessary enquiries or travel by making the process understandable and the next steps visible. The application communicates the process without promising an exact surgery date or a fixed position in the queue.

## Scope

The proposal is limited to one main flow and two secondary flows. The account and case belong to the patient. A caregiver may help on the patient’s mobile device within the patient’s session; separate caregiver accounts, delegated permissions and independent access are not included. Only the hospital updates case stages, waiting reasons, requirement confirmation and ready/urgent classifications. This is an Android mobile design and Figma prototype, not an implemented hospital service.

| Flow | User goal | Included actions | Current UX2026 screens |
| --- | --- | --- | --- |
| **Main: check the surgical process and preparation** | Understand the current situation and what needs to be ready. | Open the case associated with the account; review its stage, waiting reason when reported and latest hospital update; inspect pending and confirmed requirements and their guidance. | INI-01; CAS-01, CAS-02, CAS-03; PRE-01 to PRE-05. [HD PDF, pages 1-9](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=1). |
| **Secondary 1: review notices and maintain contact details** | Follow relevant changes and remain reachable by the hospital. | Read hospital notices; review and edit the contact phone number and email; receive confirmation that contact changes were saved; understand the communication channels. General updates use the app and email. SMS and WhatsApp are reserved for ready cases or urgent communications classified by the hospital. | AVI-01 to AVI-04; CON-01 to CON-07; CAS-LISTO, CAS-URG; EXT-EMAIL, EXT-SMS and EXT-WA. [HD PDF, pages 24-32](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=24), 37-39 and 42-45. |
| **Secondary 2: obtain guidance** | Resolve administrative questions about the waiting process. | Read frequently asked questions and continue to the hospital’s email in an external email application. Questions are sent only by email; the app does not provide an internal consultation form or confirm hospital receipt. | AYU-01 to AYU-05; EXT-MAIL. [HD PDF, pages 33-36](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=33) and 40-41. |

**Supporting access:** RUT and an own password, with a separate ClaveÚnica option. Own-password recovery uses a token sent to the associated email and a new password; it does not recover or change ClaveÚnica credentials. ACC/REC and EXT-CU scenarios appear on [HD PDF pages 13-23](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=13). External services are simulated in Figma.

**Supporting states:** CAS-00 and PRE-00 show unavailable case or requirement information without inferring removal from the list. ERR-01 explains connection failure and offers retry; this scope does not include an offline case cache or last-saved clinical data. CON-03 supports correcting a phone number while retaining other form values. These are supporting states within the defined flows, not additional product flows.

The main flow addresses the central need of understanding the case and preparing for the next step. The secondary flows support continuity of communication and clarification without expanding the proposal into a clinical management system.

## Exclusions

| Excluded function | Reason |
| --- | --- |
| Scheduling, booking or rescheduling surgery | Surgical scheduling depends on institutional resources and clinical decisions; this application only communicates the process. |
| Promising an exact surgery date, a fixed queue position or a real-time ranking | The proposal cannot guarantee these values, and clinical prioritization may change. It instead shows the stage, reported waiting reason and latest update. |
| Changing clinical priority or deciding eligibility for surgery | These decisions remain the responsibility of the healthcare team. |
| A complete electronic health record, test-result viewer or clinical document repository | These would substantially expand the scope and the handling of clinical information. The proposal shows requirement status and guidance rather than a full clinical record. |
| Diagnosing symptoms, assessing urgency or providing treatment advice | The guidance flow is administrative and does not replace a clinical consultation or emergency care. |
| Managing other patients' cases or updating institutional waiting lists | The patient can consult only their own case. Staff administration and institutional integrations are outside this design scope. |
| Separate caregiver accounts or delegated access | Assistance is limited to the patient’s device and session; no independent caregiver access is designed. |
| An internal consultation form or hospital receipt tracking | Administrative questions continue in external email. The app cannot confirm sending, delivery or reading. |
| Offline storage of case or clinical information | Connection failure is represented with retry rather than cached case data. |

## Team and roles

| Team member | Role | Responsibilities |
| --- | --- | --- |
| Diego Torres | Project Lead | Team coordination, project planning and presentations. |
| Iván Carreño | Analyst | User research, interview notes and analysis of user needs. |
| Bárbara Sanhueza | Designer | Design deliverables, interface design and maintenance of the AI Usage Log. |

## UX Elements

The table below connects the existing deliverables to the five planes of UX Elements and the current UX2026 screens. An artifact can support more than one plane. Historical artifacts are retained. The team confirmed that the three persona profiles are hypothetical; their later contextual sources and assumptions are documented separately. The benchmark now includes an explicitly selected, verified comparison.

| Plane | Design question | Deliverables and current references | Contribution |
| --- | --- | --- | --- |
| **Strategy** | Why is the application needed, and who is it for? | [UX Personas](files/03_personas/), [Customer Journey](files/02_customer_journey/Customer_Journey.pdf), [updated Canvas](files/04_value_proposition/Value_Proposition_Canvas.pdf), [Problem](#problem). | Frame uncertainty, preparation needs and travel barriers. INI-01, CAS-01/CAS-02 and PRE-01 respond to those needs. The profiles are hypothetical; [secondary research and assumptions](files/03_personas/Proto_Personas_Research_Basis.pdf) support general needs without validating biographies. A caregiver profile does not grant account access. |
| **Scope** | Which information and functions are included? | [Scope](#scope), [Exclusions](#exclusions), [benchmark](files/01_benchmarking/), [HD interfaces](files/06_mockups/v2/UX2026_HD_Interfaces.pdf). | Define one main flow and two secondary flows: case/preparation, notices/contact, and administrative guidance. Access and error scenarios support those flows. No surgery scheduling, queue ranking or clinical validation by the patient. |
| **Structure** | How are information and actions organized? | [Navigation guide](files/06_mockups/v2/UX2026_Navigation_Flows.pdf), [interactive prototype](https://www.figma.com/proto/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=8-187&page-id=6%3A60&starting-point-node-id=8%3A2), [journey mapping](#customer-journey-and-screens). | Organize INI/CAS/PRE, AVI/CON and AYU routes, with supporting ACC/REC/EXT and error scenarios. The detailed map includes observed routes, returns and separately labelled error conditions. The [prototype review](files/06_mockups/v2/UX2026_Prototype_Review.pdf) records 115 checks (97 baseline and 18 follow-up). F01/F02 were corrected and retested; shared navigation was retested in representative sections. |
| **Skeleton** | Where are navigation, content and controls placed? | [Paper sketches](files/05_wireframes/sketchs/), [historical wireframes v1](files/06_mockups/v1/), [HD snapshots](files/06_mockups/v2/UX2026_HD_Interfaces.pdf), UX2026 page `02 · Componentes`. | Carry the low-fidelity structure into headers, cards, requirement rows, inputs, actions and shared bottom navigation. [Design evolution](files/06_mockups/v2/UX2026_Design_Evolution.pdf) documents the transition. |
| **Surface** | How does the current interface look? | [UX2026](https://www.figma.com/design/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=6-60), pages `01 · Fundamentos`, `02 · Componentes` and `03 · Pantallas HD`; [HD PDF](files/06_mockups/v2/UX2026_HD_Interfaces.pdf). | Apply shared typography, teal primary actions, navy headings, status treatments and labelled icons. The 45 exported snapshots include interface and supporting scenario states. Separate wording and spacing suggestions remain documented. |

`06_mockups/v1` preserves the historical low-fidelity artifacts. `06_mockups/v2` contains the current HD exports, navigation guide and evolution record. Static snapshots preserve the initial viewport; scrolling and interactions are available in Figma.

## Customer Journey and screens

This mapping retains the four stages of the [existing Customer Journey Map](files/02_customer_journey/Customer_Journey.pdf) and links them to the current UX2026 design rather than the old wireframe numbering. It describes intended support, not outcomes validated with users. PDF page references follow the [HD export order](files/06_mockups/v2/README.md#export-order).

| Journey stage | User need and barrier | Current screens and evidence | Intended support |
| --- | --- | --- | --- |
| **Information need** | Find understandable official information without repeated calls or travel. | ACC-00/ACC-01 and supporting ACC/REC/EXT-CU states: [PDF pages 13-23](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=13). INI-01: [page 1](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=1). AYU-01 to AYU-05 and EXT-MAIL: [pages 33-36](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=33), 40-41. | Provide account access, an overview, FAQ answers and administrative guidance through external email. Discovery outside the app is not demonstrated. Email return does not confirm hospital receipt. |
| **Status inquiry** | Understand the current stage, waiting reason and latest hospital update. | INI-01, CAS-01/CAS-02: [pages 1-3](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=1). CAS-03 and CAS-00: [pages 9-10](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=9). | Show the account’s case, elapsed time, reported stage and update. Explain when the waiting reason or case information is unavailable, without promising a surgery date, queue position or cause that the hospital has not reported. |
| **Preparation for surgery** | Know what is pending, confirmed and actionable. | PRE-01 to PRE-05: [pages 4-8](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=4). PRE-00: [page 11](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=11). AYU-02: [page 34](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=34). | Separate pending and confirmed requirements, explain guidance and offer contact updates or email orientation. Only the hospital confirms requirements. An empty state does not invent a preparation checklist. |
| **Wait tracking** | Follow updates and keep contact details current. | AVI-01 to AVI-04 and CON-01 to CON-07: [pages 24-32](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=24). EXT-EMAIL, EXT-SMS and EXT-WA: [pages 37-39](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=37). CON-06/CON-07, CAS-LISTO and CAS-URG: [pages 42-45](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=42). | Read hospital notices, edit contacts and see save feedback without changing the case. General updates use app/email; SMS/WhatsApp examples are limited to hospital-classified ready or urgent cases. External delivery is simulated. |

**Supporting recovery:** ERR-01 ([page 12](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=12)) offers connection retry without presenting cached case data. CON-03 ([page 30](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=30)) preserves other form values while the phone is corrected. ACC/REC error scenarios support access recovery.

**Key moment:** understanding the current case stage. INI-01 and CAS-01/CAS-02 address it; PRE-01 connects that information to preparation and the next step.

## Design evolution

The evolution from paper sketches through the monochrome wireframes to the current UX2026 high-fidelity proposal is documented in [Design Evolution to HD (PDF)](files/06_mockups/v2/UX2026_Design_Evolution.pdf). It compares the shared layout, hospital confirmation of requirements, external email guidance, access and notification channels, with reasons for the changes. The [earlier wireframe evolution record](files/06_mockups/v1/Design_Evolution.pdf) is preserved as history. These records describe design decisions, not user-test results.

## Deliverable index

| Deliverable | Files | Current status |
| --- | --- | --- |
| Problem, solution and scope | [Problem](#problem), [solution](#proposed-solution), [scope](#scope), [exclusions](#exclusions) | Documented in this README. |
| Competitive benchmark | [Verified comparison and annotated captures (PDF)](files/01_benchmarking/Benchmark_Verified_Comparison.pdf), [historical materials and review notes](files/01_benchmarking/) | Current review selects Eastern Health/VicKey in Victoria and Instituto de Neurocirugía in Chile, corrects unsupported claims and documents public evidence. Original-source intent is unknown; private interfaces were not tested. |
| Customer Journey | [Original map](files/02_customer_journey/User%20Journey.png), [PDF](files/02_customer_journey/Customer_Journey.pdf), [screen mapping](#customer-journey-and-screens) | Existing stages mapped to current UX2026 screens and HD PDF pages. In the original image, “Momento clave” means “Key moment”; the English stage names and mapping are recorded above. |
| UX Personas / proto-personas | [Research basis and assumptions (PDF)](files/03_personas/Proto_Personas_Research_Basis.pdf), [English profiles](files/03_personas/UX_Personas_EN.pdf), [original sheets](files/03_personas/UX_Personas_Original.pdf) | Three hypothetical profiles confirmed by the team. Published survey data and institutional documents support general needs; methods and limitations are documented. Biographies and quotations remain illustrative; no team primary research is claimed. |
| Value Proposition Canvas | [PDF](files/04_value_proposition/Value_Proposition_Canvas.pdf), [Google Drawings original](https://docs.google.com/drawings/d/1Xm8y9G3VXO1-VZJx5lJh5nXZgyvUePpkDm4rxoiKlmo/edit) | Aligned with confirmed scope: hospital updates, preparation, notices, contact details and email guidance; no live queue ranking, document renewal or telephone consultations. |
| Paper sketches | [Teaching assistant activity](files/05_wireframes/sketchs/actividad_con_ayudante/), [October 7 intermediate assessment](files/05_wireframes/sketchs/evaluacion_intermedia_07_octubre/) | Original sketches digitized as PDFs, organized by activity. |
| Wireframes | [Board PDF](files/06_mockups/v1/Mi_espera_mockups_v1.pdf), [editable SVG](files/06_mockups/v1/Mi_espera_mockups_v1.svg), [individual screens](files/06_mockups/v1/pantallas/), [overview](files/06_mockups/v1/Vista_general.png) | Current low-fidelity proposal. Interface language remains Spanish. |
| High-fidelity interfaces and navigation | [45 HD snapshots (PDF)](files/06_mockups/v2/UX2026_HD_Interfaces.pdf), [navigation guide (PDF)](files/06_mockups/v2/UX2026_Navigation_Flows.pdf), [export index](files/06_mockups/v2/) | Current UX2026 exports; scrolling and interactive behavior are available in the prototype. |
| Prototype review | [Review report (PDF)](files/06_mockups/v2/UX2026_Prototype_Review.pdf), [detailed route map](files/06_mockups/v2/UX2026_Navigation_Flows.pdf), [interaction record](files/06_mockups/v2/UX2026_Navigation_Audit.json) | 45 views reviewed; 97 baseline checks plus 18 follow-up checks. F01/F02 were corrected and retested. Shared global navigation was retested in representative sections; no live services were tested. |
| Design evolution | [Evolution to HD (PDF)](files/06_mockups/v2/UX2026_Design_Evolution.pdf), [earlier record](files/06_mockups/v1/Design_Evolution.pdf) | Documented from the paper activity through the current HD proposal. |
| Figma | [UX2026 design file](https://www.figma.com/design/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=6-60), [interactive prototype](https://www.figma.com/proto/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=8-187&page-id=6%3A60&starting-point-node-id=8%3A2&scaling=scale-down&content-scaling=fixed&show-proto-sidebar=1) | High-fidelity screens and interactive flows are available in UX2026. The detailed map is on `04 · Flujos`. The [review](files/06_mockups/v2/UX2026_Prototype_Review.pdf) records 115 checks; F01/F02 are corrected and retested. |
| AI Usage Log | [English PDF](files/07_ai_usage/AI_Usage_Log.pdf) | Tools, instruction summaries, attribution, decisions and pending items documented. |

## Hito 2 AI proposal and self-audit

- [AI functionality proposal (English PDF)](files/07_hito2_ai/Hito2_02_Funcionalidad_IA.pdf)
- [18-guideline self-audit (English PDF)](files/07_hito2_ai/Hito2_03_Autoevaluacion_18_Guias.pdf)

The audit reflects the current Figma design. Validation with hospital data and representative users remains pending.



### Additional Hito 2 documents

- [AI error and uncertainty matrix (English PDF)](files/07_hito2_ai/Hito2_Error_Uncertainty_Matrix.pdf)
- [AI autonomy contract (English PDF)](files/07_hito2_ai/Hito2_AI_Autonomy_Contract.pdf)
- [Heuristic and accessibility review (English PDF)](files/07_hito2_ai/Hito2_Heuristic_Accessibility_Evaluation.pdf)
- [AI user evaluation plan (English PDF)](files/07_hito2_ai/Hito2_AI_User_Evaluation_Plan.pdf)
