# Changelog

## 3.0.0

### Breaking changes

- Requires Magento 2.4.6 or newer, PHP 8.1 or newer and Hyvä Theme 1.3.11 or newer. Use version 2.x for older
  versions.
- Requires `infrangible/m2-catalog-product-preselect` 3.0.
- The plugin `Plugin\CatalogProductPreselect\Helper\Data` is removed; it changed the preselection for all themes of the
  installation.

### Changed

- The default values are set before Hyvä selects them, not afterwards.
- The options in the URL are found by attribute code and by attribute ID.

### Added

- Preselection in product lists.
