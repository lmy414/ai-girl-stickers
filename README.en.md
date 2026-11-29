<div align="center">
  <img src="dist/favicon.png" width="120" alt="Blue Dafeiyu site icon">
  <h1>Blue Dafeiyu · Submission Intake &amp; Legacy Image Archive</h1>
  <p><strong>GitHub entry point for submissions, credits and takedown requests (live media migrated to Cloudflare R2)</strong></p>
  <p>
    <a href="https://xn--pssy23gqgbz2d718b.com/"><img src="https://img.shields.io/website?url=https%3A%2F%2Fxn--pssy23gqgbz2d718b.com%2F&style=for-the-badge&label=site&up_message=online&down_message=offline" alt="Website status"></a>
    <a href="https://github.com/lmy414/ai-girl-stickers/issues/new?template=sticker-submission.yml"><img src="https://img.shields.io/badge/submissions-GitHub%20Issue%20Forms-2f81f7?style=for-the-badge&logo=github&logoColor=white" alt="Submit via GitHub Issue Forms"></a>
    <a href="https://github.com/lmy414/ai-girl-stickers/issues/new?template=takedown-request.yml"><img src="https://img.shields.io/badge/takedown-Credits%20%26%20Removal-d97706?style=for-the-badge&logo=github&logoColor=white" alt="Credits and takedown requests"></a>
    <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/formats-PNG%20%7C%20JPG%20%7C%20GIF%20%7C%20WebP%20%7C%20APNG-6f42c1?style=for-the-badge" alt="Supports PNG, JPG, GIF, WebP and APNG"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/docs%20license-MIT-2ea44f?style=for-the-badge" alt="Documentation licensed under MIT"></a>
  </p>
  <p>
    <a href="README.md">简体中文</a> ·
    <strong>English</strong> ·
    <a href="README.ja.md">日本語</a>
  </p>
</div>

---

This repository serves as the **GitHub intake for submissions, attribution corrections and takedown requests** for Blue Dafeiyu, while preserving the legacy v1 image archive. The v2 website code, documentation and built-in review tooling live in [lmy414/bluedafeiyu](https://github.com/lmy414/bluedafeiyu).

> **Repository role update**: Blue Dafeiyu has upgraded to v2, and all live site images (originals, thumbnails, display derivatives and public downloads) are now hosted on **Cloudflare R2**. This repository is **no longer the live download source** and no longer receives new image commits. Existing historical image files remain preserved in place, and GitHub Issue intake for submissions, credit updates and takedowns continues to work as before.

## Snapshot

| Item | Details |
| --- | --- |
| Current role | GitHub intake for submissions, credits and takedowns + preserved legacy image archive |
| Live image delivery | Served from Cloudflare R2; use the live site or OpenAPI for downloads |
| Legacy files | Existing images are kept intact without renaming or moving |
| Submission channels | Site upload form (single images / ZIP) or GitHub Issue Forms here |
| Supported formats | PNG, JPG, GIF, WebP, APNG |
| Image rights | Owned by original creators; check each work's detail page for source and license |

## Quick Links

| Purpose | Link |
| --- | --- |
| Browse & download online | <https://xn--pssy23gqgbz2d718b.com/> |
| Submit on the website (images & ZIP) | <https://xn--pssy23gqgbz2d718b.com/submit> |
| Register as a Bilibili video creator | <https://xn--pssy23gqgbz2d718b.com/submit?mode=creator> |
| Submit via GitHub Issue | <https://github.com/lmy414/ai-girl-stickers/issues/new?template=sticker-submission.yml> |
| Request attribution or takedown | <https://github.com/lmy414/ai-girl-stickers/issues/new?template=takedown-request.yml> |
| Community (Discord, QQ & WeChat) | <https://xn--pssy23gqgbz2d718b.com/community> |
| Website source & docs (v2) | <https://github.com/lmy414/bluedafeiyu> |

## Submissions and Takedown

You can submit images in two ways:

- **Website form (recommended)**: Visit <https://xn--pssy23gqgbz2d718b.com/submit> to upload single images or ZIP archives, or switch tabs to register a Bilibili fan-video creator account.
- **GitHub Issue form**: No fork or Git knowledge required. Open the [submission form](https://github.com/lmy414/ai-girl-stickers/issues/new?template=sticker-submission.yml), upload the image, enter a title and character, and pick one type (meme, illustration, comic, character art, design sheet or other). The v2 reconciler pulls attachments into the review queue and replies when the work is published or rejected.

PNG, JPG, GIF, WebP and APNG are supported (10 MB or less per image recommended). Generic stickers unrelated to AI characters, real-person portraits and unauthorized commercial assets are not accepted.

Original creators or authorized representatives can open an [attribution or takedown request](https://github.com/lmy414/ai-girl-stickers/issues/new?template=takedown-request.yml) to add credits, fix source or license notes, or request removal. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full rules.

## Repository Contents

Only `.github/ISSUE_TEMPLATE/` participates in active v2 workflows. All image folders are preserved as a read-only historical archive from v1 and are no longer synced during site builds or updated with new works.

| Path | Description |
| --- | --- |
| `.github/ISSUE_TEMPLATE/` | **Active intake**: GitHub Issue forms for submissions, credit updates and takedowns |
| `dist/submissions/` | Legacy archive: v1 submitted originals, large views and thumbnails |
| `owner-picks/`, `dist/owner-picks/` | Legacy archive: v1 Owner Picks originals and previews |
| `blue-fish-originals/`, `dist/data/blue-fish/` | Legacy archive: initial archived originals and previews |
| `assets/`, `dist/favicon.*`, `dist/avatar.png` | Brand icon assets (v2 maintains its own copy in the main repo) |
| `dist/community/`, `dist/qq-group.png` | Legacy archive: historical community QR code assets |

To browse, cite or download current originals, use the links on each work's detail page or [OpenAPI v1](https://xn--pssy23gqgbz2d718b.com/open-api/v1/index.json).

## Copyright

This is an unofficial fan archive. Image copyright always belongs to the original creator. Preserving an image here or displaying it on the site does not automatically grant an MIT license. Always check the source and license shown on each work's detail page before reuse.

Text documents in this repository are released under [`LICENSE`](LICENSE) (MIT). That license does not cover images, character designs or third-party assets.
