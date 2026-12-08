# Test plan and coverage

## Objective

Check the main journey from login to an order PDF and document reproducible failures exposed by the training problem account.

## Priorities

Login comes first because it gates the remaining features. Cart and checkout cover the main user journey. The PDF check verifies data transfer. Catalogue navigation and sorting were also explored under problem_user.

## Coverage

| Area | Cases | Results |
| --- | --- | --- |
| Login | AUTH-01-AUTH-07 | 7 Passed |
| Cart, standard account | CART-01-CART-03 | 3 Passed |
| Required fields and checkout | CHECKOUT-01-CHECKOUT-05 | 5 Passed |
| PDF | PDF-01 | 1 Passed |
| Product details, sorting, and cart under problem_user | CATALOG-01, SORT-01, CART-04 | 3 Failed |

## Approach

Positive and negative scenarios, empty required fields, preservation of a remaining cart item after removing another, account comparison, and exploratory testing. Comprehensive boundary-value and pairwise testing were not performed.

Some exact validation messages were recorded during exploration and then included in the documentation. This describes observed behaviour; an independent specification of validation order was unavailable.

## Out of scope

Actual payment and delivery, security, load, API, application source review, a full browser matrix, responsive layout, accessibility, PDF timestamp accuracy, tax rules, and postal-code format validation. Mobile and VPN checks were limited to the external About destination.

## Learning-cycle completion criterion

Document the main executed scenarios, describe three reproducible training defects, and state limitations. Local evidence is attached; BUG-001 navigation is confirmed on video and the two-product PDF check remains outstanding. Real testing does not require a defect quota.
