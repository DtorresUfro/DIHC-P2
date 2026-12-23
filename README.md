# DIHC-P2

Mobile application to support patients during a prolonged surgical waiting period.

## Problem

Patients on surgical waiting lists may spend months or years without clear information about the stage of their case, the reasons for postponement or the requirements they need to prepare. This uncertainty can lead to repeated calls, unnecessary trips to the hospital and disengagement from the process.

The proposal focuses on patients waiting for surgery. Older adults, people with limited mobility and patients travelling from rural communities face additional barriers when an in-person visit is their main way of obtaining information. Hospital staff also receive repeated enquiries about the same process.

## Proposed solution

A mobile application that brings together information provided by the hospital about the surgical waiting process. Patients can check the current stage, the reason for waiting when available, the latest update and pending or confirmed preparation requirements. They can also review notices, maintain contact details and request administrative guidance.

Case follow-up also includes an on-demand AI assistant as the way for a patient to request a structured summary of their own case. It can explain the current stage, the recorded waiting reason, latest hospital update, preparation requirements and an approximate remaining wait when reliable inputs are available. The estimate must disclose its basis and uncertainty. The assistant can clarify these fields but cannot change hospital records, assign priority, give clinical advice or promise a surgery date.

The intended value is to reduce uncertainty and unnecessary enquiries or travel by making the process understandable and the next steps visible. The application communicates the process without promising an exact surgery date or a fixed position in the queue.

## Scope

The proposal is limited to one main flow and two secondary flows. The account and case belong to the patient. A caregiver may help on the patient’s mobile device within the patient’s session; separate caregiver accounts, delegated permissions and independent access are not included. Only the hospital updates case stages, waiting reasons, requirement confirmation and ready/urgent classifications. This is an Android mobile design and Figma prototype, not an implemented hospital service.

| Flow | User goal | Included actions | Current UX2026 screens |
| --- | --- | --- | --- |
| **Main: check the surgical process and preparation** | Understand the current situation and what needs to be ready. | Open the case associated with the account; review its stage, waiting reason when reported and latest hospital update; inspect pending and confirmed requirements and their guidance; open the on-demand AI assistant to request and clarify the structured summary, including an approximate remaining wait when required information is available. | INI-01; CAS-01, CAS-02, CAS-03; PRE-01 to PRE-05. [HD PDF, pages 1-9](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=1). |
| **Secondary 1: review notices and maintain contact details** | Follow relevant changes and remain reachable by the hospital. | Read hospital notices; review and edit the contact phone number and email; receive confirmation that contact changes were saved; understand the communication channels. General updates use the app and email. SMS and WhatsApp are reserved for ready cases or urgent communications classified by the hospital. | AVI-01 to AVI-04; CON-01 to CON-07; CAS-LISTO, CAS-URG; EXT-EMAIL, EXT-SMS and EXT-WA. [HD PDF, pages 24-32](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=24), 37-39 and 42-45. |
| **Secondary 2: obtain guidance** | Resolve administrative questions about the waiting process. | Read frequently asked questions and continue to the hospital’s email in an external email application. Questions are sent only by email; the app does not provide an internal consultation form or confirm hospital receipt. | AYU-01 to AYU-05; EXT-MAIL. [HD PDF, pages 33-36](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=33) and 40-41. |

### AI assistant for case summary

The assistant is part of the main case-follow-up flow and is not a separate general-purpose chatbot. The patient opens it from their case and requests the summary. It returns the case fields above in a concise structure and allows follow-up questions limited to those fields. Missing, stale or conflicting inputs must be identified, with no unsupported estimate.

The current Figma screens do not yet show the assistant entry or its response, uncertainty and error states. Those screens still need to be added and linked. The previous 8-10 month waiting range and 2-4 month remaining calculation are unvalidated, so they must not be presented until the inputs and arithmetic are corrected. The self-audit therefore marks efficient invocation as Partial.

Related Hito 2 documents are [AI functionality proposal](files/07_hito2_ai/Hito2_02_Funcionalidad_IA.pdf), [18-guideline self-audit](files/07_hito2_ai/Hito2_03_Autoevaluacion_18_Guias.pdf), [AI autonomy contract](files/07_hito2_ai/Hito2_AI_Autonomy_Contract.pdf), [AI user evaluation plan](files/07_hito2_ai/Hito2_AI_User_Evaluation_Plan.pdf), and the updated [AI Usage Log](files/07_ai_usage/AI_Usage_Log.pdf).

**Supporting access:** RUT and an own password, with a separate ClaveÚnica option. Own-password recovery uses a token sent to the associated email and a new password; it does not recover or change ClaveÚnica credentials. ACC/REC and EXT-CU scenarios appear on [HD PDF pages 13-23](files/06_mockups/v2/UX2026_HD_Interfaces.pdf#page=13). External services are simulated in Figma.

**Supporting states:** CAS-00 and PRE-00 show unavailable case or requirement information without inferring removal from the list. ERR-01 explains connection failure and offers retry; this scope does not include an offline case cache or last-saved clinical data. CON-03 supports correcting a phone number while retaining other form values. These are supporting states within the defined flows, not additional product flows.
