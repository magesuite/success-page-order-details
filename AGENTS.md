# MageSuite_SuccessPageOrderDetails

## Overview

- Module: `MageSuite_SuccessPageOrderDetails`
- Namespace: `MageSuite\SuccessPageOrderDetails`
- Package: `creativestyle/magesuite-success-page-order-details`
- GitLab repo: `magesuite/success-page-order-details`
- Project: reusable MageSuite module (built for HAAR, HAAR-2873)
- Depends on:
  - `Magento_Sales`: order, `Magento\Sales\Block\Order\Totals` and its `order/totals.phtml` (declared)
  - `Magento_Checkout`, `Magento_Tax`, `Magento_Weee`, `Magento_Catalog`, `Magento_Directory`: used in code, not declared in `module.xml`
  - theme-creativeshop: styles and JS entry in `src/MageSuite_SuccessPageOrderDetails/` (`cs-last-order-details` BEM block)
- Admin config: MageSuite tab, section `success_page`, group `order_details`
- ACL: `MageSuite_SuccessPageOrderDetails::configure_success_page`
- Config reader: none (only `ifconfig` in layout)

## Summary

Adds a "See order details" button to the checkout success page that opens a Magento UI modal with the last order's summary: totals (core sales totals block with tax and WEEE children), shipping address and method, billing address and payment method, and ordered items with image, quantity and price incl. tax. Disabled by default and switchable per store view.

## Features

### 1. Order details modal on the success page (HAAR-2873)

- Why: success page redesign after a UX audit
- Entry: `view/frontend/layout/checkout_onepage_success.xml`, block `checkout.success.order_details` (`before="-"` in `content`) with child sections summary, shipping, payment, products; view model `ViewModel/Checkout/Success/Order.php`
- Config: `success_page/order_details/enabled`, default `0`
- Logic:
  - order comes from `Magento\Checkout\Model\Session::getLastRealOrder()`
  - modal is `Magento_Ui/js/modal/modal` triggered by `.cs-last-order-details__button`
  - shipping section is skipped for orders without shipping address (virtual/downloadable)
- Gotchas:
  - every child block repeats `ifconfig`: removing it from one leaves that section rendering even with the feature off

### 2. Totals box (HAAR-2929)

- Why: totals in the first version did not match the admin (discounts, gift cards)
- Entry: `Helper/SummaryBlockCreator.php`, called from `order-summary.phtml`
- Logic:
  - builds `Magento\Sales\Block\Order\Totals` with `tax` and `weee_ord_totals` children, template `Magento_Sales::order/totals.phtml`, so totals match the customer account order view

### 3. Item prices (HAAR-3429)

- Why: free gifts were shown at the catalog price instead of 0
- Entry: `view/frontend/templates/order-items.phtml`, `Order::formatPrice()`
- Logic:
  - price is the order item's `price_incl_tax`, not the product's price
- Gotchas:
  - `formatPrice()` uses `Magento\Framework\Pricing\Helper\Data::currency()`, which converts from base to the current display currency; the order item price is already in order currency, so a store whose display currency differs from base would show a double-converted price

## Known inaccuracies

- Templates print customer data (names, company, street, city, phone, product name, payment/shipping titles) with `@noEscape`; this violates the escaping rule (the data is the buyer's own, so the impact is self-XSS)
- `payment-info.phtml` calls `$billingAddress->getTelephone()` before the null check on `$billingAddress`
- `order-items.phtml` passes `$orderItem->getProduct()` to a method typed `ProductInterface`; a product deleted after ordering would cause a TypeError
- `module.xml` sequence lists only `Magento_Sales` (see Depends on)
- `README.md` only links to a Confluence page

## Tests

- None
