# Evidence gallery - 14 September 2026

[Test cases](test-cases.md) · [Bug reports](bug-reports.md) · [All attachments](../evidence/README.md)

## Environment

Opera GX Core 135.0.5973.135, Early Access; Chromium 151.0.7922.170; Windows 11 64-bit.

![Opera GX version and operating system](../evidence/environment-opera-gx.png)

## Defects

| Report | Video | What it establishes |
| --- | --- | --- |
| [BUG-001](bug-reports.md#bug-001) | [Jacket detail page](../evidence/bug-001-wrong-product.mp4) | Return to catalogue, select Sauce Labs Backpack, open Sauce Labs Fleece Jacket |
| [BUG-002](bug-reports.md#bug-002) | [Sorting selection](../evidence/bug-002-sorting.mp4) | Selection attempts with Name (A to Z) remaining displayed |
| [BUG-003](bug-reports.md#bug-003) | [Adding the T-shirt](../evidence/bug-003-add-to-cart.mp4) | An add attempt followed by an empty cart |

The username is not displayed in the videos. The problem_user precondition and standard_user controls are documented in the test cases, but the videos do not show login or account switching.

## Checkout and PDF repeat checks

New data set: **Sauce Labs Backpack, quantity 1; alex / qwerty / 11111**. This is an additional run of CHECKOUT-04, CHECKOUT-05, and PDF-01, not a replacement for the historical Sauce Labs Bolt T-Shirt / alex postov data. Attachments do not increase the unique case count.

### Order overview

The overview shows the backpack, quantity 1, price $29.99, tax $2.40, and total $32.39. The addition is correct; the tax rate was not validated.

![Backpack order overview](../evidence/checkout-overview-2026-09-14.png)

### Order completion

Thank you for your order!, Back Home, and Generate PDF order are displayed. This demonstrates the confirmation page, not actual payment or delivery.

![Order confirmation](../evidence/checkout-complete-2026-09-14.png)

### Recipient input

![Form containing alex qwerty and postal code 11111](../evidence/checkout-recipient-2026-09-14.png)

### Order document

![Backpack order PDF](../evidence/order-pdf-2026-09-14.png)

| Field | Form / overview | PDF | Comparison |
| --- | --- | --- | --- |
| Recipient | alex qwerty | alex qwerty | Matches |
| Postal code | 11111 | 11111 | Matches |
| Product | Sauce Labs Backpack | Sauce Labs Backpack | Matches |
| Price | $29.99 | $29.99 | Matches |
| Tax | $2.40 | $2.40 | Matches |
| Total | $32.39 | $32.39 | Matches |

The additional data comparison meets expectations. A separate quantity field and PDF timestamp correctness were not checked. The two-product order check remains unexecuted.

Screenshots capture separate states, not a continuous form-to-PDF flow. Their data agree; the action sequence is documented in the test cases but is not fully established by these screenshots.
