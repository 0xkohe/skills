# EmDash MCP Reference (`tech.anti-pattern.co.jp`)

## Endpoint, OAuth 2.1 & Token Scopes

* Endpoint: `https://tech.anti-pattern.co.jp/_emdash/api/mcp` (stateless Streamable HTTP JSON-RPC 2.0).
* Recommended least-privilege scopes for drafting with images:
  * `content:read`, `content:write`
  * `schema:read`
  * `taxonomies:manage`
  * `media:read`, `media:write`
  * (`mcp:tools` is only for third-party plugin tools, not core EmDash tools.)
* **OAuth 2.1 (supported natively by EmDash)**:
  * Protected Resource Metadata: `https://tech.anti-pattern.co.jp/.well-known/oauth-protected-resource`
  * Authorization Server Metadata: `https://tech.anti-pattern.co.jp/.well-known/oauth-authorization-server/_emdash` (supports PKCE `S256`, Dynamic Client Registration, and Device Authorization Grant).
  * In Codex CLI (`codex mcp` supports OAuth login directly):
    ```bash
    codex mcp add emdash --url https://tech.anti-pattern.co.jp/_emdash/api/mcp
    codex mcp login emdash --scopes content:read,content:write,schema:read,taxonomies:manage,media:read,media:write
    ```
* **PAT (`ec_pat_...`) Registration (Antigravity CLI)**:
  ```bash
  agy mcp add --header "Authorization: Bearer <TOKEN>" emdash https://tech.anti-pattern.co.jp/_emdash/api/mcp
  ```
* **One-off Safe PAT Handoff & Direct `curl` Calls**:
  * Never ask the user to paste a PAT into chat or multiple-choice prompts (they persist in transcripts). On Linux desktop, prompt via a masked modal (`zenity --password`) into a `umask 077` (`chmod 600`) temp file outside git, and delete it immediately in a `finally`/`trap` block once verification finishes.
  * Use `curl` rather than Python `urllib` (Cloudflare WAF may reject Python's default User-Agent with `403`).
  * Pass `Authorization: Bearer ...` via `curl -K -` (stdin config) rather than command-line `-H` arguments so the token never appears in `ps` output or stdout; pass large base64 `media_upload` JSON payloads via `--data-binary @<tmp.json>` and unlink `<tmp.json>` immediately.

## `posts` Collection Conventions & API Quirks

* **Primary Byline**: `Kohei Kondo` (`slug: kooooohe`, look up current ID via `byline_list(search="kooooohe")`).
* **Taxonomy Lookup**: Use `taxonomy: "tag"` (singular, **not** `"tags"`). Paginate with `limit: 100` and `cursor` / `nextCursor` (the site has 175+ tags) before deciding a tag is missing and calling `taxonomy_create_term`.
* **Media Upload & Resolution**:
  * `media_list` items expose `id`, `filename`, `storageKey` (or `meta.storageKey`), `mimeType`, `width`, `height`, `alt`.
  * Build the public media path as `/_emdash/api/media/file/<storageKey>`. If an upload script fails after uploading images, look up the uploaded records via `media_list` instead of uploading duplicates.
* **Fields**:
  * `data.title` (string, required)
  * `data.content` (Markdown string — strip any leading `# Title` line so the H1 is not duplicated; EmDash converts headings, tables, blockquotes, code blocks, and `/_emdash/api/media/file/...` images to Portable Text)
  * `data.featured_image` (media ID string)
  * `data.excerpt` & `data.custom_excerpt` (short summary text)
  * `data.tag_order` (comma-separated tag slugs matching `taxonomies.tag`, e.g. `"go,openapi,huma,react,react-router,nuxt-js,playwright"`)
  * `data.reading_time` (integer minutes)
* **SEO**: `seo.title`, `seo.description`, `seo.image` (`/_emdash/api/media/file/...` URL).
* **Response Shape & Updates**: `content_create` and `content_get` return the post under `item` (with `item.data`, `item.bylines`, `item.seo`, `item.status`). `content_update` requires `_rev` obtained from `content_get`.
