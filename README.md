# Shagato | Software QA Portfolio

**QA Engineer | Manual testing, Playwright, and SQL data validation**

Independent practice in test design, defect reporting, browser automation, and data checks. Each case study links directly to its cases, results, and limits.

**Start here.** Follow a fractional quantity from the Toolshop cart to the API rejection, then compare the input with the saved cart. [CART-BUG-01](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/defects/CART-BUG-01.md)

## Case studies at a glance

| Project | Skills demonstrated | Key finding |
| --- | --- | --- |
| [Toolshop cart QA](https://github.com/Shagato/toolshop-cart-qa) | Manual execution, Python Playwright, defect reporting | **14 of 15 cases passed** across a full local run and a targeted retest. The API kept the accepted quantity while the UI displayed the rejected edit. |
| [WideWorldImporters Data QA](https://github.com/Shagato/wideworldimporters-data-qa) | SQL reconciliation, key and relationship checks, invoice arithmetic | **12 checks found zero exceptions across 603,782 rows** in four sample exports. |
| [AI-assisted return policy QA](https://github.com/Shagato/ai-assisted-qa) | Rule precedence, boundary testing, Python unittest, regression controls | **16 baseline tests passed.** The suite detected both deliberately introduced deadline errors. |

## Toolshop cart QA

Start here for an example of manual testing followed by browser automation. I personally ran the three-step cart baseline and reran the quantity-change and removal checks in headed Chrome. Codex implemented and ran the expanded 12-case suite. In the 15-case follow-up, Codex reproduced the open defect and investigated the saved state. Toolshop rejected the fractional quantity with HTTP 422, but the cart field continued to display `1.5`. The API still showed quantity 1. Refresh restored the accepted quantity and entering 2 without a refresh succeeded. Order submission stayed outside the scope.

[Test cases](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/test-cases.md) · [Execution results](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/test-results.md) · [Fractional quantity defect](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/defects/CART-BUG-01.md) · [Project status](https://github.com/Shagato/toolshop-cart-qa/blob/main/docs/status.md)

## WideWorldImporters Data QA

The audit checks order and invoice keys, parent records, date and customer consistency, quantities, and invoice line arithmetic. It uses four exports from Microsoft’s fictional wholesale sample. Codex ran the audit and recorded zero exceptions on the pinned snapshot. Separate controls each raised exactly one exception for an orphaned invoice line, an impossible date, or a one-cent invoice extension error. The audit leaves fulfillment completeness and the correctness of recorded tax amounts outside its scope. My independent rerun is pending.

[Test cases](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/docs/test-cases.md) · [SQL checks](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/sql/checks.sql) · [Execution results](https://github.com/Shagato/wideworldimporters-data-qa/blob/main/docs/results.md)

## AI-assisted return policy QA

This study exercises an explicit return policy for a fictional retailer. Codex drafted the policy and tests, implemented the reference behavior, and recorded the runs. All 16 baseline tests passed, including the overlap where a return is expired, final sale, and already returned. A deliberately shortened window caused the tests to catch wrongful rejection on day 30. A deliberately extended window caused them to catch wrongful acceptance on day 31. My independent review and rerun are pending.

[Policy specification](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/return-policy.md) · [Test cases](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/test-cases.md) · [Execution results](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/test-results.md) · [AI contribution record](https://github.com/Shagato/ai-assisted-qa/blob/main/docs/ai-contribution.md)
