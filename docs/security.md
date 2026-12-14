# Security

## Data in Transit

All tunnel traffic is encrypted using TLS. Connections between your machine and our relay infrastructure use authenticated, encrypted channels.

## Data at Rest

We do not store your request/response data. The only data we store is:
- Account information (email, name, hashed password)
- Tunnel configuration (subdomain, port mappings)
- Billing records (managed by Stripe)

## Authentication

- Passwords are hashed with bcrypt (cost 14)
- Sessions use signed JWTs with 24-hour expiry
- API keys use signed JWTs with 1-year expiry and can be revoked at any time
- CSRF protection on all web forms

## Account Security

- Email verification on signup
- Password reset via email with 1-hour expiry tokens
- Account deletion with 30-day recovery window
- Rate limiting on authentication endpoints

## Core and Cloud Auth

Your Localitas Cloud account and your local Core account are **completely independent authentication systems**. They have separate passwords, separate 2FA secrets, and separate sessions. No credentials are ever synced between the two.

This is by design. Core is local-first and must work fully offline without any dependency on cloud services. The cloud account is only for tunnel management and billing.

- Each account has its own password and its own 2FA enrollment
- Changing your password on one does not affect the other
- If the cloud is down, Core auth works normally
- The only shared credential is the SaaS API token (machine-to-machine, for tunnel provisioning)

We recommend storing both sets of credentials in a password manager (1Password, Bitwarden, etc.).

## Apps' Background Jobs

An app's background job reaches nothing beyond its own data unless an admin's role opens it. Your vault credentials and files also need you to share them with Localitas: an admin alone cannot open them to an app. See [What Apps Can Do on Their Own](app-permissions.md).

## Adding a Mac to Your Cluster

A new Mac joins your cluster without anything typed or copied between the two machines. This is how that is kept safe:

- **Pairing is closed unless you open it.** Click **Add a Mac** in **Settings › Admin › Cluster Pairing** on any Mac already in the cluster. Pairing then stays open for 10 minutes (`core.cluster.pairing_window`). Nothing else opens it: not a restart, and not a cluster's first start.
- **You can install the new Mac before or after you click.** A new Mac that finds your cluster with pairing closed waits. Its installer and the page it serves say so: "click Add a Mac in Settings on a Mac of that cluster". It joins by itself once you click. It never joins anything, and makes no cluster of its own, while it waits; you can choose **Set this Mac up on its own instead** on its page.
- **One Mac per opening.** The first new Mac that asks is admitted and pairing closes again.
- **Nothing secret is announced on your network.** The cluster announces over Bonjour (mDNS) only that pairing is open.
- **Your configuration is not sent in the clear.** The new Mac sends a key it made for the occasion, and the cluster's configuration comes back encrypted to that key.
- **Only your own network may ask.** A request from an address outside the networks the Mac is directly connected to is refused.
- **You can see who was admitted.** The pairing panel, on any Mac of the cluster, shows the name and address of the last Mac that was given the configuration. This record is kept by the Mac leading the cluster and is lost when that Mac restarts.
- **Macs prove they belong before they are believed.** Every Localitas install announces itself on the local network the same way, so a neighbour's cluster, or any device, can look like one of yours. A Mac of your cluster treats another as a member only after it proves it holds your cluster's secret, without the secret being sent.

What this does not cover:

- While you have pairing open, another device on the same network could ask before your new Mac does, and would be given the configuration. Open pairing only when you are about to add a Mac, and check the name shown in the panel afterwards.
- A new Mac cannot tell your cluster from a device on your network that pretends to be one with pairing open. Add Macs on a network you trust.
- Traffic between the Macs of a cluster on your local network is not encrypted yet.

## Removing a Mac from Your Cluster

When an admin removes a Mac, the cluster takes it out and the Mac finds out, whether it was running or is started later. Its page then reads "This Mac was removed from the cluster. To add it again, click Add a Mac in Settings on a Mac of that cluster." It takes the cluster secret, the system API token and the signing keys out of its own configuration file, sets its copy of the cluster's state aside, and waits; one click adds it back.

What this does not cover: removing a Mac does not change the cluster's secrets. A Mac that kept a copy of its configuration (one that was stolen or sold, for example) still holds them. Replacing a cluster's secrets is not available yet; if a Mac left your hands, write to security@localitas.com. Third-party API keys in that Mac's configuration and its databases and files also stay on its disk: rotate those keys at their providers and erase the Mac.

## Security Notices

### Join token announced on the local network (fixed in v0.1.2)

**Affected:** every release up to and including v0.1.1.

**What happened.** To let a new Mac join with no typing, the Mac leading a cluster announced a join token in its Bonjour (mDNS) record. It did so for 10 minutes after every start of that Mac, not only when you asked to add a node. Any device on the same local network could read the token during those 10 minutes and use it to ask the cluster port (`50051` by default) for the cluster's configuration. That request was answered over plain HTTP.

**What the configuration contains.** The cluster secret that members present to each other, the node's system API token, its identity signing key, and any third-party API keys you put in the configuration (for example model provider keys or a container registry token). With them, a device on your network could have joined your cluster as a node, or called its API with administrator rights.

**What was not exposed.** The token was announced on your local network only; Bonjour does not cross your router. Your Localitas Cloud account, its password and its billing data are separate and were not involved.

**How we found it.** In a review of our own code. Releases up to v0.1.1 did not record which machine was given the configuration, so a node's logs cannot tell you whether this was used on your network.

**What changed.** See "Adding a Mac to Your Cluster" above: no token is announced, pairing opens only when you ask, one Mac is admitted per opening, the answer is encrypted to the new Mac, requests from outside your network are refused, and the cluster records and shows which Mac it admitted. The **Regenerate Token** button is replaced by **Add a Mac**.

**What you should do.**
1. Upgrade every Mac in your cluster to v0.1.2 or later: `localitas-core upgrade`.
2. If devices you do not trust were on the same network as your cluster (guests, shared or office Wi-Fi), rotate the third-party API keys kept in your Localitas configuration at their providers.
3. If you want the cluster's own secrets replaced as well, write to security@localitas.com: a command for that is not available yet.

## Infrastructure

- SaaS hosted on DigitalOcean
- PostgreSQL for data storage
- Stripe for payment processing (PCI compliant)
- No third-party analytics or tracking

## Reporting Vulnerabilities

If you find a security vulnerability, please email security@localitas.com. Do not open a public issue.
