# DIHC-P2

Mobile application to support patients during a prolonged surgical waiting period.

## Problem

Patients on surgical waiting lists may spend months or years without clear information about the stage of their case, the reasons for postponement or the requirements they need to prepare. This uncertainty can lead to repeated calls, unnecessary trips to the hospital and disengagement from the process. Older adults, people with limited mobility and patients travelling from rural communities face additional barriers when in-person visits are their main way of obtaining information. Hospital staff also receive repeated enquiries about the same process.

## Proposed solution

A mobile application that brings together information provided by the hospital about the surgical waiting process. Patients can check the current stage, the waiting reason when available, the latest update and pending or confirmed preparation requirements. They can also review notices, maintain contact details and request administrative guidance. Case follow-up includes an on-demand AI assistant that can present a structured summary of the patient’s case, with an approximate remaining wait only when reliable inputs are available. The estimate should disclose its basis and uncertainty. The assistant cannot change hospital records, assign priority, provide clinical advice or promise a surgery date. The application aims to reduce uncertainty and unnecessary enquiries or travel by making the process understandable and the next steps visible.

## Scope

The proposal is limited to one main flow and two secondary flows. The account and case belong to the patient. A caregiver may help on the patient’s mobile device within the patient’s session. Separate caregiver accounts, delegated permissions and independent access are not included. Only the hospital updates case stages, waiting reasons, requirement confirmation and ready or urgent classifications. This is an Android mobile design and Figma prototype, not an implemented hospital service.

| Flow | User goal | Included actions | Current UX2026 screens |
| --- | --- | --- | --- |
| **Main: check the surgical process and preparation** | Understand the current situation and what needs to be ready. | Open the case associated with the account; review its stage, waiting reason when reported and latest hospital update; inspect pending and confirmed requirements and their guidance; request and clarify a structured case summary. | INI-01; CAS-01, CAS-02, CAS-03; PRE-01 to PRE-05. [HD PDF, pages 12–24](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=12) and [assistant screens, pages 37–38](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=37). |
| **Secondary 1: review notices and maintain contact details** | Follow relevant changes and remain reachable by the hospital. | Read hospital notices; review and edit the contact phone number and email; receive confirmation that contact changes were saved; understand the communication channels. General updates use the app and email. SMS and WhatsApp are reserved for ready cases or urgent communications classified by the hospital. | AVI-01 to AVI-04; CON-01 to CON-07; CAS-LISTO and CAS-URG. [HD PDF, pages 25–33](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=25). |
| **Secondary 2: obtain guidance** | Resolve administrative questions about the waiting process. | Read frequently asked questions and continue to the hospital’s email in an external email application. Questions are sent only by email; the app does not provide an internal consultation form or confirm hospital receipt. | AYU-01 to AYU-05; EXT-MAIL. [HD PDF, pages 34–36](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=34). |

## AI assistant for case summary

The assistant is part of the main case-follow-up experience and is not a separate general-purpose chatbot. The current HD export contains two assistant screens on pages 37–38. The Hito 2 case-tracking evolution screens appear on pages 39–45. The remaining Figma work is to link and verify the patient’s entry from the case flow to the assistant, so the way to consult the summary is clear in the prototype. The previous 8–10 month wait range and 2–4 month remaining calculation are unvalidated. They must not be presented as reliable until their inputs and arithmetic have been checked. The self-audit therefore continues to mark efficient invocation as Partial.

Related Hito 2 documents are [AI functionality proposal](files/07_hito2_ai/Hito2_02_Funcionalidad_IA.pdf), [18-guideline self-audit](files/07_hito2_ai/Hito2_03_Autoevaluacion_18_Guias.pdf), [AI autonomy contract](files/07_hito2_ai/Hito2_AI_Autonomy_Contract.pdf), [AI user evaluation plan](files/07_hito2_ai/Hito2_AI_User_Evaluation_Plan.pdf), and the updated [AI Usage Log](files/07_ai_usage/AI_Usage_Log.pdf).

**Supporting access:** RUT and an own password, with a separate ClaveÚnica option. Own-password recovery uses a token sent to the associated email and a new password. It does not recover or change ClaveÚnica credentials. Access and recovery scenarios appear on [HD PDF pages 1–11](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=1). External services are simulated in Figma.

**Supporting states:** CAS-00 shows unavailable case information on page 16; PRE-00 shows unavailable requirements on page 24; ERR-01 explains connection failure and offers retry on page 13. CON-03 supports correcting a phone number while retaining other form values on page 31. This scope does not include an offline case cache or last-saved clinical data. These are supporting states within the defined flows, not additional product flows.
