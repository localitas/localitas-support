# Changelog

All notable changes to Localitas will be documented in this file.

## [Unreleased]

### Security
- **Adding a node no longer announces a join token on your local network.** In every release up to v0.1.1, the Mac leading a cluster announced a join token over Bonjour (mDNS) for 10 minutes after each of its starts. Any device on the same network could read it and fetch the cluster's configuration, which holds the cluster secret, the system API token, the identity signing key and any third-party API keys in the configuration. Now nothing secret is announced, pairing opens only when you click **Add a Mac**, one Mac is admitted per opening, the configuration is sent encrypted to the new Mac, requests from outside your network are refused, and the pairing panel shows which Mac was admitted. Fixed in v0.1.2: upgrade every Mac in your cluster; see [Security notices](docs/security.md#security-notices) for what to do if untrusted devices shared your network.

- **A Mac of your cluster believes another only after it proves it holds the cluster's secret.** Every install announces itself on the local network the same way, and a Mac took whatever answered there for one of its own. A device that only announced itself could make a cluster's Macs stop serving.

### Fixed
- **Adding a second or third Mac works.** In earlier releases a newly installed Mac never joined an existing cluster: it started a cluster of its own. Install Localitas on the new Mac and click **Add a Mac** on one already in the cluster, in either order: the new Mac waits, says what to click in its installer and on the page it serves, and joins by itself.
- **A cluster of three Macs keeps working with any one of them off or asleep,** and two Macs again let the passive one sleep after a third was removed. Before, three Macs stopped when either of two particular Macs was off.
- **A Mac removed from a cluster says so** and waits to be added again, instead of never becoming ready. Removing a Mac that was doing part of the cluster's work no longer stalls.
- **Upgrading a Mac that waits to be added** keeps the new release instead of rolling back.
- A write in progress when the Mac leading the cluster falls asleep is answered within seconds that its outcome is unknown, instead of waiting until the app gives up.

### Changed
- **Settings › Admin › Cluster Pairing:** **Add a Mac** replaces **Regenerate Token**, and works from any Mac of the cluster. In earlier releases the button did nothing. Nothing is typed or copied between the Macs, as before.
- A brand-new cluster no longer opens pairing by itself at its first start: click **Add a Mac** when you add one.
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
