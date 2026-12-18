# Shagato | Software QA Portfolio

**QA Engineer | Manual testing, Playwright, and SQL data validation**

Independent practice in test design, defect reporting, browser automation, and data checks. Each case study links directly to its cases, results, and limits.

**Start here.** Follow a fractional quantity from the Toolshop cart to the API rejection and the value that stayed visible. [CART-BUG-01](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/defects/CART-BUG-01.md)

The case studies are private on GitHub and require reviewer access.

## Case studies at a glance

| Project | Skills demonstrated | Key finding |
| --- | --- | --- |
| [Toolshop cart QA](https://github.com/Shagato/toolshop-cart-qa) | Manual execution, Python Playwright, defect reporting | **11 of 12 cases passed** across a full local run and a targeted retest. One UI validation issue remains open. |
| [WideWorldImporters Data QA](https://github.com/Shagato/wideworldimporters-data-qa) | SQL reconciliation, key and relationship checks, invoice arithmetic | **12 checks found zero exceptions across 603,782 rows** in four sample exports. |
| [AI-assisted return policy QA](https://github.com/Shagato/ai-assisted-qa) | Rule precedence, boundary testing, Python unittest, regression controls | **15 baseline tests passed.** The suite detected both deliberately introduced deadline errors. |

## Toolshop cart QA

Start here for an example of manual testing followed by browser automation. I personally ran the three-step cart baseline and reran the quantity-change and removal checks in headed Chrome. Codex implemented and ran the expanded 12-case suite. The full run had two failures. One was a test expectation for the empty-cart message and passed on retest after correction. The other remains open. Toolshop rejected a fractional quantity with HTTP 422, but the cart field continued to display `1.5`. Codex reproduced the issue in a targeted local retest. Persistence and order impact remain unverified.

[Test cases](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/test-cases.md) · [Execution results](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/test-results.md) · [Fractional quantity defect](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/defects/CART-BUG-01.md) · [Project status](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/status.md)

## WideWorldImporters Data QA

The audit checks order and invoice keys, parent records, date and customer consistency, quantities, and invoice line arithmetic. It uses four exports from Microsoft’s fictional wholesale sample. Codex ran the audit and recorded zero exceptions on the pinned snapshot. A seeded impossible date now produces a WWI-09 exception. The audit leaves fulfillment completeness and the correctness of recorded tax amounts outside its scope. My independent rerun is pending.

[Test cases](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/docs/test-cases.md) · [SQL checks](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/sql/checks.sql) · [Execution results](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/docs/results.md)

## AI-assisted return policy QA

This study exercises an explicit return policy for a fictional retailer. Codex drafted the policy and tests, implemented the reference behavior, and recorded the runs. All 15 baseline tests passed. A deliberately shortened window caused the tests to catch wrongful rejection on day 30. A deliberately extended window caused them to catch wrongful acceptance on day 31. My independent review and rerun are pending.

[Policy specification](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/return-policy.md) · [Test cases](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/test-cases.md) · [Execution results](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/test-results.md) · [AI contribution record](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/ai-contribution.md)
