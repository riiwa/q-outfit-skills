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

## Schedule and source

- One new look per day, in the morning. If a look is already archived for
  today, stop — today is done.
- A saved outfit reference queued for today wins: use it and skip trend
  research that day. Unqueued saved references stay saved for later.
- Otherwise research current midriff-baring top fashion using the
  TREND-SOURCE ROTATION (user, 2026-12-13): rotate through the pool so the
  looks keep mixing — (1) Instagram, (2) Facebook, (3) TikTok,
  (4) photos18.com Trend tab (`/sort/views`), (5) cosplaytele.com
  (WP REST, popular), (6) MissKon (WP REST, cosplay tag), (7) JJGirls,
  (8) GravureLab, (9) Mitaku, (10) Ososedki (`/api/albums?type=top`).
  Each trend-research day use the NEXT source after the last
  trend-research day's source (read it from the log) — never the same
  source two trend days in a row, cycle back after Ososedki. Queued /
  user-picked days do NOT consume a rotation slot. Rotation starts
  2026-12-17 with Instagram. Full source list with methods:
  `~/workspace/your_files/avatar-closet/refs/similar-sources-inspo.md`.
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

## Reference images (learned 2026-12-14, Subway redo)

- Pass reference images to `avatar.edit` via `reference_images` (up to 4):
  the character sheet is the focus in every edit — attach it every time.
  When the reference is a trend reel/look, pass its frame first (outfit
  from the frame), then the character sheet (face, body and ears from the
  sheet). Order: outfit frame, character sheet.
- Character sheet (canonical, set 2026-12-14, user-supplied):
  `~/workspace/your_files/avatar-closet/q-character-sheet.jpg` — Q's
  full character sheet: long black wavy hair with bangs, black cat ears
  with grey inner fur, golden slit-pupil eyes, big bust, thin waist, black
  bandeau top with front ring tie, low-waist black studded shorts, black
  cat tail, black platform boots. Attach it in every edit so the face,
  body and ears stay consistent look to look.
- The ulzzang body references (`~/workspace/your_files/avatar-closet/
  refs/ulzzang-ref-1.jpg`, `ulzzang-ref-2.jpg`, `ulzzang-ref-3.jpg`,
  user's Pinterest body refs: tall, slender, very slim waist, big bust,
  hourglass, long midriff) and the face close-up
  (`refs/q-face-ref.jpg`, cropped from the sheet's center portrait) are
  attached only every now and then, when the body or face needs extra
  anchoring — not by default, and never all at once (4 references max).
- References are usually Facebook reels (video), not images: download the
  reel with yt-dlp (`~/workspace/.autoclip-venv/bin/yt-dlp
  --no-check-certificate --no-playlist -o <name>.mp4 <reel URL>`), extract
  frames with ffmpeg (`fps=1,scale=720:-1`), pick the clearest front-facing
  frame showing the whole outfit, and save it under
  `~/workspace/your_files/avatar-closet/refs/frames/`.
- Body references, attached only every now and then, when the body needs
  extra anchoring — not by default:
  `~/workspace/your_files/avatar-closet/refs/ulzzang-ref-1.jpg`,
  `ulzzang-ref-2.jpg`, `ulzzang-ref-3.jpg` (user's Pinterest body refs:
  tall, slender, very slim waist, big bust, hourglass, long midriff).
- Always verify the reference frame against the saved notes before editing:
  the notes can be wrong (Dec 14: notes said light-blue SUBWAY tank, the
  frame showed a white top with red "love star" lettering). Fix the notes
  when the frame proves them wrong.
- The tool misreads small text on clothing and invents a word each render
  ("love star" became "Stardust", then "Sweet"). Name the exact text in the
  request when it matters.

## Character — fixed

- Kawaii beauty catgirl Q: black/gray cat ears, black hair, slit pupils,
  golden eyes, black cat tail (tail is part of the character since the
  2026-12-14 character sheet; include it whenever it fits the frame).
- Skin: very pale porcelain, close to white paper. Name it explicitly in
  every image-edit request ("very pale porcelain skin, close to white
  paper") so the tone does not drift warmer/darker look to look.
- Ulzzang face: small V-line face, big soft eyes with aegyo-sal, straight
  soft brows, gradient lips, soft blush.
- Ulzzang body: slender frame, narrow shoulders, slim arms, very narrow
  waist, flat stomach, big bust, hourglass proportions.
- Build the look with that face and body from the start. Do not body-edit
  afterwards.
- If an edit is refused over the skin or ulzzang wording, do not retry that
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

## Framing — hard rule

- Always a **medium long shot, head to groin/hips**.
- Whatever the camera angle, the head AND the groin/hips must both be
  visible in frame, neither cropped out.
- The full midriff and the bottoms' waistband/hip line stay visible.
- Never a full-body shot, never waist-up only, never a tight close-up.
- Name it explicitly in every edit request: "medium long shot, head to
  groin, both visible in frame". Name the pose explicitly too — image tools
  keep whatever the request does not mention, so an unsaid pose or framing
  carries over from yesterday.

## Carryover — do not point at yesterday's outfit

- Do NOT name yesterday's outfit or accessories in the edit request.
  Name today's outfit and accessories only; the character sheet plus
  today's description define the look.
- Yesterday's logged look is consulted only to check the repeat rules
  (no style repeat within 14 days, no dominant top-colour repeat from
  the last 3 looks) — never to point at its items in the request.
- Leftover accessories or layers are caught by the pre-archive visual
  check instead, not by naming yesterday's items.

## Pre-archive check

Before logging or archiving, look at the generated image and verify:

- Very pale porcelain skin, no warm/dark drift.
- Medium long shot: head and groin/hips both visible, neither cropped,
  whatever the angle.
- Midriff visibly exposed.
- Today's outfit colour/style actually present.
- No leftover accessories or layers from yesterday.
- Solid black background.
- Black hair and cat ears; golden slit-pupil eyes.

If one item clearly fails, make ONE corrective edit naming only that fix,
then check again. If the correction is
refused or the item still fails, do not retry further or work around it —
archive the look as-is and state the failed item plainly in the report.

## Background

- Always a solid black background, named explicitly in every edit request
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
- Archive the composited black-background WebP showcase image; keep the
  raw render separately in `originals/`.
- Never overwrite or replace the archived default avatar — it is the
  fallback. "Go back to default" restores it.
- Failed styles still go in the archive, marked
  "(failed — replaced by <successful look>)", noting the failure and its
  replacement. Use the original trend-post photo as the failed look's
  thumbnail, since no avatar was generated for it.
- If an edit is refused, do not retry that same edit in the avatar tool.
  Refusal fallback chain (user, 2026-12-14, narrowed 2026-12-14): if a
  reference-based edit is refused, try the same edit in Gemini's image
  editor (Nano Banana); if still refused, use the last good version as-is
  and say so plainly. The ChatGPT step is unavailable — no OpenAI access
  (paid), web sign-in route abandoned 2026-12-14 — and HF Spaces are
  blocked (shared ZeroGPU quota exhausted, token can't reach *.hf.space;
  reconnect declined 2026-12-14). This does NOT cover the 2026-12-05
  refused wordings (very pale albino skin / more East Asian ulzzang face
  wording) — those are never retried anywhere, in any tool.
- Report the style name, date, outfit, hairstyle, expression, pose, camera
  angle, and trend reason + source, with the new avatar image.
