# Four guided demos

Original project by Aswan Alhamdani — [AswanAlhamdani.com](https://aswanalhamdani.com/)

These examples use fictional data. No payment, inventory update or calendar booking is sent to a business.

## [CatalogIQ](https://aswanalhamdani.github.io/catalogiq-shopify-toolkit/) · Investigate one discrepancy

1. Open **Inventory review** and find AT-100 at location 501.
2. Compare the 12 available units with the ERP count of 16. Open the detail to verify the identifiers.
3. Export the review plan. The proposed +4 requires a separate decision. [Compare the two sample reports](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/blob/main/comparison.json).

![Inventory review with four proposed changes](audit.jpg)

## [Shift Parts](https://aswanalhamdani.com/lab/) · Change the truck

1. Choose **Vehicle fitment**. Change the garage from Ford to Chevrolet and inspect the cart warning.
2. Start **Core deposits**. Defer the two $40 deposits and check where the $80 appears.
3. Start **ERP reconciliation**. Choose **Lost deferred deposit**. Even though the payment matches, the missing obligation blocks release.

![Shift Parts guided scenarios and truck selector](storefront.jpg)

## [ReserveFlow](https://aswanalhamdani.github.io/reserveflow-commerce-orchestration/) · Follow the money

1. Load **New reservation — complete lifecycle**. Issue the deposit invoice and simulate payment.
2. Synchronize the calendar and issue the balance against the same order.
3. Load **Calendar timeout — refund review**. Inspect the payment ledger and event audit to see why payment and booking status can differ.

![ReserveFlow reservation and payment overview](booking.jpg)

## [Commerce Lab](https://github.com/aswanalhamdani/commerce-lab) · Test ambiguous fitment

1. Download the project, extract it and open index.html.
2. In Fitment, keep the default Atlas. Select Crew and then Regular. Watch the cab rail move from unknown to confirmed to incompatible.
3. In Automation, run three batches. Compare completed jobs with the invalid record and exhausted retry.

![Commerce Lab experiments](https://raw.githubusercontent.com/aswanalhamdani/commerce-lab/main/preview.png)

[Engineering decisions](ENGINEERING.md) · [Back to profile](https://github.com/aswanalhamdani)
