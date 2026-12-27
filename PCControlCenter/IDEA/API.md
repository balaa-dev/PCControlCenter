# Agent API and security

Agent: Python standard library only, HTTP, default port 8765, one secret.

## Pairing
`python agent.py --pair` creates a random 32-byte secret, saves it with
owner-only permissions, and prints it. The user pastes it into the app.
The secret is never sent over the network.

## Request signing (all endpoints except /health)
Headers: X-Time (unix seconds), X-Nonce (random), X-Signature
= hex HMAC-SHA256(secret, METHOD\nPATH\nTIME\nNONCE\nSHA256(body))
Reject: time skew over 60s, reused nonce, bad signature (constant-time compare).

This stops replay and hides the secret. Traffic itself is **not encrypted**,
so use only on a network you trust. Never port-forward it.

## Endpoints (JSON)
| Method | Path | Body / result |
|---|---|---|
| GET | /health | {ok, name, os} |
| GET | /scripts | [{id, label}] |
| POST | /scripts/{id}/run | {exitCode, output} (60s timeout, output capped) |
| GET | /clipboard | {text} |
| PUT | /clipboard | {text} (max 100 KB) |
| POST | /power | {action: sleep, restart, shutdown} |

## Agent rules
- Scripts come only from config.json as argument lists; never shell=True, never client-supplied commands
- Clipboard: PowerShell (Windows), pbcopy/pbpaste (macOS), wl-clipboard or xclip (Linux)
- Include OS-specific power commands, a README, and firewall/autostart steps

## Phone file server
- New random PIN each start; lock after 5 wrong tries
- Successful PIN gives a random session cookie (HttpOnly, SameSite=Strict)
- Serve only files the user picked, by ID, never by path
- Sanitize upload names, stream to disk, never overwrite silently
- Bind to the Wi-Fi IP only; stop if Wi-Fi drops
