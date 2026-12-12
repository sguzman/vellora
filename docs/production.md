# Production and visual direction brief

Planning specification only; no implementation or branding approved.

## Future edition formats

- HTML reading edition, with accessible navigation and responsive typography.
- EPUB with metadata, cover, navigation and semantic structure.
- PDF with readable print layout, embedded or appropriately licensed fonts, and front/back matter.
- Optional print-ready files once distribution requirements are known.

Keep shared technical infrastructure MIT. Separate protected text, edition art and release bundles under explicitly designated work-level licensing. Do not expose protected drafts in a public build cache, logs, repository history or deployment preview.

## Future pipeline

Approved source -> metadata and rights validation -> typesetting -> format export -> visual and accessibility inspection -> owner approval -> immutable edition record -> catalogue update. Record source revision, tool versions, artifact hashes and license notices when tooling exists. Test locally before publication; no automated public release without approval.

## Visual direction

Develop a recognizable institutional system later: wordmark, type hierarchy, cover grid, publication colophon and accessible website palette. Individual heteronyms may have distinct design vocabularies within or outside that system. Do not choose a logo, palette or font before the visual campaign.

## Acceptance gates for future implementation

Validate references, metadata and rights; verify outputs open, navigation works, fonts/assets are authorized, cover and text render correctly, and the release manifest matches actual files. Confirm public deployment only after explicit authorization. A successful build is not an editorial approval.
