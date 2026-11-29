# EcoPlan AI functional audit

Audit date: 29 November 2026. Labels below distinguish executed tests from inspection and unverified scenarios. This is an engineering audit, not a certification or an environmental measurement.

## A. Overall project status

**PARTIALLY VERIFIED** — The local prototype is usable in the exercised Chromium workflows. After fixes, 21 automated browser test groups passed with zero remaining failures in that run. A live Gemini request, physical mobile devices, Windows, and other browsers were not available for verification.

## B. Files inspected

**PASS** — Inspected the complete project: `index.html`, `styles.css`, `app.js`, `README.md`, `.gitignore`, and the optional regression script `tests/audit.cjs`. No image assets or production package dependencies are required. The HTML and linked CSS/JavaScript were loaded by Chromium, and `node --check app.js` passed. This was not a formal HTML standards-validation or full accessibility audit.

## C–E. Tests executed, passed and failed

The app was served using `python3 -m http.server 8001 --bind 0.0.0.0`; Chromium 158.0.8127.0 was driven with Playwright Core. Tests used a fresh browser context, actual UI interactions, reloads and browser storage. The `file://` launch was separately exercised in Chromium. The 21-group regression suite is reproducible as described in the README. The final run produced **21 PASS / 0 FAIL** test groups. The Gemini cases below used intercepted network responses and never contacted Gemini.

| Test | Result and evidence |
|---|---|
| Server, initial page, linked files and console | **PASS** — HTTP 200, rendered dashboard, no unexpected asset failures or uncaught page errors after fixes. The intentionally aborted simulated Gemini request was excluded from the asset-failure check. |
| Direct-file launch | **PASS** — Chromium opened `index.html` via `file://`, saved a task and retained it after reload. This is not a Windows test. |
| Dashboard demo values and score | **PASS** — Initial task counts 5 total, 2 completed, 3 pending; score 40%. Demo label, seven chart bars, three activities and “Not measured” resource savings were checked. |
| Task add / empty name | **PASS** — Added a task through the dialog; Chromium's required-field validation blocked an empty name. |
| Task edit | **PASS** — Changed title, category, priority and deadline; verified saved data and dashboard activity. |
| Complete / reopen / refresh | **PASS** — Completion updated counts to 6/3/3 and score to 50%; chart and Electricity tracker showed the change. Reopening and reloading retained pending state. |
| Task filters and deletion | **PASS** — Category and status filters and confirmed deletion worked; dashboard returned to 5/2/3. |
| Examples and cancellation | **PASS** — Assistant festival example, recommendation paper example and task-dialog cancellation were exercised. |
| Five exact requested assistant questions | **PASS** — Each was submitted without a key. Relevant category, problem analysis, actions, SDG 12 mapping, benefit, reason and assumptions were checked; no quantitative impact claim appeared in the result. This verifies the rule-based fallback only. |
| Festival scenario | **PASS** — Submitted the exact festival prompt; checked electricity, paper and water categories, SDGs, illustrative baseline/10% values, and added the selected checklist to the planner. Also verified that checklist selections remain unchanged after navigation, including after items are added. Values are hypothetical, not observed savings. |
| Recommendation engine | **PASS** — Paper, water, transport and unmatched inputs tested. The paper output included digital notices, double-sided printing, digital event registration and internal draft reuse. Problem, SDG, benefit and selection reason were present. |
| Resource inputs, calculations and comparison | **PASS** — Required and negative input validation exercised; saved values 100 kWh, 200 litres, 300 sheets and 40 kg produced 20%, respectively 20, 40, 60 and 8 units. A second period showed correct differences of −20 kWh, −20 L, −50 sheets and −5 kg. Target bounds, visual bars, period deletion and reload persistence checked. |
| Action tracker and synchronization | **PASS** — Task creation, completion, reopening and deletion were performed in the planner; tracker category counts and dashboard totals were checked against the same saved data. |
| Responsible AI | **PASS** — Navigated to the section and checked fairness, transparency, privacy, ethics and human oversight content. The festival checklist requires the user to choose and add tasks. |
| HTML injection | **PASS** — Tested an HTML/event-handler payload in task title, recommendation question and period name. It appeared as text, not an image element or executable handler. This is a targeted test, not a complete penetration test. |
| Gemini response and error handling | **PASS** — With a deliberately fake key and **intercepted** requests, validated the AI-labelled success path, failed-request fallback, and absence of the dummy key from localStorage. Reload cleared the input. These tests do not prove live API access. |
| Storage failure and drafts | **PASS** — Simulated a storage quota error; persistent warning appeared without a misleading success toast. Resource draft survived navigation and a cancellable `beforeunload` event was requested. Browser display of leave prompts varies. |
| Reset and asynchronous request | **PASS** — Cancelled and accepted reset, checked warning and saved demo data. In a separate intercepted delayed request, reset cancelled the request and prevented stale output from reappearing. |
| Two-tab task conflict | **PASS** — A task changed in another tab synchronized; saving a stale open edit displayed a warning rather than overwriting it. This does not guarantee conflict-free simultaneous writes. |
| Responsive navigation and overflow | **PASS** — Navigation and Escape-to-close were exercised at 375×667. Document-wide overflow was checked on all sections at widths 320, 375, 768 and 1440 px. Reporting tables scroll inside their card. |
| Visual inspection | **PARTIALLY VERIFIED** — Headless Chromium screenshots of desktop dashboard and mobile dashboard/navigation, resource calculator and assistant were inspected. No physical devices, zoom/accessibility combinations, or every state were visually inspected. |
| Live Gemini with a valid user key | **NOT TESTED** — No valid user-provided key was available, and the sandbox network does not permit a live Google API call. No live AI output is claimed. |
| Windows / browsers other than Chromium | **NOT TESTED** — Windows execution, Safari, Firefox, Edge and physical-device behavior were not exercised. |

## F. Bugs discovered

- **FAIL (observed before fix):** External Google Fonts request failed in the audit network, causing a console/resource error. The app had a fallback font but made an unnecessary third-party request.
- **FAIL (observed before fix):** The mobile resource page widened the document to 750 px at a 375 px viewport because grid children could not shrink around the table.
- **FAIL (observed before fix):** After adding festival checklist items, navigating away and back selected them again, making accidental duplicate additions possible.
- **PARTIALLY VERIFIED (identified in code review):** A storage-write failure toast could be immediately replaced by a success toast; unsaved resource entries were lost when navigating away; reset could allow an in-flight assistant response to return afterwards; stale tab edits could overwrite updates; the demo badge was unconditional; and matching “waste” inside “wastage” could select the wrong category.
- **PARTIALLY VERIFIED (identified in code review):** Festival examples were tied to the current editable question rather than the question that produced the result. Sidebar did not explicitly expose its expanded state or provide Escape-to-close behavior, and choosing the already-active section did not close the mobile menu.

## G. Bugs fixed and retested

**PASS** — Removed the external font dependency, constrained grid children and made the table independently scrollable, added a visible storage-failure warning, preserved unsaved resource drafts during navigation, and requested a leave warning on refresh. Added cancellation/version checks for pending assistant requests on reset or key clearing, associated results with their submitted question, synchronized cross-tab changes and guarded stale task edits, made demo labelling conditional, tightened the waste keyword, and improved mobile menu accessibility, same-section dismissal and table guidance. Checklist selections now survive navigation within the current session and added items remain unchecked unless the user selects them again. Corresponding browser regressions passed after the changes. Layout tests initially failed on mobile overflow and passed after the fix.

## H. Features that remain incomplete

**PARTIALLY VERIFIED** — The prototype has no verified real-world savings, environmental audit, cloud backup, account system or conflict-free concurrent multi-tab editing. Rule-based suggestions are keyword matches; AI may still give inaccurate or unsupported information. These are documented limitations, not silently represented as completed features.

## I. Gemini live API integration status

**NOT TESTED** — The code sends the question and instruction prompt to Google's Gemini endpoint using a user-supplied key in the request header. The implementation and UI's handling of *simulated* success/failure were exercised, but model access, Google CORS behavior, quota and live response quality remain unverified without a valid key and network access. An external failure gives a labelled rule-based result.

## J. Security and privacy findings

**PARTIALLY VERIFIED** — The key is not deliberately saved in localStorage or logged by app code; the dummy-key storage/reload behavior was tested. User-supplied task, period and recommendation text was tested against a targeted HTML injection payload. The external font request was removed. Reset asks for confirmation, and storage failure is visible. A key is still accessible to the current page and potentially malicious extensions, and is transmitted to Google on submission; restrictions, trusted devices, Google's terms and human review remain important. No comprehensive security penetration test, privacy legal review or live Google traffic inspection was performed.

## K. Visual and mobile responsiveness findings

**PARTIALLY VERIFIED** — Desktop and selected mobile screenshots were inspected in headless Chromium. The resource-table overflow was reproduced, fixed, and rerun at multiple widths. Table contents are horizontally scrollable, not squeezed into an unreadable narrow layout. Screen-reader testing, physical-device touch testing, contrast certification and other browser engines remain untested.

## L. Final readiness assessment

**PARTIALLY VERIFIED** — Ready for a classroom demonstration of local features and the clearly labelled rule-based festival scenario in the tested browser. Do not claim live Gemini or measured environmental savings based on this audit. Before evaluation, test on the actual presentation device and network, and, if desired, perform a live Gemini check with your own restricted key without recording it in screenshots or logs.
