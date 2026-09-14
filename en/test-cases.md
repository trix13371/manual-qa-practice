# Test cases and results

This register documents checks executed by the tester, not a fresh run during document preparation. See [README](README.md) for the shared environment and limitations. Logging in as a named demo account uses secret_sauce.

| ID | Check | Status | Defect |
| --- | --- | --- | --- |
| [AUTH-01](#auth-01) | Successful login | Passed | — |
| [AUTH-02](#auth-02) | Valid username and invalid password | Passed | — |
| [AUTH-03](#auth-03) | Both login fields are empty | Passed | — |
| [AUTH-04](#auth-04) | Password is missing | Passed | — |
| [AUTH-05](#auth-05) | Username is missing | Passed | — |
| [AUTH-06](#auth-06) | Locked-out user login | Passed | — |
| [AUTH-07](#auth-07) | Invalid username and demo password | Passed | — |
| [CART-01](#cart-01) | Add one product | Passed | — |
| [CART-02](#cart-02) | Remove the only cart item | Passed | — |
| [CART-03](#cart-03) | Remove one of two different cart items | Passed | — |
| [CHECKOUT-01](#checkout-01) | All checkout contact fields are empty | Passed | — |
| [CHECKOUT-02](#checkout-02) | Only the first name is filled | Passed | — |
| [CHECKOUT-03](#checkout-03) | Postal code is missing | Passed | — |
| [CHECKOUT-04](#checkout-04) | Proceed to the order overview | Passed | — |
| [CHECKOUT-05](#checkout-05) | Complete an order | Passed | — |
| [PDF-01](#pdf-01) | Order PDF: recipient, product, and totals | Passed | — |
| [CATALOG-01](#catalog-01) | Open the selected product under problem_user | Failed | [BUG-001](bug-reports.md#bug-001) |
| [SORT-01](#sort-01) | Select ascending price sorting | Failed | [BUG-002](bug-reports.md#bug-002) |
| [CART-04](#cart-04) | Add the T-shirt under problem_user | Failed | [BUG-003](bug-reports.md#bug-003) |

<a id="auth-01"></a>

## AUTH-01: Successful login

Status: **Passed**.

**Preconditions:** Logged out; the login page is open.

**Test data:** Username: standard_user; password: secret_sauce.

**Steps:** Enter the credentials and click Login.

**Expected result:** The product catalogue opens and product cards are visible.

**Actual result:** The tester confirmed navigation to the catalogue and visible product cards.


<a id="auth-02"></a>

## AUTH-02: Valid username and invalid password

Status: **Passed**.

**Preconditions:** Logged out; the login page is open.

**Test data:** Username: standard_user; password: xd111.

**Steps:** Enter the credentials and click Login.

**Expected result:** Login is rejected; the login page remains open and an invalid-credentials error is displayed.

**Actual result:** Displayed: 'Epic sadface: Username and password do not match any user in this service'. The tester remained on the login page.


<a id="auth-03"></a>

## AUTH-03: Both login fields are empty

Status: **Passed**.

**Preconditions:** Logged out. Both fields are empty, including any autofilled values.

**Test data:** Username: empty; Password: empty.

**Steps:** Click Login.

**Expected result:** Login is rejected and a required-username message is displayed.

**Actual result:** Displayed: 'Epic sadface: Username is required'. The tester confirmed the expected behaviour.


<a id="auth-04"></a>

## AUTH-04: Password is missing

Status: **Passed**.

**Preconditions:** Logged out; the login form is open.

**Test data:** Non-empty username; empty password. The exact username was not recorded; use standard_user for a repeat run.

**Steps:** Fill in Username only and click Login.

**Expected result:** Login is rejected and a required-password message is displayed.

**Actual result:** The tester reported a required-password message. Its exact wording was not retained.


<a id="auth-05"></a>

## AUTH-05: Username is missing

Status: **Passed**.

**Preconditions:** Logged out; the login form is open.

**Test data:** Empty username; non-empty password. The exact password was not recorded; use secret_sauce for a repeat run.

**Steps:** Fill in Password only and click Login.

**Expected result:** Login is rejected and a required-username message is displayed.

**Actual result:** Displayed: 'Epic sadface: Username is required'. The tester confirmed the expected result.


<a id="auth-06"></a>

## AUTH-06: Locked-out user login

Status: **Passed**.

**Preconditions:** Logged out; the login form is open.

**Test data:** Username: locked_out_user; password: secret_sauce.

**Steps:** Enter the credentials and click Login.

**Expected result:** Login is rejected with an account-lockout message.

**Actual result:** Displayed: 'Epic sadface: Sorry, this user has been locked out.'.


<a id="auth-07"></a>

## AUTH-07: Invalid username and demo password

Status: **Passed**.

**Preconditions:** Logged out; the login form is open.

**Test data:** Username: xdddd1; password: secret_sauce.

**Steps:** Enter the credentials and click Login.

**Expected result:** Login is rejected with an invalid-credentials message.

**Actual result:** Displayed: 'Epic sadface: Username and password do not match any user in this service'.


<a id="cart-01"></a>

## CART-01: Add one product

Status: **Passed**.

**Preconditions:** Logged in as standard_user; the catalogue is open and the cart is empty.

**Test data:** Sauce Labs Bolt T-Shirt.

**Steps:** Click Add to cart for the product, then open the cart.

**Expected result:** The cart contains only the selected product, quantity 1, with the catalogue price.

**Actual result:** The tester confirmed matching product name, quantity, and price.


<a id="cart-02"></a>

## CART-02: Remove the only cart item

Status: **Passed**.

**Preconditions:** Logged in as standard_user; the cart contains only one Sauce Labs Bolt T-Shirt.

**Test data:** Sauce Labs Bolt T-Shirt.

**Steps:** Open the cart and click Remove for the T-shirt.

**Expected result:** The item disappears, the cart is empty, and the numeric cart badge disappears.

**Actual result:** The tester confirmed the expected behaviour.


<a id="cart-03"></a>

## CART-03: Remove one of two different cart items

Status: **Passed**.

**Preconditions:** Logged in as standard_user; the cart contains one of each listed product.

**Test data:** Sauce Labs Bolt T-Shirt; Sauce Labs Backpack.

**Steps:** Open the cart and click Remove for Sauce Labs Backpack.

**Expected result:** The backpack disappears; the T-shirt retains its price and quantity 1; the cart badge reads 1.

**Actual result:** The tester confirmed the expected behaviour.


<a id="checkout-01"></a>

## CHECKOUT-01: All checkout contact fields are empty

Status: **Passed**.

**Preconditions:** Logged in as standard_user; the cart contains a product and Checkout: Your Information is open.

**Test data:** First Name, Last Name, Zip/Postal Code: empty. The original product was not recorded; use Sauce Labs Bolt T-Shirt for a repeat run.

**Steps:** Ensure all three fields are empty and click Continue.

**Expected result:** Checkout progression is rejected with a required-first-name message.

**Actual result:** Displayed: 'Error: First Name is required'.


<a id="checkout-02"></a>

## CHECKOUT-02: Only the first name is filled

Status: **Passed**.

**Preconditions:** The checkout information form is open under standard_user with a non-empty cart.

**Test data:** First Name: non-empty; Last Name and Zip/Postal Code: empty. The exact name was not recorded; use alex for a repeat run.

**Steps:** Fill in First Name only and click Continue.

**Expected result:** Progression is rejected with a required-last-name message.

**Actual result:** Displayed: 'Error: Last Name is required'.


<a id="checkout-03"></a>

## CHECKOUT-03: Postal code is missing

Status: **Passed**.

**Preconditions:** The checkout information form is open under standard_user with a non-empty cart.

**Test data:** First Name and Last Name: non-empty; Zip/Postal Code: empty. Exact names were not recorded; use alex / postov for a repeat run.

**Steps:** Fill in the names, leave the postal code empty, and click Continue.

**Expected result:** Progression is rejected with a required-postal-code message.

**Actual result:** Displayed: 'Error: Postal Code is required'.


<a id="checkout-04"></a>

## CHECKOUT-04: Proceed to the order overview

Status: **Passed**.

**Preconditions:** Logged in as standard_user; the cart contains only one Sauce Labs Bolt T-Shirt.

**Test data:** For repeat runs: alex / postov / 11111. An earlier draft used portov; the exact surname in the first run is unconfirmed.

**Steps:** Open the cart, click Checkout, fill in the contact fields, and click Continue.

**Expected result:** The overview displays the selected product, quantity, price, tax, and total.

**Actual result:** A conversation screenshot shows the T-shirt, quantity 1, price $15.99, tax $1.28, and total $17.27. Addition was checked; the tax rate was not validated.


<a id="checkout-05"></a>

## CHECKOUT-05: Complete an order

Status: **Passed**.

**Preconditions:** The order overview for Sauce Labs Bolt T-Shirt is open under standard_user.

**Test data:** Sauce Labs Bolt T-Shirt, quantity 1.

**Steps:** Click Finish.

**Expected result:** The confirmation page displays a thank-you message, Back Home, and Generate PDF order. This expectation comes from prior exploration of the tested site version.

**Actual result:** A conversation screenshot shows 'Thank you for your order!' and both buttons. Actual payment and delivery were not tested.


<a id="pdf-01"></a>

## PDF-01: Order PDF: recipient, product, and totals

Status: **Passed**.

**Preconditions:** An order for one Sauce Labs Bolt T-Shirt is complete; the confirmation page is open. Form and overview details are retained for comparison.

**Test data:** Confirmed repeat run: alex / postov / 11111; product $15.99; tax $1.28; total $17.27.

**Steps:** Click Generate PDF order, open the resulting PDF, and compare the recipient, postal code, product, and amounts against the form and overview.

**Expected result:** The PDF opens; recipient details, product, price, tax, and total match the order.

**Actual result:** Form and PDF screenshots show alex postov / 11111 and matching product and amounts. The draft's portov/postov discrepancy was not reproduced. Timestamp accuracy and a separate quantity field are not included in the Passed verdict.


<a id="catalog-01"></a>

## CATALOG-01: Open the selected product under problem_user

Status: **Failed** · [BUG-001](bug-reports.md#bug-001).

**Preconditions:** Logged in as problem_user; the catalogue is open.

**Test data:** Sauce Labs Backpack.

**Steps:** Click the backpack name and inspect the detail page. Return and repeat via its image. Compare both paths under standard_user.

**Expected result:** Both paths open the Sauce Labs Backpack detail page.

**Actual result:** Both paths under problem_user open Sauce Labs Fleece Jacket. The tester confirmed correct behaviour under standard_user; a jacket-page screenshot was provided in the conversation.


<a id="sort-01"></a>

## SORT-01: Select ascending price sorting

Status: **Failed** · [BUG-002](bug-reports.md#bug-002).

**Preconditions:** Logged in as problem_user; the catalogue is open with Name (A to Z) selected.

**Test data:** Price (low to high).

**Steps:** Open the sorting list, click Price (low to high), and inspect the selected value and product order. Repeat under standard_user.

**Expected result:** Price (low to high) is selected and prices are in non-decreasing order.

**Actual result:** The tester reported that the list opens but selecting another option fails: Name (A to Z) remains selected. Selection works under standard_user. The full price sequence was not recorded.


<a id="cart-04"></a>

## CART-04: Add the T-shirt under problem_user

Status: **Failed** · [BUG-003](bug-reports.md#bug-003).

**Preconditions:** Logged in as problem_user; the catalogue is open and Sauce Labs Bolt T-Shirt is not in the cart. Start repeat runs with an empty cart.

**Test data:** Sauce Labs Bolt T-Shirt.

**Steps:** Click Add to cart for the T-shirt, open the cart, and check its contents. Repeat under standard_user with the same initial conditions.

**Expected result:** The T-shirt is added and appears in the cart.

**Actual result:** The tester reported no visible response and separately confirmed that the T-shirt was absent from the cart. Adding it works under standard_user.

## Planned, not executed

An order PDF containing two different products. This check is not included in the 19 executed cases and has no Passed result. Both line items and amounts must be compared against the order overview.

## Additional evidence

- [Overview, confirmation, recipient form, and PDF](evidence-review.md): repeats of CHECKOUT-04, CHECKOUT-05, and PDF-01 using Sauce Labs Backpack, alex qwerty / 11111, and $29.99 + $2.40 = $32.39. The original T-shirt run above is retained separately.
- [CATALOG-01: selecting the backpack opens the jacket](../evidence/bug-001-wrong-product.mp4); navigation is visible.
- [SORT-01: sorting selection attempts](../evidence/bug-002-sorting.mp4).
- [CART-04: add attempt followed by an empty cart](../evidence/bug-003-add-to-cart.mp4).

These are evidence and repeat runs of existing scenarios, not new cases. The username is not visible in the new media; account and control-run details come from the tester's reports.
