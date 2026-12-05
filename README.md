# DIHC-P2

Mobile application to support patients during a prolonged surgical waiting period.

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
| **Scope** | What information and functions should the application provide? | [Competitive Benchmark](files/01_benchmarking/Benchmarking.png), [Value Proposition Canvas](files/04_value_proposition/Value%20Proposition%20Canvas.png), [Interface proposal](files/06_mockups/v1/Mi_espera_mockups_v1.pdf) | Inform the proposed case-status information, preparation requirements, notices, contact details and help. A written definition of one main flow, up to two secondary flows and exclusions remains to be completed. |
| **Structure** | How are information and user actions organized? | [Customer Journey Map](files/02_customer_journey/User%20Journey.png), [Visual navigation flow](files/06_mockups/v1/Mi_espera_mockups_v1.svg) | Connect the stages of checking a case, preparing requirements and following updates to the proposed screens. Arrows describe intended routes; they are not interactive prototype connections. |
| **Skeleton** | Where are information, navigation and controls placed? | [Wireframe board](files/06_mockups/v1/Mi_espera_mockups_v1.pdf), [Individual screens](files/06_mockups/v1/pantallas/) | Define the placement and hierarchy of headings, cards, forms, primary actions and bottom navigation. The current proposal uses a shared mobile layout. |
| **Surface** | How will the finished interface look? | [Current visual reference](files/06_mockups/v1/Vista_general.png) | The existing monochrome proposal provides a preliminary reference for visual consistency. Final high-fidelity typography, colors, icons and component styling are still pending. |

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
