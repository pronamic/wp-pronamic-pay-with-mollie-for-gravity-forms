=== Pronamic Pay with Mollie for Gravity Forms ===
Contributors: pronamic
Tags: pronamic, pay, mollie, gravity, gravityforms
Requires at least: 6.8
Tested up to: 7.2
Requires PHP: 8.3
Stable tag: 1.17.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Connect Mollie to Gravity Forms with Pronamic Pay. This free plugin is all that you need to start selling with Gravity Forms.

== Description ==

[Pronamic Pay](https://www.pronamicpay.com/) · [Pronamic](https://www.pronamic.eu/) · [GitHub](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms)

The installation is as easy as creating a form. Just add your form fields, choose a payment amount and add a list of the available payment methods from Mollie. You can choose which payment methods you want to embed in your form.

https://youtu.be/pZk1EFN8vv8

### Features

This plugin is developed from the idea that online payments should be easy. Some of the features:

- Easy install
- Support for most major payment methods
- Payment status pages
- Automatic payment status updates via Mollie webhooks and the WordPress REST API
- High quality support
- Built by Pronamic

### Recurring payments

Pronamic Pay with Mollie for Gravity Forms supports recurring payments. Set your custom schedule like, a week, month or year to receive automatic payments. If you want to sell subscriptions or receive recurring donations this could be the great solution for you. You can also set subscription renewal notification for the recurring payments, which will be send one week before the next payment.

### Pronamic Pay Premium

With a Pronamic Pay Premium license, you get access to exceptional support and a range of exclusive benefits that take your payment experience to the next level.

#### Premium support

- **Fast and expert help** from our team of specialists.
- **Priority treatment** for your support tickets.

#### Premium add-ons

- **Pronamic Pay Fundraising Add-On**
  Easily create online fundraising and crowdfunding campaigns.
- **Pronamic Pay Notification Add-On**
  Set up extensive notifications for payers and administrators.
- **Pronamic Pay WP All Export Add-On**
  Export all your payment data with a few clicks.

And much more!

Discover all the benefits of Pronamic Pay Premium at [https://www.pronamicpay.com/](https://www.pronamicpay.com/).

**Upgrade to Pronamic Pay Premium now and take advantage of all the benefits!**

== Installation ==

1. To install this plugin you can follow the WordPress documentation section "[Installing Plugins](https://wordpress.org/documentation/article/manage-plugins/#installing-plugins-1)".
2. After installation, you can follow the manual "[How to link Pronamic Pay to Gravity Forms](https://www.pronamicpay.com/en/manuals/how-to-connect-pronamic-pay-to-gravity-forms/)".

== Screenshots ==

1. Payment Gateway Configurations
2. Edit Payment Gateway Configuration
3. Gravity Forms Payment Form Editor
4. Gravity Forms Payment Feed
5. Gravity Forms Payment Form

== Changelog ==

<!-- Start changelog -->

### [Unreleased]

### [1.17.0] - 2026-12-28

#### Changed

- Gravity Forms: changed the markup of the icon display modes of the payment method and issuer fields to the Gravity Forms choice markup and moved the inline styles to a stylesheet. Custom CSS for `.gfield_radio li` may need to be adjusted.
- Gravity Forms: the first payment method is now selected by default in the icon display modes, unless the field has a placeholder.

#### Fixed

- Fixed translations being loaded before `init` by the Mollie manual URL ([pronamic/wp-pay-core#201](https://github.com/pronamic/wp-pay-core/issues/201)).
- Gravity Forms: fixed translations being loaded before `init` on the form admin pages by the payment method and issuer fields. ([pronamic/wp-pronamic-pay-gravityforms#76](https://github.com/pronamic/wp-pronamic-pay-gravityforms/issues/76))
- Gravity Forms: fixed the layout, keyboard accessibility and selected state of the icon display modes of the payment method and issuer fields. ([pronamic/wp-pronamic-pay-gravityforms#77](https://github.com/pronamic/wp-pronamic-pay-gravityforms/issues/77))
- Gravity Forms: fixed no payment being started for submissions through `admin-ajax.php` and `admin-post.php`. ([pronamic/wp-pronamic-pay-gravityforms#80](https://github.com/pronamic/wp-pronamic-pay-gravityforms/issues/80))
- Mollie: fixed payments being aborted when linking the Mollie customer to a WordPress user fails, the failure is now added as a payment note. ([pronamic/wp-pronamic-pay-mollie#117](https://github.com/pronamic/wp-pronamic-pay-mollie/issues/117))

#### Composer

- Changed `wp-pay-extensions/gravityforms` from `v4.14.0` to `v4.15.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.15.0
- Changed `wp-pay-gateways/mollie` from `v4.22.0` to `v4.22.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.22.1

Full set of changes: [`1.16.1...1.17.0`][1.17.0]

[1.17.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.16.1...v1.17.0

### [1.16.1] - 2026-12-23

#### Changed

- Removed the `load_plugin_textdomain()` call, WordPress loads the translations automatically.
- Updated the PayPal and Triodos Bank logos to their new branding.
- The plugin package is considerably smaller, because the Triodos Bank card background no longer contains a 2.2 MB image.

#### Composer

- Changed `wp-pay/core` from `v4.35.0` to `v4.37.1`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.37.1
- Changed `pronamic/wp-pay-logos` from `v2.3.2` to `v2.3.4`.
	Release notes: https://github.com/pronamic/wp-pay-logos/releases/tag/v2.3.4

Full set of changes: [`1.16.0...1.16.1`][1.16.1]

[1.16.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.16.0...v1.16.1

### [1.16.0] - 2026-11-18

#### Changed

- Raised the minimum required WordPress version from 5.9 to 6.8, in line with the Pronamic Pay Gravity Forms extension.
- Limited the "Send Notifications Delay" setting to payment feeds that already delay notifications, in preparation for its removal in favour of notification events.
- The build now replaces text domains with `solvebeam/wp-text-domain-replacer` and also covers `pronamic-datetime`, `pronamic-pay-gravity-forms` and `pronamic-pay-mollie`, so these strings are part of the plugin translations.
- Updated the translation files and completed the German, French and Dutch translations.

#### Fixed

- Fixed the position of the merge tag selector in the payment feed settings and renamed "Available tags" to "Frequently used tags".

#### Composer

- Changed `wp-pay-extensions/gravityforms` from `v4.13.3` to `v4.14.0`. Changed the text domain to `pronamic-pay-gravity-forms`, moved the admin assets to `assets/dist` and changed most hook callbacks to first-class callables. Code that removes these callbacks with an array callable no longer works.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.14.0

Full set of changes: [`1.15.0...1.16.0`][1.16.0]

[1.16.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.15.0...v1.16.0

### [1.15.0] - 2026-11-04

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.23` to `v6.0.3`. Jetpack Autoloader 6 only raises its minimum PHP version to 7.4. Version 6.0.3 hardens path handling.
	Release notes: https://github.com/Automattic/jetpack-autoloader/blob/v6.0.3/CHANGELOG.md
- Changed `giggsey/libphonenumber-for-php-lite` from `9.0.41` to `9.0.42`. Updated phone number metadata for several regions.
	Release notes: https://github.com/giggsey/libphonenumber-for-php-lite/releases/tag/9.0.42
- Changed `justinrainbow/json-schema` from `5.3.4` to `6.14.0`. New major version of the JSON Schema validator, now required by the Mollie, PayPal and Rabo Smart Pay gateways. An unresolvable `$ref` now throws instead of passing silently.
	Release notes: https://github.com/jsonrainbow/json-schema/releases/tag/6.0.0
	Release notes: https://github.com/jsonrainbow/json-schema/releases/tag/6.14.0
- Added `marc-mabe/php-enum` `v4.7.2`. New dependency of `justinrainbow/json-schema` 6.
	Release notes: https://github.com/marc-mabe/php-enum/releases/tag/v4.7.2
- Changed `symfony/polyfill-mbstring` from `v1.43.0` to `v1.43.3`. Fixed `mb_strwidth()`, UCS-2 and `MB_CASE_TITLE` behaviour to match ext/mbstring.
	Release notes: https://github.com/symfony/polyfill-mbstring/releases/tag/v1.43.3
- Changed `wp-pay-extensions/gravityforms` from `v4.13.2` to `v4.13.3`. Allowed Jetpack Autoloader 6.x.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.13.3
- Changed `wp-pay-gateways/mollie` from `v4.21.0` to `v4.22.0`. Allowed Jetpack Autoloader 6.x and now requires `justinrainbow/json-schema` `^6.8`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.22.0

Full set of changes: [`1.14.2...1.15.0`][1.15.0]

[1.15.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.14.2...v1.15.0

### [1.14.2] - 2026-11-02

#### Changed

- Simplified the checks for the legacy Gravity Forms admin and user notification methods.
- Updated the build script to the latest SolveBeam plugin boilerplate; the build now also generates `.mo` translation files.

#### Composer

- Changed `wp-pay-extensions/gravityforms` from `v4.13.1` to `v4.13.2`.
	Simplified the legacy Gravity Forms notification method checks using `method_exists()` and tested against Gravity Forms 3.2.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.13.2

Full set of changes: [`1.14.1...1.14.2`][1.14.2]

[1.14.2]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.14.1...v1.14.2

### [1.14.1] - 2026-10-21

#### Fixed

- Fixed compatibility with Gravity Forms 3.1.3.4.

#### Composer

- Changed `wp-pay-extensions/gravityforms` from `v4.13.0` to `v4.13.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.13.1

Full set of changes: [`1.14.0...1.14.1`][1.14.1]

[1.14.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.14.0...v1.14.1

### [1.14.0] - 2026-09-28

#### Changed

- Raised the minimum required PHP version from 8.2 to 8.3.
- Tested up to WordPress 7.1.

#### Composer

- Changed `php` from `>=8.2` to `>=8.3`.
- Changed `automattic/jetpack-autoloader` from `v5.0.21` to `v5.0.23`.
	Honors, and subsequently stops applying, the root package's `exclude-from-classmap` setting when generating the Jetpack class map.
	Changelog: https://github.com/Automattic/jetpack-autoloader/blob/v5.0.23/CHANGELOG.md
- Changed `giggsey/libphonenumber-for-php-lite` from `9.0.35` to `9.0.40`.
	Updated phone number metadata and a formatting fix for numbers created with raw input.
	Release notes: https://github.com/giggsey/libphonenumber-for-php-lite/releases/tag/9.0.40
- Changed `pronamic/wp-mollie` from `v1.10.1` to `v2.0.0`.
	Breaking: the `due_date` property moved from `PaymentRequest` to `BankTransferPaymentRequest`, since Mollie only supports due dates for bank transfer payments.
	Release notes: https://github.com/pronamic/wp-mollie/releases/tag/v2.0.0
- Changed `pronamic/wp-money` from `2.4.5` to `2.5.0`.
	Adds an optional currency argument to `Parser::parse()`, allowing amounts in currencies other than EUR.
	Release notes: https://github.com/pronamic/wp-money/releases/tag/v2.5.0
- Changed `woocommerce/action-scheduler` from `4.0.0` to `4.2.0`.
	Fixes a lock that could get stuck, atomic unique action inserts, fewer SQL queries on the admin page and hardening against object-injection when reading stored schedules.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/4.1.0, https://github.com/woocommerce/action-scheduler/releases/tag/4.2.0
- Changed `wp-pay-gateways/mollie` from `v4.20.0` to `v4.21.0`.
	Uses a bank transfer payment request when setting the Mollie payment due date (requires `pronamic/wp-mollie` `^2.0`).
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.21.0
- Changed `wp-pay/core` from `v4.34.0` to `v4.35.0`.
	Subscription renewal pre-notifications are now sent 14 days in advance instead of 1 week, and a currency mismatch exception when calculating payment line totals in non-EUR currencies is fixed.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.35.0

Full set of changes: [`1.13.0...1.14.0`][1.14.0]

[1.14.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.13.0...v1.14.0

### [1.13.0] - 2026-08-03

#### Added

- Added Pronamic Pay default payment methods integration. ([#9](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/pull/9))

#### Composer

- Added `pronamic/pronamic-pay-default-payment-methods` `v1.0.1`.
	Registers the default Pronamic Pay payment methods, now including the "iDEAL | Wero QR" method name.
	Release notes: https://github.com/pronamic/pronamic-pay-default-payment-methods/releases/tag/v1.0.1
- Changed `wp-pay/core` from `v4.32.0` to `v4.33.0`.
	Payment methods are now registered via the new `pronamic_pay_register_payment_methods` action, and default payment method registration has moved out of core into the `pronamic/pronamic-pay-default-payment-methods` package.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.33.0

Full set of changes: [`1.12.0...1.13.0`][1.13.0]

[1.13.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.12.0...v1.13.0

### [1.12.0] - 2026-04-02

#### Composer

- Changed `wp-pay-extensions/gravityforms` from `v4.11.0` to `v4.12.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.12.0
- Changed `wp-pay/core` from `v4.30.0` to `v4.32.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.32.0

Full set of changes: [`1.11.0...1.12.0`][1.12.0]

[1.12.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.11.0...v1.12.0

### [1.11.0] - 2026-01-27

#### Composer

- Changed `wp-pay-gateways/mollie` from `v4.18.0` to `v4.19.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.19.0
- Changed `wp-pay/core` from `v4.29.0` to `v4.30.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.30.0

Full set of changes: [`1.10.0...1.11.0`][1.11.0]

[1.11.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.10.0...v1.11.0

### [1.10.0] - 2026-01-05

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.13` to `v5.0.15`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.15
- Changed `wp-pay-extensions/gravityforms` from `v4.10.2` to `v4.11.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.11.0
- Changed `wp-pay-gateways/mollie` from `v4.17.0` to `v4.18.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.18.0
- Changed `wp-pay/core` from `v4.28.0` to `v4.29.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.29.0

Full set of changes: [`1.9.4...1.10.0`][1.10.0]

[1.10.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.9.4...v1.10.0

### [1.9.4] - 2025-11-17

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.12` to `v5.0.13`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.13
- Changed `wp-pay-gateways/mollie` from `v4.16.3` to `v4.17.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.17.0
- Changed `wp-pay/core` from `v4.27.1` to `v4.28.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.28.0

Full set of changes: [`1.9.3...1.9.4`][1.9.4]

[1.9.4]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.9.3...v1.9.4

### [1.9.3] - 2025-11-11

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.10` to `v5.0.12`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.12
- Changed `wp-pay-extensions/gravityforms` from `v4.10.1` to `v4.10.2`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.10.2
- Changed `wp-pay-gateways/mollie` from `v4.16.2` to `v4.16.3`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.16.3

Full set of changes: [`1.9.2...1.9.3`][1.9.3]

[1.9.3]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.9.2...v1.9.3

### [1.9.2] - 2025-09-17

#### Changed

- Changed `automattic/jetpack-autoloader` from `v5.0.9` to `v5.0.10`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.10
- Changed `wp-pay-gateways/mollie` from `v4.16.1` to `v4.16.2`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.16.2
- Changed `wp-pay/core` from `v4.27.0` to `v4.27.1`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.27.1

Full set of changes: [`1.9.1...1.9.2`][1.9.2]

[1.9.2]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.9.1...v1.9.2

### [1.9.1] - 2025-08-26

#### Composer

- Changed `wp-pay-gateways/mollie` from `v4.16.0` to `v4.16.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.16.1

Full set of changes: [`1.9.0...1.9.1`][1.9.1]

[1.9.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.9.0...v1.9.1

### [1.9.0] - 2025-08-22

#### Composer

- Changed `php` from `>=8.1` to `>=8.2`.
- Changed `automattic/jetpack-autoloader` from `v5.0.7` to `v5.0.9`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.9
- Changed `woocommerce/action-scheduler` from `3.9.2` to `3.9.3`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.9.3
- Changed `wp-pay-gateways/mollie` from `v4.15.0` to `v4.16.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.16.0
- Changed `wp-pay/core` from `v4.26.0` to `v4.27.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.27.0

Full set of changes: [`1.8.0...1.9.0`][1.9.0]

[1.9.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.8.0...v1.9.0

### [1.8.0] - 2025-06-19

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.1.3` to `v5.0.7`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.7
- Changed `composer/installers` from `v2.3.0` to `v2.3.0`.
	Release notes: https://github.com/composer/installers/releases/tag/v2.3.0
- Changed `woocommerce/action-scheduler` from `3.9.2` to `3.9.2`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.9.2
- Changed `wp-pay-extensions/gravityforms` from `v4.9.0` to `v4.10.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.10.1
- Changed `wp-pay-gateways/mollie` from `v4.14.1` to `v4.15.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.15.0
- Changed `wp-pay/core` from `v4.25.0` to `v4.26.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.26.0

Full set of changes: [`1.7.1...1.8.0`][1.8.0]

[1.8.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.7.1...v1.8.0

### [1.7.1] - 2025-02-25

#### Changed

- Improved Mollie error handling when updating subscription mandate. ([8f03de5](https://github.com/pronamic/wp-pronamic-pay-mollie/commit/8f03de511ccf3ebb0223919dd7fcf6185e4e9c3c))

#### Composer

- Changed `wp-pay-gateways/mollie` from `v4.14.0` to `v4.14.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.14.1

Full set of changes: [`1.7.0...1.7.1`][1.7.1]

[1.7.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.7.0...v1.7.1

### [1.7.0] - 2025-02-17

#### Changed

- Fixed early registration of payment methods for loading translations. ([75aed83](https://github.com/pronamic/wp-pay-core/commit/75aed831f46f32d1c5e01eced8b521fe8e331faf))
- Added fixed iDEAL issuers as fallback options in the issuers field. ([3dd8453](https://github.com/pronamic/wp-pronamic-pay-gravityforms/commit/3dd8453de20f27a24d6dc5e304ec25ca63eed033))
- Removed Mollie iDEAL issuers support for iDEAL 2.0 migration. ([eebbad1](https://github.com/pronamic/wp-pronamic-pay-mollie/commit/eebbad1ba21ec7d55862d40925efc1e1ea7035ef))

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.0.8` to `v3.1.3`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.1.3
- Changed `composer/installers` from `v2.2.0` to `v2.3.0`.
	Release notes: https://github.com/composer/installers/releases/tag/v2.3.0
- Changed `woocommerce/action-scheduler` from `3.8.0` to `3.9.2`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.9.2
- Changed `wp-pay-extensions/gravityforms` from `v4.8.0` to `v4.9.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.9.0
- Changed `wp-pay-gateways/mollie` from `v4.12.0` to `v4.14.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.14.0
- Changed `wp-pay/core` from `v4.20.0` to `v4.25.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.25.0

Full set of changes: [`1.6.1...1.7.0`][1.7.0]

[1.7.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.6.1...v1.7.0

### [1.6.1] - 2024-06-19

#### Commits

- Requires PHP: 8.1. ([bec899d](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/bec899d49070eeff8f5182015412caff79763d7e))

#### Composer

- Changed `wp-pay/core` from `v4.19.0` to `v4.20.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.20.0

Full set of changes: [`1.6.0...1.6.1`][1.6.1]

[1.6.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.6.0...v1.6.1

### [1.6.0] - 2024-06-12

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.0.7` to `v3.0.8`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.0.8
- Changed `wp-pay-extensions/gravityforms` from `v4.7.0` to `v4.8.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.8.0
- Changed `wp-pay-gateways/mollie` from `v4.11.0` to `v4.12.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.12.0
- Changed `wp-pay/core` from `v4.18.0` to `v4.19.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.19.0

Full set of changes: [`1.5.0...1.6.0`][1.6.0]

[1.6.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.5.0...v1.6.0

### [1.5.0] - 2024-05-27

#### Composer

- Changed `php` from `>=8.0` to `>=8.1`.
- Changed `woocommerce/action-scheduler` from `3.7.4` to `3.8.0`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.8.0
- Changed `wp-pay-gateways/mollie` from `v4.10.3` to `v4.11.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.11.0
- Changed `wp-pay/core` from `v4.17.0` to `v4.18.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.18.0

Full set of changes: [`1.4.3...1.5.0`][1.5.0]

[1.5.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.4.3...v1.5.0

### [1.4.3] - 2024-05-15

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.0.6` to `v3.0.7`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.0.7
- Changed `wp-pay-extensions/gravityforms` from `v4.6.1` to `v4.7.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.7.0
- Changed `wp-pay/core` from `v4.16.0` to `v4.17.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.17.0

Full set of changes: [`1.4.2...1.4.3`][1.4.3]

[1.4.3]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.4.2...v1.4.3

### [1.4.2] - 2024-05-06

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.0.5` to `v3.0.6`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.0.6
- Changed `wp-pay-gateways/mollie` from `v4.10.2` to `v4.10.3`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.10.3

Full set of changes: [`1.4.1...1.4.2`][1.4.2]

[1.4.2]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.4.1...v1.4.2

### [1.4.1] - 2024-04-22

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.0.4` to `v3.0.5`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.0.5
- Changed `woocommerce/action-scheduler` from `3.7.3` to `3.7.4`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.7.4
- Changed `wp-pay-gateways/mollie` from `v4.10.0` to `v4.10.2`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.10.2

Full set of changes: [`1.4.0...1.4.1`][1.4.1]

[1.4.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.4.0...v1.4.1

### [1.4.0] - 2024-03-26

#### Commits

- Tested up to: 6.5. ([37fbe26](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/37fbe26aa161f6a84f0327c3de735b09f0c3dd4f))
- Removed Mollie signup link. ([70e274e](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/70e274e0c449499833d73cc41fcb15e4af52776c))

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.0.2` to `v3.0.4`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.0.4
- Changed `woocommerce/action-scheduler` from `3.7.1` to `3.7.3`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.7.3
- Changed `wp-pay-extensions/gravityforms` from `v4.6.0` to `v4.6.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.6.1
- Changed `wp-pay-gateways/mollie` from `v4.9.0` to `v4.10.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.10.0
- Changed `wp-pay/core` from `v4.15.0` to `v4.16.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.16.0

Full set of changes: [`1.3.0...1.4.0`][1.4.0]

[1.4.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.3.0...v1.4.0

### [1.3.0] - 2024-02-08

#### Changed

- Optimize performance by reusing instances of `PayFeed` from memory. ([fa89eab](https://github.com/pronamic/wp-pronamic-pay-gravityforms/commit/fa89eaba746000d5c432b480f1b4f0b4b8e07994))
- The HTTP timeout option is increased when connecting to Mollie via WP-Cron, WP-CLI or the Action Scheduler library. [pronamic/wp-pay-core#170](https://github.com/pronamic/wp-pay-core/issues/170)

#### Composer

- Changed `automattic/jetpack-autoloader` from `v2.12.0` to `v3.0.2`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.0.2
- Changed `woocommerce/action-scheduler` from `3.7.1` to `3.7.1`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.7.1
- Changed `wp-pay-extensions/gravityforms` from `v4.5.8` to `v4.6.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.6.0
- Changed `wp-pay-gateways/mollie` from `v4.8.1` to `v4.9.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.9.0
- Changed `wp-pay/core` from `v4.14.3` to `v4.15.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.15.0

Full set of changes: [`1.2.1...1.3.0`][1.3.0]

[1.3.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.2.1...v1.3.0

### [1.2.1] - 2023-12-18

#### Composer

- Changed `woocommerce/action-scheduler` from `3.6.4` to `3.7.1`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.7.1
- Changed `wp-pay/core` from `v4.14.2` to `v4.14.3`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.14.3

Full set of changes: [`1.2.0...1.2.1`][1.2.1]

[1.2.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.2.0...v1.2.1

### [1.2.0] - 2023-11-09

#### Changed

- Requires PHP 8. ([b811fce](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/b811fce525604af985a12cb2a5172c33d3857cc8))

#### Composer

- Changed `php` from `>=7.4` to `>=8.0`.
- Changed `wp-pay-gateways/mollie` from `v4.7.11` to `v4.8.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.8.1
- Changed `wp-pay/core` from `v4.14.1` to `v4.14.2`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.14.2

Full set of changes: [`1.1.0...1.2.0`][1.2.0]

[1.2.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.1.0...v1.2.0

### [1.1.0] - 2023-11-07

#### Commits

- Added `if ( ! defined( 'ABSPATH' ) )`. ([43a5192](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/43a51929eda3d23e1e06de450148a7b9ebd6c647))

#### Composer

- Changed `automattic/jetpack-autoloader` from `v2.11.22` to `v2.12.0`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v2.12.0
- Changed `woocommerce/action-scheduler` from `3.6.2` to `3.6.4`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.6.4
- Changed `wp-pay-extensions/gravityforms` from `v4.5.6` to `v4.5.8`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.5.8
- Changed `wp-pay/core` from `v4.12.0` to `v4.14.1`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.14.1

Full set of changes: [`1.0.6...1.1.0`][1.1.0]

[1.1.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.0.6...v1.1.0

### [1.0.6] - 2023-09-11

#### Commits

- Updated composer.lock ([58f5744](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/58f5744d4aedaf4ed264b68e15c06e5b015d42a8))
- Removed "?" from "how to" title (fix #2). ([897f769](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/897f7691327b1f3be4a25cec371d4a5c1f4ae173))
- Updated installation manual URL (fix #2). ([eafee95](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/eafee9591ef20088d2bf8212032c0200d6b0a12c))

#### Composer

- Changed `automattic/jetpack-autoloader` from `v2.11.21` to `v2.11.22`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v2.11.22
- Changed `woocommerce/action-scheduler` from `3.6.1` to `3.6.2`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.6.2
- Changed `wp-pay-gateways/mollie` from `v4.7.8` to `v4.7.11`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.7.11
- Changed `wp-pay/core` from `v4.10.1` to `v4.12.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.12.0

Full set of changes: [`1.0.5...1.0.6`][1.0.6]

[1.0.6]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.0.5...v1.0.6

### [1.0.5] - 2023-07-19

#### Fixed

- Fixed fatal error after plugin activation.

#### Composer

- Changed `wp-pay/core` from `v4.10.0` to `v4.10.1`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.10.1

Full set of changes: [`1.0.4...1.0.5`][1.0.5]

[1.0.5]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.0.4...v1.0.5

### [1.0.4] - 2023-07-18

#### Composer

- Changed `wp-pay/core` from `v4.9.4` to `v4.10.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.10.0

Full set of changes: [`1.0.3...1.0.4`][1.0.4]

[1.0.4]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.0.3...v1.0.4

### [1.0.3] - 2023-07-12

#### Commits

- Also replace `pronamic-money` text domain. ([821805e](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/821805e125ae55bde61f1ec9f52b792623764333))

#### Composer

- Changed `woocommerce/action-scheduler` from `3.6.0` to `3.6.1`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.6.1
- Changed `wp-pay-extensions/gravityforms` from `v4.5.5` to `v4.5.6`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.5.6
- Changed `wp-pay-gateways/mollie` from `v4.7.7` to `v4.7.8`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.7.8
- Changed `wp-pay/core` from `v4.9.3` to `v4.9.4`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.9.4

Full set of changes: [`1.0.2...1.0.3`][1.0.3]

[1.0.3]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.0.2...v1.0.3

### [1.0.2] - 2023-06-01

#### Composer

- Changed `automattic/jetpack-autoloader` from `v2.11.17` to `v2.11.21`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v2.11.21
- Changed `woocommerce/action-scheduler` from `3.5.4` to `3.6.0`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.6.0
- Changed `wp-pay-extensions/gravityforms` from `v4.5.3` to `v4.5.5`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.5.5
- Changed `wp-pay-gateways/mollie` from `v4.7.6` to `v4.7.7`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.7.7
- Changed `wp-pay/core` from `v4.9.0` to `v4.9.3`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.9.3

Full set of changes: [`1.0.1...1.0.2`][1.0.2]

[1.0.2]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.0.1...v1.0.2

### [1.0.1] - 2023-03-29

#### Commits

- Updated translations. ([0bfe032](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/0bfe0329ae59be71a91c6a8428c01033d5ca0a4e))
- Tested up to 6.2. ([0fb19ff](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/0fb19ffa279f1a89b628a91da285490e7dc645bd))
- Use class as integration key. ([55f9379](https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/commit/55f9379dba93edea0b871d74106452fa1b32ffcb))

#### Composer

- Changed `automattic/jetpack-autoloader` from `v2.11.16` to `v2.11.17`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v2.11.17
- Changed `wp-pay-extensions/gravityforms` from `v4.5.2` to `v4.5.3`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-gravityforms/releases/tag/v4.5.3
- Changed `wp-pay-gateways/mollie` from `v4.7.4` to `v4.7.6`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-mollie/releases/tag/v4.7.6
- Changed `wp-pay/core` from `v4.7.3` to `v4.9.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.9.0
Full set of changes: [`1.0.0...1.0.1`][1.0.1]

[1.0.1]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/compare/v1.0.0...v1.0.1

### [1.0.0] - 2023-02-24

- First release.

[1.0.0]: https://github.com/pronamic/wp-pronamic-pay-with-mollie-for-gravity-forms/releases/tag/v1.0.0

<!-- End changelog -->

== Links ==

- [Pronamic Pay with Mollie for Gravity Forms](https://www.pronamicpay.com/connections/mollie-for-gravity-forms/)
- [Pronamic Pay manuals for Mollie](https://www.pronamicpay.com/manual-category/mollie/)
- [Pronamic Pay manuals for Gravity Forms](https://www.pronamicpay.com/manual-category/gravity-forms/)
- [Pronamic](https://www.pronamic.eu/)
