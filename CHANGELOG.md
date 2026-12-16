# Changelog

All notable changes to Localitas will be documented in this file.

## [Unreleased]

### Security
- **Adding a node no longer announces a join token on your local network.** In every release up to v0.1.1, the Mac leading a cluster announced a join token over Bonjour (mDNS) for 10 minutes after each of its starts. Any device on the same network could read it and fetch the cluster's configuration, which holds the cluster secret, the system API token, the identity signing key and any third-party API keys in the configuration. Now nothing secret is announced, pairing opens only when you click **Add a Mac**, one Mac is admitted per opening, the configuration is sent encrypted to the new Mac, requests from outside your network are refused, and the pairing panel shows which Mac was admitted. Fixed in v0.1.2: upgrade every Mac in your cluster; see [Security notices](docs/security.md#security-notices) for what to do if untrusted devices shared your network.

- **A chat session is yours alone.** Someone signed in who knew the ID of your open chat session could join it and see its replies; now they are refused. A Data console session is yours alone too: someone naming it gets a new session of their own, without the values yours keeps.
- **An admin manages what people keep without reading it.** An admin's session is refused another person's files, databases and passwords, through every way in. In the apps' own databases an admin sees tables and row counts, not rows. An admin may restore a file someone deleted, and that person is told who did.

- **A Mac of your cluster believes another only after it proves it holds the cluster's secret.** Every install announces itself on the local network the same way, and a Mac took whatever answered there for one of its own. A device that only announced itself could make a cluster's Macs stop serving.

### Fixed
- **Adding a second or third Mac works.** In earlier releases a newly installed Mac never joined an existing cluster: it started a cluster of its own. Install Localitas on the new Mac and click **Add a Mac** on one already in the cluster, in either order: the new Mac waits, says what to click in its installer and on the page it serves, and joins by itself.
- **A cluster of three Macs keeps working with any one of them off or asleep,** and two Macs again let the passive one sleep after a third was removed. Before, three Macs stopped when either of two particular Macs was off.
- **A Mac removed from a cluster says so** and waits to be added again, instead of never becoming ready. Removing a Mac that was doing part of the cluster's work no longer stalls.
- **Upgrading a Mac that waits to be added** keeps the new release instead of rolling back.
- A write in progress when the Mac leading the cluster falls asleep is answered within seconds that its outcome is unknown, instead of waiting until the app gives up.
- **Chat:** files you attach now stay with the message you send them with; the model you pick is the one that answers; a reply in a thread stays in its thread instead of landing in the channel; and search no longer finds a message by words that were edited out or deleted.
- **Home:** a device plugin is picked up as soon as you approve the role Home asks for, and dropped when you remove it, instead of only after some other app starts or stops.
- **Files:** a folder opens by its link again.
- Apps no longer fail a save while a Mac of the cluster restarts or upgrades: the save is sent again once the Mac has handed its work on.

### Changed
- **Settings › Admin › Cluster Pairing:** **Add a Mac** replaces **Regenerate Token**, and works from any Mac of the cluster. In earlier releases the button did nothing. Nothing is typed or copied between the Macs, as before.
- A brand-new cluster no longer opens pairing by itself at its first start: click **Add a Mac** when you add one.
- Install with one line, no Homebrew: `curl -fsSL https://github.com/localitas/localitas-support/releases/latest/download/install.sh | sh`. A Mac installed with Homebrew moves over when you run it, data and config kept.
- Upgrade, roll back, manage the services and uninstall with `localitas-core upgrade`, `service` and `uninstall`.
- **Your own databases in the Data app now enforce the foreign keys you declared in them.** A row that points at a row that is not there is refused, so load the rows a table points at first (customers before their orders). **`ON DELETE CASCADE` now deletes:** deleting a row removes the rows that cascade from it, for good, where before they stayed. If you declared a cascade you do not want, change it before deleting rows. Rows that already pointed at nothing stay as they are.
- **Chat attachments are kept in your own storage**, in your Files app under `chat/`, so every Mac of your cluster shows them; before, only the Mac that took the upload could.
- **For app developers:** every record gets an ID that sorts by when it was made, and every table an `id` and a `created_at`; an app's database enforces its foreign keys; and a migration applies whole or not at all. See [Building Custom Apps](docs/custom-apps.md#your-apps-database).

### Added
- Stripe billing with monthly ($20) and yearly ($200) plans
- Account soft delete with 30-day recovery window
- Email verification via Resend
- CSRF protection on all web forms
- Custom 404 error page
- Payment method display on billing page
- Monthly/yearly pricing toggle
- Checkout success/cancel banners
