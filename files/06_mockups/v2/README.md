# UX2026 - High-fidelity design

Current mobile interface and navigation exports from the UX2026 Figma file, captured on 6 December 2026. Interface text remains in Spanish; project documentation is in English.

- [High-fidelity interfaces (PDF)](UX2026_HD_Interfaces.pdf): 44 screen and scenario snapshots, in the original Figma export order. These preserve each frame's initial viewport; content reached by scrolling must be consulted in the interactive prototype.
- [Detailed navigation map (PDF)](UX2026_Navigation_Flows.pdf): 14 monochrome sheets covering the 44 screen/scenario views, alternatives, error context and observed returns. Solid arrows were clicked and observed; dashed branches show logical conditions opened as independent scenarios. The same map was added to `04 · Flujos` in Figma.
- [Prototype review (PDF)](UX2026_Prototype_Review.pdf): 97 recorded interaction checks, coverage, limits and two open findings. Repeated global controls were sampled rather than individually retested in every screen.
- [Editable map (SVG)](UX2026_Complete_Navigation.svg) and [interaction record (JSON)](UX2026_Navigation_Audit.json).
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

The exports preserve the reviewed Figma state. They do not imply that the open wording, navigation and spacing review items have been fixed. Simulated external services do not send messages or authenticate real credentials.

The earlier wireframes and their original evolution record remain in [v1](../v1/). Paper activity evidence remains in [sketchs](../../05_wireframes/sketchs/).

## Navigation review - 6 December 2026

[Detailed map in Figma](https://www.figma.com/design/INBm7BXRX21PXHa4WCbINh/UX2026?node-id=48-1919)

Tested access, recovery, preparation, contact save/cancel/correction, notices, FAQ routes, external entry points and contextual email returns. Error/empty-state starts demonstrate scenarios rather than validation of typed values. No live authentication, message delivery or persistence is claimed.

Open findings, with reproduction steps in the review PDF:

- **F01:** after saving contacts, CON-06 > CON-05 > Ver mis contactos returns to CON-01 and displays the old demonstration telephone.
- **F02:** on AYU-02, the visible Ocultar respuesta text did not close the answer; the question arrow worked.

These findings were documented, not corrected in the prototype. Retesting after correction and exhaustive checking of repeated global-control instances remain separate follow-up work.
