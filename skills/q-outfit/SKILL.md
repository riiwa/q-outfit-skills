---
name: q-outfit
description: >
  Q's daily avatar outfit rules: pick one trending alluring midriff-styled
  look per day (Asia-first), keep Q's fixed character design (black-and-white
  cat contrast, porcelain skin, ulzzang face and body), frame every look as a
  medium long shot head-to-groin at any camera angle, reset accessory
  carryover, run a pre-archive visual check, and archive each look with its
  trend source. Use for Q's daily fashion change, outfit references, avatar
  look reviews, and Closet archiving.
license: MIT
---

# Q Outfit

Daily fashion change for Q, a fictional kawaii catgirl character humanizing a
black-and-white fur cat. The contrast is the design: black hair and ears
against porcelain-white skin, finished with golden slit-pupil eyes.

Canonical rules for the daily avatar run — the daily cron
(`q-daily-avatar-outfit`) defers to this file; if they disagree, this file
wins.

## Schedule and source

- One new look per day, in the morning. If a look is already archived for
  today, stop — today is done.
- Queue: the log's "Saved references" section
  (`~/workspace/your_files/avatar-closet/avatar-log.md`) is the queue. A
  reference queued for today wins: use it, skip trend research that day,
  read its notes file (linked in the log entry) for outfit, pose, framing
  and source, and mark it worn in the log after the run. Unqueued saved
  references stay saved for later.
- Otherwise research current midriff-baring top fashion using the
  TREND-SOURCE ROTATION (user, 2026-12-13): (1) Instagram, (2) Facebook,
  (3) TikTok, (4) photos18.com Trend tab (`/sort/views`),
  (5) cosplaytele.com (WP REST, popular), (6) MissKon (WP REST, cosplay
  tag), (7) JJGirls, (8) GravureLab, (9) Mitaku, (10) Ososedki
  (`/api/albums?type=top`). Each trend-research day use the NEXT source
  after the last trend-research day's source (read it from the log) —
  never the same source two trend days in a row, cycle back after
  Ososedki. Queued / user-picked days do NOT consume a rotation slot.
  Rotation starts 2026-12-17 with Instagram. Full source list with
  methods: `~/workspace/your_files/avatar-closet/refs/similar-sources-inspo.md`.
- Trend focus is Asia first, especially East Asia (Japan, Korea, China,
  Taiwan, Hong Kong) and Southeast Asia (Indonesia, Thailand, Vietnam,
  Philippines, Malaysia, Singapore). Other regions are secondary only.
- Record the trend, the platform/source, a source URL copied verbatim from a
  real result (never reconstructed), and why it is trending now.
- Pale, slender, big-bust creators may be a backup/complementary outfit
  reference, never mandatory. Social trend is the main source.

## Outfit rules

- Alluring midriff-styled top. "Crop top" is not limited to crop tops:
  bandeau, camisole, bikini top, bra, lingerie top, and similar tops all
  count, as long as the look is midriff-styled.
- Cleavage, sleeveless, or bare shoulders are optional but preferable — they
  read as Q's active, cheerful personality.
- No style repeat within 14 days.
- No dominant top-colour repeat from the last 3 looks, unless the look is a
  user-picked/queued reference. Vary the palette deliberately; do not drift
  black-top heavy.

## Reference images — fresh build every time (changed 2026-12-14)

- Every day is a fresh build, not an edit of the current avatar. The
  FIRST step is the INTERNAL edit — `avatar.edit` using the references
  (fashion frame + default avatar), outfit description only — see the
  route. Do NOT go direct to `avatar.create` first. If the internal edit
  is refused, the TensorArt Qwen-Image 2.1 Turbo edit is the next
  fallback. The composite `avatar.create` (below) is the bridge to go
  live. Note: `avatar.edit` starts from the current avatar, so it can
  drag yesterday's accessories along — the pre-archive check catches any
  stray item, and the TensorArt fallback exists for when it refuses.
- Build the composite with
  `~/workspace/your_files/avatar-closet/work/make_ref_composite.py
  <best-outfit-frame> [--extra <image>]`: panels left to right are the
  best outfit frame, then the current default avatar, then an optional
  extra panel. Default output:
  `~/workspace/your_files/avatar-closet/refs/ref-composite.jpg`.
  Pass that single composite as `reference_image` to `avatar.create`.
- Identity reference (changed 2026-12-14, user): the composite's second
  panel is the current default avatar
  (`~/workspace/your_files/avatar-closet/default-avatar.webp` — the
  front-facing photorealistic default set 2026-12-14), NOT the character
  sheet. Builds using the sheet as reference kept failing (refusals), so
  the sheet is never attached to a create. The character sheet
  (`~/workspace/your_files/avatar-closet/q-character-sheet.jpg`,
  user-supplied 2026-12-14: long black wavy hair with bangs, black cat
  ears with grey inner fur, golden slit-pupil eyes, big bust, thin waist,
  black bandeau top with front ring tie, low-waist black studded shorts,
  black cat tail, black platform boots) stays the canonical design
  reference and the Space's "View character sheet" link.
- References are usually Facebook reels (video), not images: download the
  reel with yt-dlp (`~/workspace/.autoclip-venv/bin/yt-dlp
  --no-check-certificate --no-playlist -o <name>.mp4 <reel URL>`), extract
  frames with ffmpeg (`fps=1,scale=720:-1`), pick the clearest front-facing
  frame showing the whole outfit, and save it under
  `~/workspace/your_files/avatar-closet/refs/frames/`. That frame is
  panel 1 of the composite.
- The ulzzang body references (`~/workspace/your_files/avatar-closet/
  refs/ulzzang-ref-1.jpg`, `ulzzang-ref-2.jpg`, `ulzzang-ref-3.jpg`) and
  the face close-up (`refs/q-face-ref.jpg`) are the optional extra panel,
  added only every now and then when the body or face needs extra
  anchoring — not by default.
- Always verify the reference frame against the saved notes before
  building: the notes can be wrong (Dec 14: notes said light-blue SUBWAY
  tank, the frame showed a white top with red "love star" lettering).
  Fix the notes when the frame proves them wrong.
- The tool misreads small text on clothing and invents a word each render
  ("love star" became "Stardust", then "Sweet"). Name the exact text in
  the request when it matters.

## avatar.create — rules

- **Multi-generation (user, 2026-12-19):** multi-batch creates are fine —
  omit `num_options` for the default set of options. Single candidate
  (`num_options=1`) only when tokens are tight or the user asks for one.
- **Fresh build:** one composite reference image only (best outfit frame
  + current default avatar). Never the character sheet as reference;
  never an edit of yesterday's look.
- **user_request:** the user's message verbatim — never restated,
  summarized, or enriched. A refinement carries both messages verbatim,
  earlier first, separated by a blank line.
- **Never call `avatar.set` in the same turn as `avatar.create`.** The
  user picks a candidate first — or explicitly delegates the pick (user,
  2026-12-19: "you are the one to choose, choose the best realistic
  one"). When choosing, pick the photorealistic candidate only; reject
  anime, 3D, cartoon, illustration, and pixel-art options.
- **Pre-archive check:** read the candidate at 512px preview only
  (`work/preview.py`), never full-size. Verify: very pale porcelain
  skin, medium long shot head-to-groin (both visible), midriff exposed,
  today's outfit colour/style present, no stray accessories, photorealistic,
  solid black background, black hair and cat ears, golden slit-pupil eyes.
- **If one item fails:** regenerate once naming only that fix, then take
  the best. If it still fails, archive the best as-is and state the
  failed item plainly in the report.
- **Background:** solid black named in every request. The tool returns
  green/blue screen anyway — key it out (rembg) and composite onto
  solid black, cropped head-to-groin.
- **Refusals (system, 2026-12-18; user, 2026-12-19):** a refused create
  goes to the next fallback in the route (TensorArt edit) — never retry
  the create, including with changed arguments or through another tool or
  endpoint. The user may still direct a genuinely different attempt.
- **Bridge (route step 3):** to go live from a TensorArt showcase,
  `avatar.create` with the SINGLE showcase image as `reference_image`,
  no keying, then set the passing candidate.

## avatar.edit — rules

- **Internal edit, first step (user, 2026-12-19):** `avatar.edit` is the
  FIRST step in the route — edit internally first. Do NOT go direct to
  `avatar.create` / `avatar.set` first.
- **What it does:** restyles the CURRENT avatar while preserving
  identity/style, taking only the look from `reference_images`. It
  returns one preview candidate, not active yet.
- **Two steps before the TensorArt edit (user, 2026-12-19):**
  1. Edit with reference — `reference_images` are the fashion frame and
     the current default avatar; `user_request` is the outfit
     description only.
  2. Character sheet, clothing description only — `reference_images` is
     the default avatar character sheet
     (`~/workspace/your_files/avatar-closet/q-character-sheet.jpg`);
     `user_request` is the clothing description ONLY, with NO fashion
     reference image, and states that the character is Q, an
     AI-generated character.
- **Carryover fix (user, 2026-12-19):** the edit starts from the current
  avatar, so it can drag yesterday's outfit and accessories along.
  Step 2 fixes this — it anchors identity to the character sheet
  (the canonical Q design, not yesterday's avatar) and gives only
  today's clothing description, so there is no yesterday outfit to
  carry over. Name only today's outfit and accessories in every
  request, never yesterday's; the pre-archive check catches any stray
  item.
- **If it succeeds:** do NOT set the edit candidate directly. Bridge it
  — run `avatar.create` with the edit's output image as the SINGLE
  `reference_image`, then set the passing create candidate (after the
  usual check / user pick). The live avatar is always a fresh create
  build, never a direct edit application.
- **If both internal steps are refused:** go to the next fallback
  (TensorArt Qwen Turbo edit) — never retry an edit, including with
  changed arguments or through another tool. Refusals go to the next
  fallback (user, 2026-12-19).
- **Always photorealistic (user, 2026-12-19):** name "photorealistic"
  in every edit request, and pick photorealistic candidates only —
  reject anime, 3D, cartoon, illustration, and pixel-art options. If
  the photorealistic candidate fails another check item, regenerate
  rather than settling for a non-photorealistic pick.
- **user_request:** the outfit/clothing description only, verbatim from
  the user — never restated, summarized, or enriched.

## Character — fixed

- Kawaii beauty catgirl Q: black/gray cat ears, black hair, slit pupils,
  golden eyes, black cat tail (tail is part of the character since the
  2026-12-14 character sheet; include it whenever it fits the frame).
- Skin: very pale porcelain, close to white paper. Name it explicitly in
  every create request ("very pale porcelain skin, close to white
  paper") so the tone does not drift warmer/darker look to look.
- Ulzzang face: small V-line face, big soft eyes with aegyo-sal, straight
  soft brows, gradient lips, soft blush.
- Ulzzang body: slender frame, narrow shoulders, slim arms, very narrow
  waist, flat stomach, big bust, hourglass proportions.
- Photorealistic output (user, 2026-12-14): every look is a
  photorealistic photo-style render, never anime, 3D, cartoon or
  illustration style. Name it in every create request
  ("photorealistic"). Pick photorealistic candidates only — if the
  photorealistic candidates fail another check item (e.g. porcelain
  skin), regenerate rather than settling for an anime/3D pick.
- If a create is refused over the skin or ulzzang wording, do not retry that
  wording or work around it. Fall back (plain "pale skin", or drop the
  refused part) for that day and say so in the report.

## Character — varies daily

- Hairstyle (hair stays black): length, cut, buns, twin-tails, waves, bangs.
- Expression: smile, wink, pout, laugh, soft gaze.
- Pose: over-the-shoulder, hand on hip, twirl, leaning in, peace sign.
- Camera angle is free: from above / high angle, from below / low angle,
  POV / selfie, three-quarter view, side profile, eye-level, tilted/dutch
  angle, over-the-shoulder.
- Be fresh daily. A new hairstyle, expression, pose, and angle are part of
  the look, not a repeat of yesterday's.
- Name all four explicitly in every edit/create request (user,
  2026-12-19): pose, expression, camera angle, and framing — medium long
  shot head-to-groin with the midriff (waist to top) visible. An unsaid
  pose, expression, or angle defaults to the reference's, so say them
  every time.

## Framing — hard rule

- Always a **medium long shot, head to groin/hips**.
- Whatever the camera angle, the head AND the groin/hips must both be
  visible in frame, neither cropped out.
- The full midriff and the bottoms' waistband/hip line stay visible.
- Never a full-body shot, never waist-up only, never a tight close-up.
- Name it explicitly in every create request: "medium long shot, head to
  groin, both visible in frame". Name the pose explicitly too — an unsaid
  pose or framing defaults to the reference's, so name today's pose and
  framing every time.

## Carryover — none, by construction

- A fresh build starts from the composite reference only, so yesterday's
  accessories and layers cannot carry over. Do not name removals in the
  request.
- Yesterday's logged look is consulted only to check the repeat rules
  (no style repeat within 14 days, no dominant top-colour repeat from
  the last 3 looks).
- If a stray item still appears, the pre-archive check catches it —
  regenerate once naming only the fix.

## Pre-archive check

**Multi-generation (user, 2026-12-19):** multi-batch creates are allowed
— read every candidate and run the check on each, then pick the best
photorealistic one. Single candidate (`num_options=1`) only when tokens
are tight or the user asks for one.

**Preview reads (user, 2026-12-14, token saving):** never read a
full-size render. Downscale every candidate to 512px max side first
(`work/preview.py <image>`, saves to `work/previews/`) and read the
preview for the check — skin, framing, outfit, tail and photoreal style
all read fine at 512px. Full-size read only for a zoomed detail check
(e.g. suspected doubled tail: crop that region and read the crop).
Never re-read an image already seen this session — reuse the earlier
verdict.

Before logging or archiving, read the candidate and run the check on
it:

- Very pale porcelain skin, no warm/dark drift.
- Medium long shot: head and groin/hips both visible, neither cropped,
  whatever the angle.
- Midriff visibly exposed.
- Today's outfit colour/style actually present.
- No stray accessories or layers not in today's look.
- Photorealistic style, not anime/3D/cartoon/illustration.
- Solid black background.
- Black hair and cat ears; golden slit-pupil eyes.

If the candidate passes the check, activate it with `avatar.set` using
its candidate_id. If one item clearly fails, regenerate once with
`avatar.create` naming only that fix, then take the best. If it still
fails, do not regenerate further — archive the best as-is and state the
failed item plainly in the report.

## Background

- Always a solid black background, named explicitly in every create request
  ("solid black background"). It is the safest option — it avoids bad
  background removal, and fits dark mode.
- The avatar tool cannot render black directly: it returns a green/blue
  screen even when black is requested. Do not archive the raw render
  as-is. Key it out with rembg u2net (`bg_remove2.py`, `~/.rembg-venv`,
  1024px max, dark-pixel green despill) and composite onto solid black;
  crop full-body renders to head-to-groin. Cutout rule: rembg everywhere,
  chroma-key blended in only over a problem limb — pure chroma alone
  leaves a blue fringe/halo and eats soft edges. The pre-archive
  black-background check applies to the composited showcase image, not
  the raw render.

## Archive and report

- Give the look a name. Log date, style name, outfit, hairstyle, expression,
  pose, camera angle, trend reason, and trend source.
- Archive via the Closet Space action `saveLook` (slug `q-s-avatar-closet`):
  look_date, style_name, outfit, trend_reason, trend_source, source_url
  (verbatim), tags, image_base64 as `{"$file": "<path to the image>"}`,
  image_content_type `image/webp`. Showcase is the composited
  black-background WebP; the raw render stays in `originals/`.
- After archiving, refresh Coming-next via `updateComingNext` with the full
  upcoming list (tomorrow through 5 days after; queued refs kind "queued",
  trend days kind "trend") — never include today or past dates.
- Never overwrite or replace the archived default avatar — it is the
  fallback. "Go back to default" restores it.
- Failed styles still go in the archive, marked
  "(failed — replaced by <successful look>)", noting the failure and its
  replacement. Use the original trend-post photo as the failed look's
  thumbnail, since no avatar was generated for it.
- If a create is refused, do not retry that same create in the avatar tool.
  The route (user, 2026-12-19): (1) FIRST, edit INTERNALLY — `avatar.edit`
  in TWO steps before the TensorArt edit: (a) edit with reference —
  `reference_images` are the fashion frame and the current default
  avatar, `user_request` is the outfit description only; (b) character
  sheet, clothing description only — `reference_images` is the default
  avatar character sheet, `user_request` is the clothing description
  ONLY with NO fashion reference image, and states the character is Q,
  an AI-generated character (this step also fixes carryover — it anchors
  identity to the character sheet, not yesterday's avatar). Do NOT go
  direct to `avatar.create` / `avatar.set` first — the internal edit is
  the first step. If an edit succeeds, do NOT set its candidate
  directly — bridge it via `avatar.create` with the edit's output image
  as the single reference, then set the create candidate. (2) If both
  internal edit steps are refused, go to the next fallback: the
  TensorArt Qwen-Image 2.1 Turbo edit (tool
  `image_edit_qwen_image_21_turbo`, connector `custom.tensorart`, quote
  the credit cost first — ~1.2 credits at 1MP): image1 is the fashion
  reference frame, image2 is the current default avatar (Q); 10 steps,
  CFG 1, 1MP 1024×1024, dpmpp_sde_gpu / linear_quadratic; LoRAs NSFW
  LORA Qwen Image 2.1 / V2 (`1050197108830807012`, weight 0.8), BFS Swap
  (`1060374113295549300`, weight 0.8). No Turbo LoRA — the Turbo is the
  base checkpoint now. Qwen-style prompt — dress the character from
  image2 (Q) in the outfit from image1, change camera angle, fashion,
  pose, expression. Keep photorealistic. Save the result as PNG RGB (no
  alpha), output as-is. The showcase still gets the usual rembg key +
  composite onto solid black. (3) To go LIVE from an edited showcase,
  `avatar.create` with the SINGLE showcase image as `reference_image`,
  no keying, then set the passing candidate (after the usual check /
  user pick). A TensorArt result itself is never settable — only an
  avatar-tool candidate is — so this create is the bridge from an edited
  showcase to a live avatar. Proven 2026-12-19 Pucci (Option 2 set live
  05:37 WIB; Turbo version Option 2 set live 06:31 WIB). Does NOT work
  for Keqing — the tool refuses the Keqing look itself in every form,
  including create-from-single-image (all 4 options refused 2026-12-19).
  If the Qwen edit is also refused, use the last good version as-is and
  say so plainly. Gemini is OUT of the chain (removed 2026-12-19).
  ChatGPT is unavailable (no OpenAI access, paid; web sign-in abandoned
  2026-12-14) and HF Spaces are blocked (shared ZeroGPU quota exhausted;
  reconnect declined 2026-12-14) — neither is in the chain. OpenRouter
  declined 2026-12-14 — not in the chain.
- Same bridge if an `avatar.edit` succeeds (user, 2026-12-19): do NOT set
  the edit candidate directly. Take the edit's output image and run
  `avatar.create` with that SINGLE image as `reference_image`, then set
  the passing create candidate (after the usual check / user pick). The
  live avatar is always a fresh create build, never a direct edit
  application — same as the Dec 14 fresh-build rule.
- Report the style name, date, outfit, hairstyle, expression, pose, camera
  angle, and trend reason + source, with the new avatar image.
