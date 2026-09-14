# Exploration notes

## Main features

Observed features include login, catalogue and product details, sorting, cart operations, checkout, PDF generation, and the external About link. Successful login was tested first because it gates the main shopping journey.

## OBS-001: About and 403

1. The tester clicked About and reached https://saucelabs.com/ with 403 Forbidden.
2. Opening the URL directly produced the same result.
3. The error persisted in a different browser's private mode.
4. A phone on another network / IP also received 403.
5. With a VPN endpoint in Germany, the destination opened.
6. The About link from SauceDemo also worked with that VPN.

Conclusion: in these runs, external-site availability depended on connection conditions. Regional restrictions, IP restrictions, or other filtering are hypotheses; the root cause was not established.

Status: observation pending clarification of regional availability requirements, not one of the three confirmed training defects. This does not establish that the menu item itself is faulty.

## Additional leads

The tester also reported incorrect product images and removal problems in the catalogue under problem_user. Separate precise steps and control results were not collected, so no bug reports were created for these leads.

## Further checks

- Two-product PDF: both line items and amounts.
- Requirements for postal-code format and contact-field length and characters.
- Sorting with complete product and price sequences.
- Cart behaviour after login again, refresh, and order completion.

These items have no Passed result and are excluded from execution statistics.

## New evidence from 14 September

The [gallery](evidence-review.md) documents an additional run with Sauce Labs Backpack and alex qwerty / 11111. Price $29.99, tax $2.40, and total $32.39 match between the overview and PDF. This is a separate data set; the earlier T-shirt / alex postov run is retained. The 19 cases and statuses are unchanged because new evidence belongs to existing scenarios.
