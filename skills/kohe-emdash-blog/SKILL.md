---
name: kohe-emdash-blog
license: MIT
description: >-
  Writes, sanitizes, illustrates, and saves engineering blog drafts to EmDash
  (tech.anti-pattern.co.jp) in kohe's personal writing style. Use when the user
  asks to turn notes, HTML summaries, or work logs into a tech blog post in
  kohe's tone, generate thumbnails/architecture diagrams, or publish/draft posts
  via EmDash MCP.
---

# kohe's EmDash Blog Writing Workflow

Write grounded engineering blog posts for `tech.anti-pattern.co.jp` in `kohe` (`Kohei Kondo` / `kooooohe`)'s voice, generate crisp visuals, sanitize internal information, and save drafts via EmDash MCP.

## 1. Voice, Structure & Anti-AI Rules

* **Opening & Identity**: Start with `こんにちは、koheです。`. Do **not** include links to Zenn (`zenn.dev/...`) unless explicitly requested.
* **Tone**: `です・ます` base with candid engineer remarks and `※ 〜` side notes. Keep paragraphs short (2–4 lines) and use `##` / `###` headings plus Markdown tables for metrics or comparisons.
* **No Horizontal Dividers (`---`)**: Do **not** insert `---` horizontal rules between sections in the article body—they render as noisy divider lines in EmDash. Let `##` / `###` headings separate sections cleanly.
* **No AI Clichés or Unnatural Words**:
  * Avoid stiff/bureaucratic or English-translated buzzwords such as `正本` (use `元データ`, `ビルド済み出力`, etc.), `台帳` (use `比較リスト`, `一覧`, `チェックリスト`), `契約〜` translated from "contract" (`契約のハブ` / `契約成果物` / `契約の軸` / `契約の土台` / `契約テスト` → use `API 仕様` / `互換テスト` / `自動生成ファイル`), `〜を貫く`, `一気通貫`, `決定的に` (use `毎回同じ内容で`), `不変のベースライン`, `指紋` (for hashes, just say `ハッシュ`), `構造化正規化`, `検証装置`.
  * Avoid poetic/dramatic AI verbs (`手放す` / `手放した` / `手放さない`, `解放する`, `武器にする`, `加速させる`) and rhetorical contrast templates like `Xは手放しません。手放したのはYです` or `やめたのは〜だけで、〜は残しています`—write plain, direct factual statements instead.
  * Strip typical AI-blog phrases: `結果から言うと`, `理由はシンプルで`, `今どきっぽい`, `〜と言った点`, `完遂できました`, `非常に軽量で`, `〜の心配もほぼありません`, `いかがでしょうか`, generic closing sign-offs (`参考になれば幸いです`, `引き続き〜をよろしくお願いします！`).
* **Quotes & Citations**: Quote primary official docs verbatim in `>` blockquotes with `— [Title](URL)`. Verify exact wording from the source page before quoting; never paraphrase inside `>`.
* **Explain Trade-offs & Irregular Uses**: When using beta tooling or repurposing a service outside its textbook use case (e.g., `cf` CLI beta, or Cloudflare for SaaS used for single-subdomain routing instead of multi-tenant SaaS), explicitly contrast the standard use case with why it was chosen here.
* **Optional Session-History Enrichment**: When drafting from a codebase or HTML deck, write the first draft strictly from primary files/reports first. Afterward, if the user wants extra context on *why* certain architecture decisions were made or real debugging episodes, inspect local CLI session histories (`~/.codex`, `~/.codex-work`, `~/.codex-third`, `~/.claude/projects`, `~/.claude-r/projects`) read-only and fold in verified, sanitized rationale—never fabricate experiences or numbers.

## 2. Sanitization Checklist (Public Safety)

Before saving or uploading, strip or generalize:
1. Unrelated internal zones, hostnames, and sibling service domains (replace with `example.net` / `<別ゾーン>`).
2. Private product/repo names, AWS account IDs, internal issue/PR numbers, commit hashes, CloudFront invalidation IDs, internal Worker/D1/R2 names, and internal tracking IDs.
3. API tokens, credential rotation/leak notes, internal Slack DM details (headcounts, deadlines, wording mismatches), incomplete deploy timestamps, and internal WAF/Access posture notes.
4. Run an automated check with `grep -Eni` (do **not** rely on `rg` being installed—a missing command followed by `|| echo OK` can silently false-pass) over both `article.md` and `diagrams/*.html` for forbidden internal identifiers, AI clichés, and stray `^---$` lines.

## 3. Thumbnails & Diagrams (No ASCII Code Blocks)

* **Never use ASCII art inside fenced code blocks** for architecture/flow diagrams—EmDash renders a `Copy` button on code blocks.
* **Architecture / Flow Diagrams (752px 1:1 Column-Matched Standard)**:
  * On `tech.anti-pattern.co.jp`, EmDash serves uploaded PNGs verbatim, and `.post-full-content` has an effective width of **`752px`** (`max-width: 760px; padding: 0 4px;`). Oversized trimmed PNGs (`2100–2500px`) trigger harsh non-integer browser downscaling (`0.30x–0.69x`) that blurs fine lines and shrinks `11px` text to `~7px`.
  1. Design every HTML + SVG diagram at **exact logical width `752px`** (e.g. `padding: 20px 24px`, inner SVG `704px` wide) with an explicit height tailored to the layout (aim for balanced ~`1.2:1–1.7:1` aspect ratio, 1 message per diagram, max 2–3 columns, `overflow: hidden` on `html, body`). For migration or refactoring articles, include a side-by-side **Before / After flow diagram** so readers immediately see what changed.
  2. Use readable typography at `752px` logical width: title `18–19px` bold, card/node headings `15px` bold, body/labels **minimum `13.5px`** (`12.5px` only for footnotes like `※`), strokes `1.5–2px`. Treat `12.5px` as a floor for footnotes, not the default for card body text: packing multiple `12.5px` lines into 3 narrow columns looks thin and blurry when the 2x PNG is downscaled 2:1 for 1x displays. Keep each card to **3–4 short lines** and leave generous line spacing and whitespace instead of shrinking type or cramming in details.
  3. Render exact `1504px`-wide 2x full-color PNGs (exact `1:1` physical pixels on 2x Retina and exact `2:1` integer downscale on 1x displays) without horizontal trimming:
     ```bash
     google-chrome --headless=new --disable-gpu --no-sandbox --hide-scrollbars \
       --force-device-scale-factor=2 --window-size="752,<height>" \
       --screenshot=<out.png> file://<in.html>
     ```
  4. Verify with `identify <out.png>` that width is `1504` and color type is full `8-bit sRGB` (not 64-color indexed colormap). Then **downscale the 2x PNG to `752px` width** (e.g., `magick <out.png> -resize 752x <check.png>`) and inspect it at actual display size, in addition to inspecting the native 2x PNG with `read_file`. A PNG can be exactly `1504px`, served verbatim by EmDash, and still look low-quality on the site if dense small text turns thin after the browser's 2:1 downscale; checking only the 1504px image misses this. Fix legibility in the diagram design (larger type, fewer lines, more spacing) rather than assuming upload compression. Verify zero scrollbars, clipped labels, or overlaps at both sizes.
* **Cover Thumbnail (`featured_image`)**:
  1. Wait until the title and full article body are finalized.
  2. Feed the title and full Markdown body into `codex exec -s workspace-write` (use built-in `image_gen`; note current `codex exec` uses `-s workspace-write`, not `--full-auto`).
  3. Pick **one symbolic scene** and **one animal species** fitting the article, depicting **strictly 1 animal total** (express the article's story through that animal's movement and surrounding scenery).
  4. Style: **colored sumi-e (色付きの水墨画)** — rich ink gradations and wet-on-wet bleed layered with restrained color washes, landscape **16:9** (`1600×900`), **strictly no text, letters, numbers, logos, or seals**.
  5. Inspect the generated image with `read_file` to verify scene alignment, animal count (= 1), and zero text, and save to `images/thumbnail.jpg` (or `.png`).

## 4. EmDash MCP Drafting & Verification

See [references/emdash-mcp.md](./references/emdash-mcp.md) for OAuth/PAT setup, scopes, schema fields, and API quirks.

1. **Always save as `status: "draft"`** unless explicitly told to publish.
2. **Lookup Author & Tags**: Resolve `Kohei Kondo` (`slug: kooooohe`) via `byline_list`, paginate through existing tags with `taxonomy_list_terms(taxonomy="tag")`, and create missing tags via `taxonomy_create_term`.
3. **Upload Media**: Upload thumbnail and diagrams via `media_upload` (or resolve already-uploaded files via `media_list` using `storageKey` → `/_emdash/api/media/file/<storageKey>`).
4. **Create / Update Post**:
   * Strip the leading Markdown `# Title` line from `data.content` (EmDash renders `data.title` as the page H1).
   * Pass Markdown with `/_emdash/api/media/file/...` image URLs for `data.content` (EmDash converts them to Portable Text `image` blocks with `asset._ref`).
   * Set `data.featured_image` (thumbnail media ID), `seo.image` (thumbnail URL), `data.excerpt`, `data.custom_excerpt`, `data.tag_order` (comma-separated tag slugs), `bylines`, `taxonomies`, and `seo`.
   * When updating an existing draft, call `content_get` first and pass `_rev` to `content_update`.
5. **Verify**: Call `content_get` after writing to confirm `status`, `featured_image`, `seo.image`, `bylines`, and every `image` block's `asset._ref` are populated.
