# Manual testing of SauceDemo

This project documents my first manual testing cycle for a demo shop: exploring the interface, defining checks, comparing expected and actual behaviour, and reporting defects.

## Tested scope

Login, adding and removing products, required checkout fields, order overview and confirmation, and order PDF data. Intentional defects were investigated with problem_user and compared against standard_user.

There are 19 documented checks: 16 Passed and 3 Failed, linked to 3 training bug reports. Control runs with standard_user and the PDF repeat run are part of their respective cases, not additional test counts.

## Environment and reproducibility

- Application: https://www.saucedemo.com/
- OS: Windows 11 64-bit.
- Browser: Opera GX, Core 135.0.5973.135, Early Access; confirmed by a screenshot supplied on 14 September 2026.
- Chromium version reported by the tester: 151.0.7922.170.
- Main account: standard_user; additional accounts: locked_out_user and problem_user.
- Demo password: secret_sauce, published on the demo login page.
- Application build / commit SHA: not recorded.
- The historical PDF displays 10 September 2026; the new evidence set is from 14 September. Exact timestamps for the other executions were not recorded individually.

Before repeating the tests, verify that the site and demo accounts are available. Log in through the login form. Restore each case's preconditions: log out of the previous account, clear relevant fields, and remove unwanted cart items. Some historical input values were not retained; cases identify those gaps separately from suggested repeat-run data.

## Interpreting results

Actual results come from the tester's reports. Passed means the documented expectation was met in that scenario, not that the application is defect-free. Failed means a mismatch, including intentional defects exposed by training accounts.

No official requirements specification was used. Expectations came from user-action semantics, prior interface exploration, and comparison with standard_user. This particularly limits conclusions about regional availability, postal-code validation, tax rates, and required PDF contents.

## Artifacts

- [Plan and coverage](test-plan.md)
- [Test cases and results](test-cases.md)
- [Three bug reports](bug-reports.md)
- [Test summary](test-summary.md)
- [Exploration notes](exploration.md)
- [Evidence inventory](../evidence/README.md)

## Skills demonstrated

Writing reproducible steps, choosing positive and negative checks, checking required fields, comparing data across pages and a PDF, isolating account-specific behaviour, and separating observations from hypotheses.

I executed these checks while learning. This project does not contain automated, API, or load tests.
