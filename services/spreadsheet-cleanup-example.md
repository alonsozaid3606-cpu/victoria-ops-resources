# Spreadsheet cleanup: preserve the source and flag exceptions

This example uses six fictional order lines to illustrate a first pass on an existing Excel or CSV workflow. It is an example of the checks, not a downloadable Excel workbook.

### Input

| Sheet row | SKU | Order | Date | Quantity |
|---:|---|---|---|---:|
| 2 | SKU-01 | A01 | 2026-12-01 | 4 |
| 3 | SKU-01 | A01 | 2026-12-01 | 4 |
| 4 | SKU-02 | A02 | 2026-02-30 | 2 |
| 5 | SKU-03 | A03 | 2026-12-01 | (blank) |
| 6 | SKU-04 | A04 | 2026-12-01 | 0 |
| 7 | SKU-05 | A05 | 2026-12-02 | 3 |

### Expected exceptions tab

| Sheet row | What to review |
|---:|---|
| 2 | Identical duplicate |
| 3 | Identical duplicate |
| 4 | Invalid calendar date |
| 5 | Quantity is blank |

**Acceptance check:** retain all six source rows, flag both rows of the exact duplicate group, reject the impossible date and distinguish the blank quantity from the explicit zero. This sample assumes zero is valid; agree the business rule before applying it elsewhere. Fix nothing silently and keep a source-file reference if there are several input files.

[Ask about a remote pilot](improve-one-step.md). The contact form is public; do not share actual files, personal details or credentials.
