# Mage2Expert Quantity Control – Hyvä Compatibility

Makes [Mage2Expert Quantity Control](https://magentoexpert.co.in/extensions/quantity-control.html) work on
stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features and admin settings. This module only replaces its
Luma (RequireJS / jQuery / LESS) storefront script with a plain JavaScript version and CSS compiled into
your Hyvä theme, so no RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Quantity Control](https://magentoexpert.co.in/extensions/quantity-control.html)
  (`mage2expert/module-quantity-control`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-quantity-control
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Quantity Control**:

- Increase / decrease buttons on the product page, shopping cart, wish list and
  Ship to Multiple Addresses pages (each can be switched on or off)
- Custom button labels, default minimum quantity, step and maximum quantity
- The product's own minimum / maximum sale quantity and quantity increments are respected; the
  buttons are disabled at the limits
- The product page quantity stays in sync with Hyvä's Alpine.js quantity field, and the cart buttons
  keep working after Hyvä re-renders the cart
- Works with Hyvä's Content Security Policy (strict CSP) mode

The Hyvä cart drawer shows item quantities as text (there is no quantity field to change), so the
"Mini Cart" setting has nothing to add buttons to on Hyvä. Quantities can be changed on the cart page.

## How it works

On Hyvä themes the base module's `init.phtml` is replaced by a plain JavaScript version that uses the
base module's own settings. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
