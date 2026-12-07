# Changelog

All notable changes to Localitas will be documented in this file.

## [Unreleased]

### Security
- **Adding a node no longer announces a join token on your local network.** In every release up to v0.1.1, the Mac leading a cluster announced a join token over Bonjour (mDNS) for 10 minutes after each of its starts. Any device on the same network could read it and fetch the cluster's configuration, which holds the cluster secret, the system API token, the identity signing key and any third-party API keys in the configuration. Now nothing secret is announced, pairing opens only when you click **Add a Mac** (or once, for a brand-new cluster), one Mac is admitted per opening, the configuration is sent encrypted to the new Mac, requests from outside your network are refused, and the pairing panel shows which Mac was admitted. Upgrade every Mac in your cluster; see [Security notices](docs/security.md#security-notices) for what to do if untrusted devices shared your network.

### Changed
- **Settings › Admin › Cluster Pairing:** **Add a Mac** replaces **Regenerate Token**, and works from any Mac of the cluster. In earlier releases the button did nothing. Nothing is typed or copied between the Macs, as before.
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
