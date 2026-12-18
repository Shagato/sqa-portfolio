# Shagato | Software QA Portfolio

I’m building a QA portfolio for mid-level roles, with independent practice in manual testing, browser automation, and data validation. These three case studies show how I document expected behavior, compare it with observed results, and communicate what still needs verification.

The case studies are in private GitHub repositories. The evidence links open for reviewers with access.

## Case studies at a glance

| Project | Skills demonstrated | Key finding |
| --- | --- | --- |
| [Toolshop cart QA](https://github.com/Shagato/toolshop-cart-qa) | Manual execution, Python Playwright, defect reporting | **11 of 12 cases passed** across a full local run and a targeted retest. One UI validation issue remains open. |
| [WideWorldImporters Data QA](https://github.com/Shagato/wideworldimporters-data-qa) | SQL reconciliation, key and relationship checks, invoice arithmetic | **12 checks found zero exceptions across 603,782 rows** in four sample exports. |
| [AI-assisted return policy QA](https://github.com/Shagato/ai-assisted-qa) | Decision tables, boundary testing, Python unittest, review of AI-generated work | **15 baseline tests passed.** The suite detected both deliberately introduced deadline errors. |

## Toolshop cart QA

Start here for an example of manual testing followed by browser automation. I personally ran the three-step cart baseline and reran the quantity-change and removal checks in headed Chrome. Codex implemented and ran the expanded 12-case suite. The full run had two failures. One was a test expectation for the empty-cart message and passed on retest after correction. The other remains open. Toolshop rejected a fractional quantity with HTTP 422, but the cart field continued to display `1.5`. Whether it persisted or affected an order remains unverified.

[Test cases](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/test-cases.md) · [Execution results](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/test-results.md) · [Fractional quantity defect](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/defects/CART-BUG-01.md) · [Project status](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/status.md)

## WideWorldImporters Data QA

The audit checks order and invoice keys, parent records, date and customer consistency, quantities, and invoice line arithmetic. It uses four exports from Microsoft’s fictional wholesale sample. Codex ran the audit and recorded zero exceptions on the pinned dataset snapshot. The audit leaves fulfillment completeness and the correctness of recorded tax amounts outside its scope. My independent rerun is pending.

[Test cases](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/docs/test-cases.md) · [SQL checks](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/sql/checks.sql) · [Execution results](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/docs/results.md)

## AI-assisted return policy QA

This study exercises an explicit return policy for a fictional retailer. Codex drafted the policy and tests, implemented the reference behavior, and recorded the runs. All 15 baseline tests passed. A deliberately shortened window caused the tests to catch wrongful rejection on day 30. A deliberately extended window caused them to catch wrongful acceptance on day 31. My independent review and rerun are pending.

[Policy specification](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/return-policy.md) · [Test cases](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/test-cases.md) · [Execution results](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/test-results.md) · [AI contribution record](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/ai-contribution.md)
