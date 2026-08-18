# Social Post Standards — Gerard Filitti (personal account)

The standard for turning headlines from the aggregator feed into personal social posts.

## Account & framing
- Posts go out on Gerard's **personal** account. **No Jew-Hatred Today branding, no website, no outlet logos.**
- Format is Gerard's **own commentary on the article**, not a headline announcement.
- Platforms: **X and Instagram.** (Not LinkedIn.)

## Voice
- Follow the `filitti-voice` skill. Verdict-first, exact numbers, single hyphens (no em dashes), no exclamation points, every rhetorical question answered.
- Facts get verified against a primary source before posting; unconfirmed figures are flagged, never guessed.

## Asset — headline-hero card (THE STANDARD)
- Generator: `card_template.py` in this folder. 1080x1080 (works for X and IG).
- **The article headline is the hero:** serif (Caladea Bold), dark ink on white, styled like a news clipping, with a red `SOURCE | DATE` kicker above it.
- **Dark panel below** carries `GERARD FILITTI` and his one-line statement (Lato Black, white). Statement is optional — omit for a headline-only card.
- **No quotation marks.** No branding. Clean.
- Palette: ink `#141A`, red `#D62027`, dark panel `#14161C`.

## Packet section order (per story)
Heading, source line, headline-hero card, X copy, then the **article URL** for that post (plain clickable text, labeled "Article URL:"), then the **X hashtags** (the article URL comes immediately before the hashtags), then the Instagram caption, then the VERIFIED note.

## Hashtags (X — also fine on Instagram)
- **Never use `#NeverAgain`.**
- `#Antisemitism` — use freely.
- `#EndJewHatred` — use occasionally, not every post.
- Otherwise tailor to the story (e.g., `#IRGC`, `#Iran`, `#UK`, `#France`, `#HateCrimes`).

## Output location & filenames
- All deliverables (the .docx packet and every card PNG) go in **`~/Downloads/Claude-Social Media/`**. Do not write render byproducts or temp files there.
- **Every output filename must carry a run timestamp `YYYY-MM-DD-HHMM` (ET)** so nothing ever overwrites a previous file. Examples: `card_uk_irgc_2026-07-14-0805.png`, `Social Post Drafts - Personal - 2026-07-14-0805.docx`. This applies to anything that would otherwise share a name.

## READY files (ALWAYS save the finished post to disk)
As soon as a post's copy and card are finalized - before or regardless of whether staging to X succeeds - write a plain-text READY file so any session (or Gerard) can stage it later, even if the browser tools fail.
- Location + name: `~/Downloads/Claude-Social Media/<slug>-post-READY-<YYYY-MM-DD-HHMM>.txt`.
- Contents, in this order:
  1. A one-line header: personal account, X thread draft, do not re-draft / do not ask about format, follow this standards file.
  2. `=== MAIN POST ===` then the exact final X copy (including hashtags).
  3. `=== CARD IMAGE (attach to main post) ===` then the full path to the card PNG.
  4. `=== REPLY URL (second post) ===` then the article URL.
  5. For batch posts, also `=== INSTAGRAM CAPTION ===` with the IG version.
- Never let a finished post live only in chat. The READY file is the durable source of truth; staging to X is just delivery.

## Schedule
- Runs automatically at **10:00 AM and 3:00 PM ET daily** (scheduled task `social-post-drafts`).

## On-demand: single URL -> post
- When Gerard drops in an article URL, build a post from just that article (no feed needed): read the article (use the Chrome connection for paywalled sites like NYT, where his logged-in session sees the full text), verify the facts, then produce the X post + Instagram caption + hashtags + a headline-hero card, with the article URL as the reply.
- **Default action: stage as an X thread draft** (same as the batches) - never publish unless Gerard says "publish this one" for that specific post.
- Save the card (and any packet) into `~/Downloads/Claude-Social Media/` with a timestamped filename.
- **Write the READY file first, then stage.** The moment the copy and card are final, save the `-READY.txt` file (see "READY files" above). Only then attempt to stage to X. If staging fails, the finished post is already safe on disk and can be staged from any session.

## X staging (unattended)
- After building the packet, each selected story is staged as an X **thread draft**: main post = commentary + hashtags + headline-hero card; second post (reply) = the article URL. Saved as a draft, **never published**.
- If Chrome is closed, not logged into X, or the composer can't be reached, staging stops without posting, the packet is still saved, and Gerard is notified which stories are pending so he can reconnect and re-run the task.

## Workflow (human-in-the-loop for now)
1. Read the live feed (SIREN + top stories).
2. Draft X post + Instagram caption in Gerard's voice; add X hashtags.
3. Generate a headline-hero card per post via `card_template.py`.
4. Assemble a review packet (.docx). **Nothing auto-posts** until Gerard approves.

## Editorial stance (Gerard's point of view)
When a story touches the Trump Administration's actions on antisemitism, campus enforcement, civil-rights investigations, visa/deportation of foreign agitators, or related policy, frame it from Gerard's position:
- He is **generally supportive of the Administration's efforts.** Enforcement tools - subpoenas, funding conditions, Title VI and Title VII actions, consent decrees, removals - are treated as legitimate and welcome, not sinister.
- His **standing critique is that they do not go far enough** and do too little to force substantial, systemic change. When he criticizes, the charge is that the action is too limited or too timid, never that it goes too far.
- He credits the Administration for **doing far more than the Biden Administration did.**
- **Retreats, withdrawals, or climbdowns are losses, not wins.** Example: the EEOC dropping the Penn subpoena is a retreat that shields the institution, not a victory for Jewish safety. The subpoena itself - narrow, drawn from lists Penn already held, aimed at protecting Jews on a campus that met Jew-hatred with deliberate indifference - was appropriate and should have been enforced.

Note: this stance is recorded here because it is read at the start of every social run. To apply it to broadcast prep, op-eds, and other Filitti-voice work, add the same note to the `filitti-voice` skill via Settings > Capabilities (skill files cannot be edited from a Cowork session).

## Voice edits learned (from Gerard's own published changes)
Apply these to future drafts so they land closer to final.

- **Cut softening concessions in short social posts.** On the CAIR post (Aug 3, 2026) Gerard deleted the sentence "Those questions deserve a fair hearing, and they will get one." Go straight from the opponent's move to the rebuttal. Keep a steelman/concession only when it is load-bearing; default to cutting the fairness caveat in social posts.
- **"follow suit" over "follow."** He changed "every other state should follow" to "follow suit."
