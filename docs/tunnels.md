# How Tunnels Work

Localitas tunnels give you secure remote access to services running on your local machine.

## Overview

When you create a tunnel, Localitas establishes a persistent connection between your machine and our relay infrastructure. Incoming requests to your family origin (`yourfamily.localitas.com`), or to a label within it (`label.yourfamily.localitas.com`), are forwarded to your local service.

```
Internet → yourfamily.localitas.com → encrypted tunnel → your core
Internet → forum.yourfamily.localitas.com → encrypted tunnel → your forum app
```

A tunnel names what it serves, your core or an app by name, never a port. Every machine in your cluster serves it: each with its own core, or, for an app, each machine running that app with its own copy.

## What You Get

- **Your family origin** - `yourfamily.localitas.com` (the dashboard) and `yourfamily.vocalitas.com` (public)
- **HTTPS included** - TLS termination handled automatically
- **100 MB/s bandwidth** per tunnel
- **One active tunnel per family** on the Family plan, shared by everyone in the family

## How It Works

Localitas uses [FRP](https://github.com/fatedier/frp) (Fast Reverse Proxy) under the hood:

1. Your machine runs an FRP client that connects to our relay server
2. The relay server receives incoming HTTP/HTTPS requests for your subdomain
3. Requests are forwarded through the encrypted tunnel to your core, or to the app the tunnel serves
4. Responses travel back the same path

All traffic is encrypted in transit. We never store your request/response data.

## Creating a Tunnel

From the dashboard:

1. Go to **Tunnels** in the SaaS dashboard sidebar
2. Click **Create Tunnel**
3. Check **"Expose the family dashboard at the family origin"** to serve your dashboard at `yourfamily.localitas.com` (the apex), or enter a label to expose a standalone app at `label.yourfamily.localitas.com`
4. Choose what it serves: leave **Serves** empty for your core, or name an app (e.g. `forum`) to serve it at the root of its own address
5. Your tunnel is live — the core handles the connection automatically

## Custom Domains

You can also point your own domain at a tunnel. See the **Domains** section in the dashboard.

## Troubleshooting

- **Tunnel shows "disconnected"** - check that your local service is running and the FRP client is connected
- **502 errors** - your core, or the app the tunnel serves, isn't responding
- **404 for an app's tunnel** - no machine is running the app; it is served again as soon as one does
- **Slow responses** - check your upload bandwidth; tunnels are limited by your home internet speed
