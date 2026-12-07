# UX2026 - High-fidelity design

Current mobile interface and navigation exports from the UX2026 Figma file, captured on 6 December 2026. Interface text remains in Spanish; project documentation is in English.

- [High-fidelity interfaces (PDF)](UX2026_HD_Interfaces.pdf): 45 screen and scenario snapshots, in the Figma export order. The added page is CON-07, the communication-channel view for the updated-contact scenario. These preserve each frame's initial viewport; scrolling remains available in the interactive prototype.
- [Detailed navigation map (PDF)](UX2026_Navigation_Flows.pdf): 14 monochrome sheets covering 45 screen/scenario views, alternatives, error context and observed returns. Solid arrows are observed routes; dashed branches identify logical conditions opened as independent scenarios. The current map is on `04 · Flujos` in Figma.
- [Prototype review (PDF)](UX2026_Prototype_Review.pdf): 115 recorded checks (97 baseline and 18 follow-up), coverage and limits. The two earlier findings F01/F02 are corrected and retested. Shared navigation was retested in representative sections, not every visual duplicate.
- [Editable map (SVG)](UX2026_Complete_Navigation.svg) and [interaction record (JSON)](UX2026_Navigation_Audit.json), including follow-up checks and the prior finding history.
- [Original navigation overview (PDF)](UX2026_Navigation_Overview.pdf): preserved direct export of the earlier flow guide and prototype launchers.
- [Design evolution (PDF)](UX2026_Design_Evolution.pdf): six pages comparing the paper activity, monochrome wireframes and current HD proposal, with reasons for the documented changes.

[Design file](https://www.figma.com/design/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=6-60) · [Interactive prototype](https://www.figma.com/proto/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=8-187&page-id=6%3A60&starting-point-node-id=8%3A2&scaling=scale-down&content-scaling=fixed&show-proto-sidebar=1)

## Export order

| PDF pages | Content |
| --- | --- |
| 1-12 | Home, case, preparation, requirement details, unavailable information and connection failure. |
| 13-23 | Own-password access, recovery, validation errors and simulated ClaveÚnica outcomes. |
| 24-27 | Notices and general, ready and urgent notice details. |
| 28-32 | Profile, contact editing, validation, saved changes and communication channels. |
| 33-36 | Help, confirmed-requirement explanation and external email simulation. |
| 37-39 | External email, SMS and WhatsApp notification simulations. |
| 40-44 | Other FAQ answers, updated profile and ready/urgent case states. |
| 45 | CON-07 · communication channels for the updated-contact scenario. |

## Navigation review - 6 December 2026

[Current detailed map in Figma](https://www.figma.com/design/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=50-2916)

The audit separates 97 baseline checks from 18 follow-up checks. F01: after saving a contact, CON-06 opens CON-07; “Ver mis contactos”, header back, profile and Escape return to CON-06 with the updated demonstration number. This is a scoped fixed-state path; Figma does not implement persistent contact storage. F02: clicking the visible “Ocultar respuesta” label on AYU-02 now returns to AYU-01.

Shared navigation was retested from Inicio, Mi caso, Avisos, Ayuda, Perfil and communication channels. It reached the expected destinations in these representative sections. The review does not claim every visual duplicate was independently retested. Error and empty-state screens remain independent scenarios, not validation of entered values. External services are simulated; no real authentication, message delivery or persistent case data is implemented.

The earlier wireframes and their original evolution record remain in [v1](../v1/). Paper activity evidence remains in [sketchs](../../05_wireframes/sketchs/).
