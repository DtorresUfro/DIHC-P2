# DIHC-P2

Mobile application to support patients during a prolonged surgical waiting period.

## Problem

Patients on surgical waiting lists may spend months or years without clear information about the stage of their case, the reasons for postponement or the requirements they need to prepare. This uncertainty can lead to repeated calls, unnecessary trips to the hospital and disengagement from the process.

The proposal focuses on patients waiting for surgery and authorized caregivers who support them. Older adults, people with limited mobility and patients travelling from rural communities face additional barriers when an in-person visit is their main way of obtaining information. Hospital staff also receive repeated enquiries about the same process.

## Proposed solution

A mobile application that brings together information provided by the hospital about the surgical waiting process. Patients and authorized caregivers can check the current stage, the reason for waiting when available, the latest update and pending or confirmed preparation requirements. They can also review notices, maintain contact details and request administrative guidance.

The intended value is to reduce uncertainty and unnecessary enquiries or travel by making the process understandable and the next steps visible. The application communicates the process without promising an exact surgery date or a fixed position in the queue.

## Scope

The proposal is limited to one main flow and two secondary flows. Access is restricted to the patient or a caregiver with prior authorization. The institution remains responsible for case updates and the clinical review of requirements.

| Flow | User goal | Included actions | Related screens |
| --- | --- | --- | --- |
| **Main: check the surgical process and preparation** | Understand the current situation and what needs to be ready. | Select a case, review its stage, waiting reason when available and latest update, then inspect pending or confirmed requirements and their next steps. | 01 Home, 02 My case, 03 Current stage, 04 My preparation, 08 Pending requirement. |
| **Secondary 1: review notices and maintain contact details** | Follow relevant changes and remain reachable by the hospital. | Read notices and their details; review and edit the contact phone number and email; choose email notices; receive confirmation of saved changes. | 09 Notices, 10 Notice detail, 11 Profile, 12 Edit contact, 14 Correct phone number, 15 Changes saved. |
| **Secondary 2: obtain guidance** | Resolve administrative questions about the waiting process. | Read frequently asked questions, send a question about the process and receive confirmation that it was submitted. | 07 Help, 06 Send a question, 05 Question received. |

Connection problems and input errors are supporting states within these flows, rather than additional functional flows. Screen 13 explains connection failure and identifies the last saved information; screen 14 supports correcting a phone number.

The main flow addresses the central need of understanding the case and preparing for the next step. The secondary flows support continuity of communication and clarification without expanding the proposal into a clinical management system.

## Exclusions

| Excluded function | Reason |
| --- | --- |
| Scheduling, booking or rescheduling surgery | Surgical scheduling depends on institutional resources and clinical decisions; this application only communicates the process. |
| Promising an exact surgery date, a fixed queue position or a real-time ranking | The proposal cannot guarantee these values, and clinical prioritization may change. It instead shows the stage, reported waiting reason and latest update. |
| Changing clinical priority or deciding eligibility for surgery | These decisions remain the responsibility of the healthcare team. |
| A complete electronic health record, test-result viewer or clinical document repository | These would substantially expand the scope and the handling of clinical information. The proposal shows requirement status and guidance rather than a full clinical record. |
| Diagnosing symptoms, assessing urgency or providing treatment advice | The guidance flow is administrative and does not replace a clinical consultation or emergency care. |
| Managing other patients' cases or updating institutional waiting lists | The mobile proposal is intended for patients and authorized caregivers. Staff administration and institutional integrations are outside this design scope. |

## Team and roles

| Team member | Role | Responsibilities |
| --- | --- | --- |
| Diego Torres | Project Lead | Team coordination, project planning and presentations. |
| Iván Carreño | Analyst | User research, interview notes and analysis of user needs. |
| Bárbara Sanhueza | Designer | Design deliverables, interface design and maintenance of the AI Usage Log. |

## UX Elements

The table below connects the existing deliverables to the five planes of UX Elements. An artifact can support more than one plane.

| Plane | Design question | Existing deliverables | Contribution to this project |
| --- | --- | --- | --- |
| **Strategy** | Why is the application needed, and who is it for? | [UX Personas](files/03_personas/), [Customer Journey Map](files/02_customer_journey/User%20Journey.png), [Value Proposition Canvas](files/04_value_proposition/Value%20Proposition%20Canvas.png) | Describe patients, caregivers and hospital staff, their needs and barriers. Frame the value of reducing uncertainty and unnecessary trips during the surgical wait. |
| **Scope** | What information and functions should the application provide? | [Competitive Benchmark](files/01_benchmarking/Benchmarking.png), [Value Proposition Canvas](files/04_value_proposition/Value%20Proposition%20Canvas.png), [Interface proposal](files/06_mockups/v1/Mi_espera_mockups_v1.pdf) | Inform the proposed case-status information, preparation requirements, notices, contact details and help. The [Scope](#scope) defines one main flow and two secondary flows; [Exclusions](#exclusions) explains the boundaries. |
| **Structure** | How are information and user actions organized? | [Customer Journey Map](files/02_customer_journey/User%20Journey.png), [Visual navigation flow](files/06_mockups/v1/Mi_espera_mockups_v1.svg) | Connect the stages of checking a case, preparing requirements and following updates to the proposed screens. Arrows describe intended routes; they are not interactive prototype connections. |
| **Skeleton** | Where are information, navigation and controls placed? | [Wireframe board](files/06_mockups/v1/Mi_espera_mockups_v1.pdf), [Individual screens](files/06_mockups/v1/pantallas/) | Define the placement and hierarchy of headings, cards, forms, primary actions and bottom navigation. The current proposal uses a shared mobile layout. |
| **Surface** | How will the finished interface look? | [Current visual reference](files/06_mockups/v1/Vista_general.png) | The existing monochrome proposal provides a preliminary reference for visual consistency. High-fidelity screens, components and visual styles are available in [UX2026](https://www.figma.com/design/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=6-60). |

The files currently stored under `06_mockups/v1` are low-fidelity wireframes, despite the folder name. They support Structure and Skeleton; they do not yet constitute the final high-fidelity Surface deliverable.

## Customer Journey and screens

This mapping uses the four stages of the [existing Customer Journey Map](files/02_customer_journey/User%20Journey.png) and the screen numbering in the [current wireframe board](files/06_mockups/v1/Mi_espera_mockups_v1.svg). It describes the proposed response to each need, not results validated with users.

| Journey stage | User need and barrier | Related screens | How the interface supports this stage |
| --- | --- | --- | --- |
| **Information need** | Find official information without repeatedly calling or travelling to the hospital. Users may not know where to ask or may find unclear information. | [01 - Home](files/06_mockups/v1/pantallas/01.svg), [07 - Help](files/06_mockups/v1/pantallas/07.svg), [06 - Send a question](files/06_mockups/v1/pantallas/06.svg), [05 - Question received](files/06_mockups/v1/pantallas/05.svg) | Home provides an overview of the process. Help explains common questions; the question form and confirmation support asking for clarification. Discovering the application and signing in appear in the journey but are not represented by dedicated screens in this version. |
| **Status inquiry** | Select the surgical request and understand its current stage, waiting time, latest update and reason for the wait. Unclear status information creates uncertainty. | [02 - My case](files/06_mockups/v1/pantallas/02.svg), [03 - Current stage](files/06_mockups/v1/pantallas/03.svg), [01 - Home](files/06_mockups/v1/pantallas/01.svg) | The case screen identifies the process. The stage screen explains its progress, the reported reason for waiting and elapsed time without promising an exact surgery date. |
| **Preparation for surgery** | Understand which requirements are ready, which are pending and how to proceed. Requirements may be incomplete or difficult to understand. | [04 - My preparation](files/06_mockups/v1/pantallas/04.svg), [08 - Pending requirement](files/06_mockups/v1/pantallas/08.svg), [07 - Help](files/06_mockups/v1/pantallas/07.svg) | Preparation groups pending and confirmed requirements. The requirement detail provides next steps and access to guidance, distinguishing personal preparation from the hospital's review. |
| **Wait tracking** | Receive updates and keep contact information current to avoid missing communication from the hospital. Infrequent updates encourage repeated enquiries. | [09 - Notices](files/06_mockups/v1/pantallas/09.svg), [10 - Notice detail](files/06_mockups/v1/pantallas/10.svg), [11 - Profile](files/06_mockups/v1/pantallas/11.svg), [12 - Edit contact](files/06_mockups/v1/pantallas/12.svg), [15 - Changes saved](files/06_mockups/v1/pantallas/15.svg) | Notices communicate changes and direct users to the relevant requirement. Profile and contact editing allow users to maintain their details and choose email notices; confirmation makes the saved changes explicit. Delivery of external notifications is not demonstrated by the static wireframes. |

**Supporting states:** [13 - Connection problem](files/06_mockups/v1/pantallas/13.svg) distinguishes saved information from a current update. [14 - Correct phone number](files/06_mockups/v1/pantallas/14.svg) explains the input error and preserves the entered information.

**Key moment:** the journey highlights understanding the current stage of the case. Screens 01, 02 and 03 address this moment; screen 04 connects that information to the user's next preparation steps.

## Design evolution

The evolution from paper sketches through the monochrome wireframes to the current UX2026 high-fidelity proposal is documented in [Design Evolution to HD (PDF)](files/06_mockups/v2/UX2026_Design_Evolution.pdf). It compares the shared layout, hospital confirmation of requirements, external email guidance, access and notification channels, with reasons for the changes. The [earlier wireframe evolution record](files/06_mockups/v1/Design_Evolution.pdf) is preserved as history. These records describe design decisions, not user-test results.

## Deliverable index

| Deliverable | Files | Current status |
| --- | --- | --- |
| Problem, solution and scope | [Problem](#problem), [solution](#proposed-solution), [scope](#scope), [exclusions](#exclusions) | Documented in this README. |
| Competitive benchmark | [Original comparison](files/01_benchmarking/Benchmarking.png), [PDF](files/01_benchmarking/Benchmarking.pdf), [evidence review and exploration guide](files/01_benchmarking/Benchmark_Review.pdf), [annotated MINSAL reference](files/01_benchmarking/Benchmark_Annotated_Capture.pdf) | Supplement identifies verified public references and limitations; original Eastern Health identity and Neuro Institute claims still need confirmation. |
| Customer Journey | [Original map](files/02_customer_journey/User%20Journey.png), [PDF](files/02_customer_journey/Customer_Journey.pdf), [screen mapping](#customer-journey-and-screens) | Existing stages mapped to wireframes. In the original image, “Momento clave” means “Key moment”; the English stage names and mapping are recorded above. |
| UX Personas | [English edition (PDF)](files/03_personas/UX_Personas_EN.pdf), [original sheets (PDF)](files/03_personas/UX_Personas_Original.pdf), [original images](files/03_personas/) | English edition translates the existing profiles. Original sheets are preserved. Supporting interview or research records must still be supplied by the team. |
| Value Proposition Canvas | [Existing canvas](files/04_value_proposition/Value%20Proposition%20Canvas.png) | Deferred for later revision; not changed in this update. |
| Paper sketches | [Teaching assistant activity](files/05_wireframes/sketchs/actividad_con_ayudante/), [October 7 intermediate assessment](files/05_wireframes/sketchs/evaluacion_intermedia_07_octubre/) | Original sketches digitized as PDFs, organized by activity. |
| Wireframes | [Board PDF](files/06_mockups/v1/Mi_espera_mockups_v1.pdf), [editable SVG](files/06_mockups/v1/Mi_espera_mockups_v1.svg), [individual screens](files/06_mockups/v1/pantallas/), [overview](files/06_mockups/v1/Vista_general.png) | Current low-fidelity proposal. Interface language remains Spanish. |
| High-fidelity interfaces and navigation | [44 HD snapshots (PDF)](files/06_mockups/v2/UX2026_HD_Interfaces.pdf), [navigation guide (PDF)](files/06_mockups/v2/UX2026_Navigation_Flows.pdf), [export index](files/06_mockups/v2/) | Current UX2026 exports; scrolling and interactive behavior are available in the prototype. |
| Design evolution | [Evolution to HD (PDF)](files/06_mockups/v2/UX2026_Design_Evolution.pdf), [earlier record](files/06_mockups/v1/Design_Evolution.pdf) | Documented from the paper activity through the current HD proposal. |
| Figma | [UX2026 design file](https://www.figma.com/design/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=6-60), [interactive prototype](https://www.figma.com/proto/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=8-187&page-id=6%3A60&starting-point-node-id=8%3A2&scaling=scale-down&content-scaling=fixed&show-proto-sidebar=1) | High-fidelity screens and interactive flows are available in UX2026. PDF exports are linked above; final review remains pending. |
| AI Usage Log | Not uploaded in this update. | Deferred by the team. |
