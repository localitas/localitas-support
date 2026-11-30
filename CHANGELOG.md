# Changelog

All notable changes to Localitas will be documented in this file.

## [Unreleased]

### Changed
- Install with one line, no Homebrew: `curl -fsSL https://github.com/localitas/localitas-support/releases/latest/download/install.sh | sh`. A Mac installed with Homebrew moves over when you run it, data and config kept.
- Upgrade, roll back, manage the services and uninstall with `localitas-core upgrade`, `service` and `uninstall`.

### Added
- Stripe billing with monthly ($20) and yearly ($200) plans
- Account soft delete with 30-day recovery window
- Email verification via Resend
- CSRF protection on all web forms
- Custom 404 error page
- Payment method display on billing page
- Monthly/yearly pricing toggle
- Checkout success/cancel banners
