---
title: Telemetry for host shells
order: 62
section: Embed in a Host App
---

# Telemetry for host shells

Telemetry is **off by default**: builds exclude UI Watchtower, the shell adapter and the
telemetry metadata. With it on, the Knowledge Base connects to a host shell's Watchtower
receiver, reports readiness to the shell and counts library card clicks and page opens.
Normative source:
[DEPLOYMENT.md](https://github.com/AbsaOSS/knowledge-base/blob/v1.4.0/contract/DEPLOYMENT.md#optional-telemetry).

## Turning it on

Set the `telemetry: true` input of the [reusable workflow](deployment.md#inputs) or
`KB_TELEMETRY=true` locally. Any value other than `true`, `false` or empty fails the build.

| Variable | Description |
|---|---|
| `KB_TELEMETRY` | `true` includes telemetry. Default off. |
| `KB_TELEMETRY_CONFIG` | Path to the sidecar (absolute or relative to the application root). Default: beside the registry, `apps.json` → `apps.telemetry.json`, `apps/dev.json` → `apps/dev.telemetry.json`. |
| `KB_SHELL_ADAPTER` | Path to the shell adapter module. Must exist. Default: `kb-shell.mjs` beside the registry. |

## The sidecar

```json
{
  "enabled": true,
  "customEnabled": true,
  "application": "documentation",
  "environment": "TEST",
  "eventNamespace": "com.example"
}
```

| Field | Required | Description |
|---|---|---|
| `enabled` | yes | Boolean. Turns forwarding on; keep it in step with the shell's own switch. |
| `customEnabled` | no (default `false`) | Boolean. Enables Knowledge Base scenarios, BI events and logging. Cannot override `enabled: false`; does not control shell RUM. |
| `application` | yes | Non-empty string; this fragment's identity, distinct from the host's. |
| `environment` | yes | Non-empty string; the deployment label. |
| `eventNamespace` | yes | Non-empty string; the host's Watchtower event namespace. |

Unknown fields, wrong types, invalid JSON and an explicit path that does not exist fail the
build; an absent sidecar disables event forwarding. The values are emitted into the page, so
**users can read them**: never put credentials or private endpoints in them.

## The shell adapter

The Knowledge Base does not know which shell embeds it. The deployment supplies an ES module
that exports `connectShell(window)`; it is bundled into the page script at build time, must be
self-contained (no imports) and is trusted build input. Without one the Knowledge Base runs
shell-less.

```js
export function connectShell(window) {
  if (!insideMyShell(window)) return null;
  return {
    channelName: 'my-shell-channel',   // the shell's per-page Watchtower channel
    ready() { /* page initialised: tell the shell */ },
    failed() { /* no Knowledge Base masthead rendered */ },
    dispose() { /* remove listeners and timers */ },
  };
}
```

Returning `null` means "not in my shell". `ready()` or `failed()` is called on every page
activation, regardless of `enabled`. Forwarding needs `enabled: true` and a non-empty
`channelName`. The shell must provide a Watchtower BroadcastChannel receiver on that channel
with the same event namespace. On removal the Knowledge Base disposes its telemetry on
`unload` or on a `web-fragment-unmount` event.

## Events

| Event | Fired when | Metadata |
|---|---|---|
| `kb-app-card-clicked` (`{namespace}.bi`) | A library card is clicked. | `app` (slug). |
| `kb-page-open` (`{namespace}.scenario`) | A page opens inside the Knowledge Base, including the first page of a visit. | `app` (omitted for the library), `page` (app-relative path, `/` for a root or the library), `navigationType`, `fromApp` when known. |

`navigationType` is `initial`, `app-entry`, `in-app` or `library`. Outcomes are `success`,
`failure` (`loader-error`, `invalid-page-identity`), `incomplete` (`browser-fallback`) and
`abandoned` (`superseded`). No document text, titles, URLs, queries or raw errors are
captured, and no cookies are created.
