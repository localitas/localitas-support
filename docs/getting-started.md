# Getting Started

Localitas lets you run AI on your own hardware (Mac Minis, etc.) and access it securely from anywhere via tunnels.

## Prerequisites

- A Mac with Apple Silicon, macOS 13 Ventura or later
- Optional: [Docker Desktop](https://www.docker.com/products/docker-desktop/), to run apps that come as containers. The installer tells you if it is missing.

You do not need Homebrew or Python. Localitas brings what it needs.

## Step 1: Install

Open Terminal and run:

```bash
curl -fsSL https://github.com/localitas/localitas-support/releases/latest/download/install.sh | sh
```

This downloads Localitas for your Mac, checks it, installs it under `~/.localitas` and starts it. It asks for the email of this Mac's owner: use the email you will sign up with in Step 2, or press Return to skip. When it finishes it prints `Localitas is running: http://localhost:8090`.

To also run local AI (the MLX worker), add `--with-worker`:

```bash
curl -fsSL https://github.com/localitas/localitas-support/releases/latest/download/install.sh | sh -s -- --with-worker
```

The worker needs Apple Silicon. Its first install downloads about 1.4 GB.

Other options, which you can combine:

| Option | What it does |
|---|---|
| `--with-worker` | Also run the MLX worker for local AI |
| `--with-homebase` | Also run Homebase, the HomeKit bridge. Use it on one Mac in your home. |
| `--with-matter` | Also run the Matter sidecar for Matter devices (includes Homebase) |
| `--owner you@example.com` | Set this Mac's owner without being asked |

To install a specific version, set `LOCALITAS_VERSION`:

```bash
curl -fsSL https://github.com/localitas/localitas-support/releases/latest/download/install.sh | LOCALITAS_VERSION=1.2.3 sh
```

**Installed with Homebrew before?** Run the same line. It stops the Homebrew services, moves their logs to `~/.localitas/logs/homebrew`, and removes the Homebrew formulas. Your data and config in `~/.localitas` stay as they are.

## Step 2: Open Localitas

Open [http://localhost:8090](http://localhost:8090) in your browser. Create your admin account on first visit.

Localitas runs while you are logged in to your Mac. It starts when you log in and restarts on its own after a crash.

## Step 3: Sign up for a Localitas account

Go to [localitas.com](https://localitas.com) and create an account. You'll receive a **90-day trial setup token** after registration.

## Step 4: Connect your machine

1. Copy the setup token shown after registration
2. In your local Localitas core, go to **Settings > Admin > SaaS Connection**
3. Paste the token and save

Your machine is now linked to the Localitas cloud.

## Two Separate Accounts

Your Localitas Cloud account (localitas.com) and your local Core account are **completely independent**. They serve different purposes:

- **Core account** — for logging into your local machine and all its apps. Works offline, always.
- **Cloud account** — for managing tunnels, billing, and remote access via localitas.com.

Each has its own password and its own 2FA enrollment. Changing one does not affect the other. This ensures your local system never depends on cloud availability for authentication.

We recommend storing both in a password manager like 1Password.

## Step 5: Create a tunnel

Go to [Tunnels](https://localitas.com/tunnels) in the SaaS dashboard and create a tunnel. Your family dashboard is served at your family origin — `yourfamily.localitas.com` — and public content at `yourfamily.vocalitas.com`.

## After the trial

Your trial token expires after 90 days. Subscribe to the [Family plan ($20/month)](https://localitas.com/billing) to keep tunnel access. The core engine and all 17 built-in apps remain free and self-hosted forever.

## Upgrade, stop, remove

```bash
~/.localitas/bin/localitas-core upgrade                # to the latest release
~/.localitas/bin/localitas-core upgrade --version 1.2.3
~/.localitas/bin/localitas-core upgrade --rollback     # back to the previous release
~/.localitas/bin/localitas-core service status         # also start, stop, restart
~/.localitas/bin/localitas-core uninstall              # keeps your data
~/.localitas/bin/localitas-core uninstall --purge      # also deletes ~/.localitas: all data, config and keys
```

An upgrade gets the new release ready before it touches the running one. If the new release does not come up, it switches back on its own. Running the install line again also upgrades. Logs are in `~/.localitas/logs`.

## Next Steps

- [How Tunnels Work](tunnels.md) - understand the networking
- [API Reference](api.md) - integrate with your apps
- [FAQ](faq.md) - common questions

## In-App Help

Once running, each Localitas app has built-in help accessible from within the app itself. The docs here cover product-level concepts; in-app help covers feature-specific usage.
