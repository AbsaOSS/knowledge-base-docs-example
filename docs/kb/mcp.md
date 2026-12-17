---
title: MCP server for AI agents
order: 46
section: Run a Knowledge Base
---

# MCP server for AI agents

AI agents can search and read the Knowledge Base over the
[Model Context Protocol](https://modelcontextprotocol.io) at `/knowledge-base/mcp`. It
serves exactly what the site serves, read-only, from a search index built with the site.
The server is optional: a deployment without it still serves every page.

## Connecting an agent

The endpoint is `/knowledge-base/mcp` on the site's own host, over Streamable HTTP. It
needs no authentication and keeps no session.

```sh
claude mcp add --transport http knowledge-base https://docs.example.com/knowledge-base/mcp
```

Clients configured with JSON take the same URL:

```json
{
  "servers": {
    "knowledge-base": { "type": "http", "url": "https://docs.example.com/knowledge-base/mcp" }
  }
}
```

Opening the URL in a browser shows a short explanatory page; MCP clients `POST` to it.

## What an agent gets

| Tool | Does |
|---|---|
| `search_documents` | Ranked full-text search across every app, tolerant of misspellings and split or joined compound words. Paginated with a cursor. |
| `list_documents` | Every document, filterable by app, tag and title. Paginated with a cursor. |
| `read_document` | A document's text, a slice at a time (`offset`, `max_chars`). |

Every page is also a resource, `kb://<app>/<path>` (`text/markdown`). Results carry the
document's `kb://` URI, its app and its route; with `KB_MCP_PUBLIC_ORIGIN` set they also
carry an absolute link. Inputs are bounded: a query is at most 200 characters, a page of
results at most 25 (search) or 100 (list), a read at most 50 000 characters.

## Turning it on

The server is a second image built from the same `dist/`, run **beside the site image in
one task**. nginx in the site image proxies `/knowledge-base/mcp` to it on
`127.0.0.1:8081`. Name the image in the [reusable workflow](deployment.md#the-reusable-workflow):

```yaml
    with:
      image-name: ghcr.io/your-org/knowledge-base
      mcp-image-name: ghcr.io/your-org/knowledge-base-mcp
```

Both images get the same tags; the workflow's `mcp-image` output is the first reference
pushed. Deploy the two **together, at the same tag**: the MCP image holds the search index
of the build the site image serves. Locally:

```bash
docker build -f mcp-server/Dockerfile -t knowledge-base-mcp .
docker run -d --name kb-mcp -p 8080:8080 knowledge-base-mcp
docker run --network container:kb-mcp knowledge-base
```

| | Site container | MCP container |
|---|---|---|
| Image | `image-name` | `mcp-image-name` |
| Listens on | `8080` (published) | `127.0.0.1:8081` (never published) |
| Health check | `GET /healthz` | `GET /healthz` |
| Essential | yes | no; restarts on its own |
| CPU / memory | 0.25 vCPU / 128–256 MiB | 0.25 vCPU / 256–512 MiB |

Both containers must share a network namespace (ECS `awsvpc`/Fargate, a Kubernetes pod).
Do not make the MCP container essential and do not add a `dependsOn` on it: while it is
down only `/knowledge-base/mcp` answers `502`. ECS ignores the image's `HEALTHCHECK`, so
define `healthCheck`s in the task definition. A complete Fargate task definition is in the
[deployment-repo example](https://github.com/AbsaOSS/knowledge-base/blob/v1.4.0/examples/deployment-repo/ecs-task-definition.json).

### Settings

All optional, set on the MCP container.

| Variable | Default | Description |
|---|---|---|
| `KB_MCP_PUBLIC_ORIGIN` | unset | Origin the site is served from, e.g. `https://docs.example.com`; results then carry absolute links. |
| `KB_MCP_ALLOWED_ORIGINS` | none | Comma-separated browser origins allowed to call the endpoint. Agents send no `Origin` and always pass. Exact origins only; a wildcard stops the server at start. |
| `KB_MCP_MAX_CONCURRENCY` | `32` | Requests handled at once; more get `503`. |
| `KB_MCP_LOG_LEVEL` | `info` | uvicorn log level. |

`KB_MCP_INDEX`, `KB_MCP_HOST`, `KB_MCP_PORT` and `KB_MCP_ALLOWED_HOSTS` default to what the
image and nginx expect; leave them alone.

### Limits

| Limit | Where | Answer |
|---|---|---|
| 20 requests/s per client (burst 40), 200/s in total (burst 400) | nginx | `429` |
| Request body over 64 KiB | nginx, then the server | `413` |
| More than `KB_MCP_MAX_CONCURRENCY` at once | server | `503` |
| Browser origin not in `KB_MCP_ALLOWED_ORIGINS` | server | `403` |
| A `Host` other than the loopback upstream | server | `421` |
| Upstream slower than 30 s, or not running | nginx | `504` / `502` |

The per-client limit keys on the client address nginx resolves from `X-Forwarded-For`,
trusted only from private ranges (`10/8`, `172.16/12`, `192.168/16`) and only the **last**
entry. The hop in front of nginx must append the client's address itself, and only the load
balancer may be able to reach the listener.

## In front of the task

Whatever sits in front must forward `POST`, `GET` and `OPTIONS /knowledge-base/mcp`
unchanged and **unauthenticated**.

**The web-fragments gateway cannot carry it**: it rebuilds requests with a body without
`duplex: 'half'`, so every call fails with `500 RequestInit: duplex option is required when
sending a body`. Route the exact path `/knowledge-base/mcp` around the gateway, preferably
with a higher-priority load balancer listener rule, or with a plain reverse proxy mounted
before the gateway middleware in the host (match the path exactly, not as a prefix).

## Enabling it in an existing deployment

1. Pin `kb-ref` to a release that has `mcp-image-name`.
2. Create the MCP image repository (ECR does not create one on push), set `mcp-image-name`
   and let a build push both images.
3. Route `/knowledge-base/mcp` to the task, around the gateway. Until step 4 it answers `502`.
4. Add the MCP container to the task definition, not essential, with a restart policy, a
   health check, `KB_MCP_PUBLIC_ORIGIN` and the same tag as the site image. Deploy.
5. Check it from outside:

   ```sh
   curl -s https://docs.example.com/knowledge-base/mcp \
     -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_documents","arguments":{"query":"release"}}}'
   ```

   A JSON result with `"total"` means the whole path works.

To roll back, remove the MCP container from the task definition; the site is unaffected.
Because the index is built into the image, new content means a new build and deployment of
both images. On private networks, see [`python-index`](private-networks.md#mcp-image-python-dependencies).

## Reserved slug

`mcp` is a reserved slug: `/knowledge-base/mcp` is the endpoint, so a registry entry or
`kb-docs.json` app named `mcp` is rejected ([Manifest](manifest.md), [Registry](registry.md)).
