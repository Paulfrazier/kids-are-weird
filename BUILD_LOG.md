# Build Log — Kids are weird.

> Append an entry whenever you change this site. Newest first.

## 2026-06-06 — Initial build

**Prompt:** kids are weird, thinking more like kids say the darnedest things type vibes.

**Problem:** Fairpoint's catalog is all work-comms etiquette. This one stretches the brand
into pure delight: kids say unhinged, profound-sounding things — and so do wellness
influencers and startup founders. The shared failure mode is over-attributing weird
profundity to a credentialed adult when the honest source is a four-year-old, mid-snack.

**Solution:** Scaffolded from `fairpoint-kit/template.html` (Playful Arcade design system)
with a site spec injected into `#site-config`. 40 scenarios across choices kid / guru /
founder. Each scenario is a single quote; you guess which of the three suspects said it.

**Key decisions:**
- Subdomain: `kidsareweird.fairpoint.website`
- Reframed the kit's etiquette mechanic into a "Who said it?" guessing game — the global
  `choices[]` array (the three archetypes) stays fixed; each scenario only varies which is
  `correct`. This fit the data-driven template without any custom code.
- Biased the bank toward `kid` (24 of 40) per the kit's default-choice convention, with 8
  guru-correct and 8 founder-correct scenarios as the "narrow legit case for the tempting
  choice" — kept honest because gurus and founders genuinely do say unhinged things too.
- Every quote is written to be cross-plausible across all three suspects; the `why` for each
  wrong choice names the tell (the giveaway word or move).

**Changed files:** `index.html`, `spec.json`, `CONTRIBUTING.md`, `BUILD_LOG.md`, `.gitignore`
