# Training bug reports

Shared environment: Windows 11 64-bit, Opera GX Core 135.0.5973.135 (Early Access; version confirmed by the new screenshot), Chromium 151.0.7922.170. Application: https://www.saucedemo.com/. Demo account password: secret_sauce. State: reproduced by the tester; no fix or retest has taken place. Reports were not submitted to an external tracker.

These are intentional training defects exposed by problem_user. Fix priority and severity were not agreed or assigned. Comparison with standard_user is not a substitute for an official specification.

<a id="bug-001"></a>

## BUG-001: [problem_user] Sauce Labs Backpack opens Sauce Labs Fleece Jacket

Related test: [CATALOG-01](test-cases.md#catalog-01).

### Preconditions

Logged in as problem_user; the product catalogue is open.

### Steps to reproduce

1. Find Sauce Labs Backpack.
2. Click its product name.
3. Inspect the name and description on the resulting detail page.

### Expected result

The Sauce Labs Backpack detail page opens with the selected backpack's description.

### Actual result

The Sauce Labs Fleece Jacket detail page opens.

### Notes and control check

Clicking the backpack image produces the same result. The tester checked both paths under standard_user: the backpack opens correctly. The exact repeat count was not recorded.

### Evidence

[BUG-001 video](../evidence/bug-001-wrong-product.mp4).


<a id="bug-002"></a>

## BUG-002: [problem_user] Cannot select Price (low to high) in the catalogue

Related test: [SORT-01](test-cases.md#sort-01).

### Preconditions

Logged in as problem_user; the catalogue is open with Name (A to Z) selected.

### Steps to reproduce

1. Open the sorting list at the top right of the catalogue.
2. Click Price (low to high).
3. Inspect the selected value.

### Expected result

Price (low to high) is selected and products appear in non-decreasing price order.

### Actual result

The list opens, but selecting a different option fails: Name (A to Z) remains selected.

### Notes and control check

The tester reported that other options also cannot be selected. Selection works under standard_user. The full price order was not recorded. Whether the element is technically disabled or its event handler is faulty was not established.

### Evidence

[BUG-002 video](../evidence/bug-002-sorting.mp4).


<a id="bug-003"></a>

## BUG-003: [problem_user] Sauce Labs Bolt T-Shirt is not added to the cart

Related test: [CART-04](test-cases.md#cart-04).

### Preconditions

Logged in as problem_user; the catalogue is open and the T-shirt is not in the cart. Use an empty cart for repeat runs.

### Steps to reproduce

1. Find Sauce Labs Bolt T-Shirt in the catalogue.
2. Click Add to cart on its card.
3. Open the cart using the top-right icon.
4. Check whether the T-shirt is present.

### Expected result

The cart contains Sauce Labs Bolt T-Shirt, quantity 1.

### Actual result

There is no visible response to Add to cart. The tester separately inspected the cart and confirmed that the T-shirt was absent.

### Notes and control check

The same product can be added under standard_user. The button's technical clickability was not examined; the report describes the visible effect. The historical run did not establish whether all other products were initially absent.

### Evidence

[BUG-003 video](../evidence/bug-003-add-to-cart.mp4).
