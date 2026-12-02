# Lets Icons for PHP

The [Lets Icons](https://icon-sets.iconify.design/lets-icons/) icon set from [Iconify](https://iconify.design), as a PHP enum with every icon name, plus the set's Iconify JSON data.

> [!IMPORTANT]
> This package is generated automatically by [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets) from the [`iconify/json`](https://github.com/iconify/icon-sets) package. Do not edit it by hand. Open issues and pull requests in [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets).

Browse the icons at [icon-sets.iconify.design/lets-icons](https://icon-sets.iconify.design/lets-icons/).

## Installation

```bash
composer require iconify-set/lets-icons
```

## Usage

Each icon is a case of the string-backed `IconifySet\LetsIcons` enum. The case value is the full Iconify icon name.

```php
use IconifySet\LetsIcons;

$icon = LetsIcons::SearchDuotoneLine;

// 'lets-icons:search-duotone-line', the full Iconify icon name
$icon->value;

// LetsIcons::SearchDuotoneLine
LetsIcons::from('lets-icons:search-duotone-line');

// null
LetsIcons::tryFrom('lets-icons:not-an-icon');
```

Case names are the icon names in StudlyCase: `account-check` becomes `AccountCheck`. A part of a name that starts with a digit gets a `_` in front, so `1-2-3` becomes `_1_2_3`. The names `class` and `namespace` also get a `_` in front: `_Class` and `_Namespace`. Icon aliases have their own cases, so the enum can have more cases than the icon count below.

Cases for icons that Iconify has hidden are marked `@deprecated`. They still render, but Iconify no longer lists them.

## Using it with Laravel Iconify API

This package works on its own. The enum and the JSON data need no other package.

To render these icons in a Laravel app, install it alongside [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api). That package serves Iconify icons from your Laravel app to Iconify's on-demand icon components, and renders icons inline as SVG in Blade views and PHP. It reads the icon data from this package, so your app does not need Iconify's npm icon sets. See its README for setup.

## Icon set details

| | |
|---|---|
| Iconify prefix | `lets-icons` |
| Icons | 1,528 |
| Deprecated icons | 16 (hidden by Iconify, still rendered) |
| Author | [Leonid Tsvetkov](https://www.figma.com/community/file/886554014393250663) |
| License | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (`CC-BY-4.0`) |
| Category | UI 24px |
| Grid height | 24px |
| Colors | Monotone (uses `currentColor`) |
| Tags | Has Padding, Uses Stroke |

## Included files

| Path | Contents |
|---|---|
| `src/LetsIcons.php` | The `IconifySet\LetsIcons` enum |
| `icons.json` | The full Iconify JSON for the set: icons, aliases and SVG bodies |
| `info.json` | The set's prefix and info, as in the npm package |
| `metadata.json` | Categories, themes, prefixes and suffixes |

## License

The icons are made by [Leonid Tsvetkov](https://www.figma.com/community/file/886554014393250663) and licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (`CC-BY-4.0`). The same license applies to this package.
