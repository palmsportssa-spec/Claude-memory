# Memory for Claude

Claude reads this file at the start of every session in this repository.
Claude: keep it up to date. When we finish something, make a decision, or learn
something worth remembering, add it here, then commit and push.

## About me
- Owner of the sports apparel brand **PALM** (براند ملابس رياضي).
- Wants Claude's help building the brand and the business.

## Preferences
- Writes in Arabic: reply in Arabic.
- Image generation: use Higgsfield only (tried Adobe, didn't like the results).
- **Standing rule for product photos:** whenever the user sends a new product,
  make the 7-shot set in the exact style of `references/palm-raglan-tee/`. Always
  use the SAME model (character) from those photos. Never change the model's
  face, hair, build or look. Only the product changes.
- WhatsApp: connect through WhatSync, for Claude and the agents only. Not Make.
- Social page analysis: use Windsor.ai (switched from Metricool).

## Projects
- **PALM product photography.** Approved reference style (Dec 7): the 7-shot
  Higgsfield e-commerce set for the grey/black raglan training tee. Pure white
  background, ghost mannequin, soft shadowless light, 4:5 vertical. Shots: hero
  front, back, 45° side, full-length on model, waist-up on model, fabric macro,
  logo macro. Use this style for all future products: same model, only the
  product changes. Photos and full spec: `references/palm-raglan-tee/`. Next: shorts (user will send photos).
- **PALM padel look** (Dec 8, made in Higgsfield from the Claude app): padel tee
  (white / dusty mauve split, royal blue raglan stripes and collar), white padel
  shorts, white socks. Tee keeps its ORIGINAL length: the "make it longer" edit was
  cancelled by the user. Details and
  final waist-up photo: `references/palm-padel-tee/`.
- **PALM black/sage look** (Dec 8): tee (black/sage split, peach raglan stripes),
  shorts (black, sage/peach side panels), black socks. Real photos + spec:
  `products/palm-black-sage-look/`. Shot set already made in the Claude app:
  `images/app-2026-12-08/look01-tee-black-sage-peach/`.
- **Dec 8 Claude app work (248 images):** 13 apparel looks (tees, polos, zip
  polos, each with shorts + socks, same model and style) and 2 padel rackets
  (PALM EXTREME 1.0, PALM PRO PRECISION 1.0) with packaging shots. All in
  `images/app-2026-12-08/<look>/`; prompts in `logs/higgsfield-log.md`.
- Uploading photos to Higgsfield from Claude Code needs `upload.higgsfield.ai`
  in the environment's Allowed domains (approval prompts get denied in the app).
- **PALM AI CEO.** Multi-agent system in Claude: a CEO plus analyst, inventory,
  marketing, competitors, product, finance, creative and motion agents. Agent
  names: بتال, داني, أمل سلطان, ماريا. Plan: WhatsApp group with the user and the
  agents, via WhatSync. Status unknown: check how far the group and agent setup got.
- **Social page analysis** (Nov 29): analyze PALM's social page through Windsor.ai.

## Logs
- All Higgsfield images saved as files in `images/<product>/` (raglan tee,
  padel tee, padel shorts, padel socks, padel look on model). `-v2`/`-v3` = redo.
- Higgsfield image log (all generations, prompts, ids, image links):
  `logs/higgsfield-log.md`. Add new generations to it at the end of each session.

## Decisions
- 2026-12-08: Wanted claude-mem, which isn't in the claude.ai plugin catalog.
  Installed Cowork Memory instead. To install the original claude-mem on my own
  computer: `/plugin marketplace add thedotmack/claude-mem`, then `/plugin install claude-mem`.
- 2026-12-08: Use this CLAUDE.md as memory for cloud sessions. Cowork Memory's
  database is lost when a cloud session ends.

## Session log
Newest first. One short entry per session: what we did and what comes next.

- 2026-12-08 (Claude app, 11:34-17:25 UTC, recovered from Higgsfield history):
  13 apparel looks + PALM EXTREME 1.0 and PRO PRECISION 1.0 rackets with
  packaging, 248 images. Saved to `images/app-2026-12-08/`.
- 2026-12-08 (later): downloaded all 29 Higgsfield images into `images/`;
  cancelled the padel tee lengthening; saved the black/sage look photos and spec.
  (The black/sage shot set turned out to be already made in the Claude app.)
- 2026-12-08 (Claude app, ~08:30-08:53 UTC, found in Higgsfield history): made
  the 7-shot sets for the PALM padel tee, white padel shorts and socks; an edit
  lengthening the padel tee was made, then cancelled by the user (original length
  stays). Saved to `references/palm-padel-tee/`.
- 2026-12-08: Set up memory (this repo + CLAUDE.md; Cowork Memory installed but
  its database doesn't survive cloud sessions). Recovered PALM history from
  earlier sessions. Saved the approved raglan tee 7-shot set to
  `references/palm-raglan-tee/` and set the standing rule: same style and same
  model for every product. No new images were generated today.
  Next: user sends the next product (shorts) → make its 7-shot set in Higgsfield.
- 2026-12-07 (Claude app, recovered from notes): approved the 7-shot Higgsfield
  photo set for the PALM raglan tee; worked on the PALM AI CEO agents and WhatSync.
