# Compliance Deadline Index — open dataset

Verified government-mandatory compliance deadlines (EU, UK, US), each row
with applies-to, what is due, official primary source URL and last-verified
date. Maintained by SystemLineage. Canonical live version:
https://systemlineage.com/deadlines/

Files: `deadlines.csv`, `deadlines.json` (same rows).
License: CC BY 4.0 — cite "SystemLineage Compliance Deadline Index" with a
link to https://systemlineage.com/deadlines/
Honest limits: small curated set (nearest mandates first), dates re-verified
on the date in `last_verified`; always confirm against the official source
before acting. This dataset is information, not legal advice, and does not
file or certify anything.

Machine access: read-only MCP endpoint https://app.systemlineage.com/mcp
(list_deadlines / get_deadline / search_software), iCal subscribe and an
embeddable countdown widget on the canonical page.
