# RouteDesk — one-hour morning plan, November 10, 2026

Resume from [customer/contact bedtime checkpoint](customer-contact-requirements-2026-11-07.md#bedtime-checkpoint--2026-11-09-resume-morning-november-10).

Goal: finish and verify location-contact dates/history, then check cleaned-up dispatch screen. No new scope.

| Minutes | Work | Evidence |
|---|---|---|
| 0–15 | Fix Effective To card Update; inspect both effective date columns' actual format and behavior | No red errors; date contract confirmed |
| 15–30 | Clear tenant end date, save, reopen; test Current vs All History; verify request contacts unaffected | Blank persists; tenant returns under Current |
| 30–40 | Invalid date-range and Cancel tests; status labels only if time permits | Warning blocks invalid save; cancel does not persist |
| 40–50 | Restore Location Contacts button stacking; test dispatch navigation and contact editing | Actions open correct records |
| 50–60 | Save app; record results and source snapshot/export if available | Explicit checkpoint; no unverified publish claim |

First ask for current Effective To_DataCard2.Update and column format/behavior if not already confirmed. Existing generated formula included hour/minute controls; do not assume Date Only metadata.

Use synthetic TEST-CONTACT-001 / TEST PROPERTY – Unit 2. Do not alter customer records for testing. Studio is authoritative until exported and compared.
