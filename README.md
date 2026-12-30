# Infrangible Catalog Product Preselect Hyvä

Preselects a variant of configurable products, as configured in `infrangible/m2-catalog-product-preselect`, in stores
with a Hyvä theme.

## How it works

- On product pages and in product lists with swatches, the options of the preselected variant are selected when the page
  is shown.
- Options in the URL (`?color=60`, `#93=60` or `#color=60`) take precedence: the variant that is preselected for them is
  selected.
- Layout changes are in `hyva_` layout handles, so stores with other themes in the same installation are not affected.
- Inline scripts are registered with the Content Security Policy of Hyvä, so the module also works with the CSP
  version of the theme.

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-catalog-product-preselect`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-product-preselect` 3.0

## Installation

```bash
composer require infrangible/m2-catalog-product-preselect-hyva
bin/magento module:enable Infrangible_CatalogProductPreselectHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Product Preselect Hyvä is licensed under the MIT License - see the LICENSE file for details.
