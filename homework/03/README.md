---
week: 3
neptun: BY55CS
---

# Homework 03 — Usability & Accessibility Audit

**Original FigJam board:** [MoveMate – Homework 03](https://www.figma.com/board/FuJrMeBCdYtZQU8HjCzsPi/MoveMate-%E2%80%93-Homework-03?t=6vjNUyXbDKRm5xFA-6)

The supplied FigJam was opened and its content checked against the board.

## Service and task

**Service:** Magyar Telekom prepaid SIM information website for customers in Hungary.

**Target user:** A newly arrived international university student in Pécs who needs a Hungarian phone number.

**Main task:** Understand how to obtain a prepaid SIM, what documentation may be required, and where to complete the process.

## Six audit findings

| ID | Finding | Evidence and consequence | Suggested improvement |
|---|---|---|---|
| F01 | New SIM versus add-ons | SIM purchase options and package-activation buttons could be confused. | Clearly separate first SIM purchase from existing-customer add-ons. |
| F02 | Plan comparison | Similar plan cards require users to compare several data/duration/renewal details. | Provide a compact comparison table or filters. |
| F03 | Renewal clarity | One-time, no-expiry and recurring packages may be difficult to distinguish. | Label renewal types and explain them clearly. |
| F04 | Language consistency | English page includes product imagery with Hungarian text. | Provide equivalent English product text outside the images. |
| F05 | Keyboard focus visibility | Buttons were reachable with Tab, but the currently focused item was difficult to identify visually. | Use a prominent, sufficiently contrasting focus outline. |
| F06 | Color contrast | White text on a light-green Maraton card had an **estimated 1.78:1** contrast ratio derived from a screenshot. | Improve contrast to at least 4.5:1 for normal text or 3:1 for large text. |

**Accessibility references:** WCAG 2.4.7 Focus Visible (F05) and WCAG 1.4.3 Contrast (Minimum) (F06).

## Interface state review

**Observed:** Normal state with plans, pricing, descriptions and action buttons.

**Not verified:** Loading, empty, error, success, and disabled states. No activation or live error-recovery test was completed.

## Prioritization

- **High:** F06 — low text contrast, based on a screenshot estimate; live CSS verification is still recommended.
- **Medium:** F01–F05 — task separation, comparison, renewal, language consistency and keyboard focus.
- Priority is an informed severity estimate, **not** a measured rate of occurrence.

## MoveMate design implications

Use plain English and clear official sources; show task-specific document checklists; display accurate progress and next actions without implying official approval.

**Sharing:** The board was accessible to the connected Figma account; instructor access from another account has not yet been verified.
