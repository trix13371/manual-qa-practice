# Test summary

## Results

- 19 documented checks.
- 16 Passed: 7 login, 3 cart, 5 checkout, and 1 PDF.
- 3 Failed under problem_user.
- 3 reports: [BUG-001](bug-reports.md#bug-001), [BUG-002](bug-reports.md#bug-002), [BUG-003](bug-reports.md#bug-003).

The main checkout journey and documented cart operations worked under standard_user. Negative login and required-field checks returned the expected errors. In the repeat run, the PDF recipient and amounts matched the input form and overview.

Under problem_user, testing reproduced the wrong product opening, inability to change sorting, and failure to add the T-shirt. The corresponding control checks worked under standard_user.

## Limitations

- Results document completed learning-project runs. Screenshots support individual overview, confirmation, PDF and jacket-page states; they do not establish the entire uninterrupted flow.
- Added 3 videos and 5 screenshots; see the [evidence inventory](../evidence/README.md). BUG-001 shows returning to the catalogue and opening the wrong product. Login and standard_user control runs are not shown in the videos.
- The new screenshot confirms Opera GX Core 135.0.5973.135, Early Access. The application build, historical repeat counts, and per-run timestamps were not recorded.
- Some original input values were not retained; suggested repeat-run data are not presented as historically observed values.
- There was no official specification. Checks establish consistency of the interface and observed behaviour, not all business rules.
- VPN investigation concerned the external About link only. The cause of 403 was not established.
- Tax of $1.28 and total of $17.27 were checked for matching values and addition, not against a tax rule.
- A two-product PDF, timestamp accuracy, actual payment, and delivery were not tested.

## Further checks

Evidence and the browser version have been added. The BUG-001 recording captures the required navigation; no additional recording is needed. The two-product PDF check remains planned. The defects have not been fixed; new recordings are repeated reproductions, not retests of fixes.

## Resume wording

Learning project: manual testing of SauceDemo. Executed and documented 19 checks covering login, cart, checkout, catalogue behaviour, and order PDF. Wrote 3 bug reports for intentional training-account defects; compared behaviour across accounts and data between the interface and generated document.

This is not commercial experience or a product release approval.

## New evidence from 14 September

The [gallery](evidence-review.md) documents an additional run with Sauce Labs Backpack and alex qwerty / 11111. Price $29.99, tax $2.40, and total $32.39 match between the overview and PDF. This is a separate data set; the earlier T-shirt / alex postov run is retained. The 19 cases and statuses are unchanged because new evidence belongs to existing scenarios.
