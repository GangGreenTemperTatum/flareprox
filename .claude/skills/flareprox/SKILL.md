---
name: flareprox
description: Manage Cloudflare Workers IP rotation proxies for HTTP request routing. Use when you need IP rotation, when targets rate-limit or IP-ban requests, when you need to bypass geo-restrictions via Cloudflare edge regions, or when content discovery tools need IP diversity to avoid throttling. Triggers on "flareprox", "IP rotation", "rate limited", "IP banned", "create proxy", "cloudflare worker proxy", "rotate IP".
---

# FlareProx

Deploy and manage Cloudflare Workers as HTTP proxy endpoints for IP rotation. Each Worker routes traffic through Cloudflare's global edge network, masking your source IP behind Cloudflare infrastructure.

## When to Use

- Target rate-limits or IP-bans your requests after sustained testing
- Content discovery or fuzzing tools need IP diversity to avoid throttling
- Geo-restricted targets require egress from Cloudflare edge regions
- You need multiple proxy endpoints with different exit IPs

## Prerequisites

Cloudflare account with API credentials configured:

```bash
python3 flareprox.py config
```

This prompts for your API token and account ID. Token needs `Workers Scripts: Edit` and `Account Settings: Read` permissions. Create one at https://dash.cloudflare.com/profile/api-tokens using the "Edit Cloudflare Workers" template.

Config is stored at `flareprox.json` or `~/.flareprox.json`.

## CLI Reference

```
python3 flareprox.py <command> [options]

Commands:
  config                 Interactive credential setup
  create [--count N]     Deploy N Worker proxy endpoints (default: 1)
  list                   List all active FlareProx Workers
  test   [--url URL]     Test proxies, show exit IPs, detect duplicates
  cleanup                Delete all FlareProx Workers
```

## Sending Requests Through FlareProx

Three methods to specify the target URL per-request:

```bash
# 1. Query parameter
curl "https://flareprox-xxx.subdomain.workers.dev?url=https://target.com/api/endpoint"

# 2. Header
curl -H "X-Target-URL: https://target.com/api/endpoint" \
  https://flareprox-xxx.subdomain.workers.dev

# 3. Path
curl https://flareprox-xxx.subdomain.workers.dev/https://target.com/api/endpoint
```

Query parameters (except `url`, `_cb`, `_t`) are forwarded to the target.

## Header Passthrough

The Worker forwards these request headers to the target:

| Header | Forwarded |
|---|---|
| `accept`, `accept-language`, `accept-encoding` | Yes |
| `authorization` | Yes |
| `cache-control`, `content-type` | Yes |
| `cookie` | Yes |
| `origin`, `referer`, `user-agent` | Yes |
| Other custom headers | No (stripped) |

## IP Behavior

- `X-Forwarded-For` is set to a random IP on each request by default
- Override with `X-My-X-Forwarded-For: <ip>` header to spoof a specific value
- The actual source IP seen by the target is the Cloudflare edge node IP
- Multiple Workers may share the same exit IP; use `test` to detect duplicates

## Constraints

- **Free tier**: 100,000 requests/day, 10ms CPU time, 128MB memory per invocation
- **Paid tier** ($5/mo): 10M requests/month, 30s CPU time
- **Response body max**: 100MB on free tier
- **Provisioning delay**: New Workers can take up to 5 minutes for DNS/SSL propagation
- **CORS injection**: All responses get `Access-Control-Allow-Origin: *` injected. Do not use FlareProx when testing CORS behavior
- **Cloud IP ranges**: Exit IPs are from known Cloudflare ranges. Sophisticated bot detection may still fingerprint and block these

## Proxy Chaining

When using FlareProx alongside a local intercepting proxy (Burp, Caido, mitmproxy), chain through the local proxy first so traffic is still captured:

```bash
curl -x http://localhost:8080 -k \
  "https://flareprox-xxx.subdomain.workers.dev?url=https://target.com/endpoint"
```

## Cleanup

Always delete Workers when done to avoid hitting account limits:

```bash
python3 flareprox.py cleanup
```

State is cached locally in `flareprox_endpoints.json` and synced with the Cloudflare API on `list`.
