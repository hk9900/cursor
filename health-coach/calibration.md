# Logging calibration (accuracy over feel-good)

Locked **1 Nov 2026 (W4)** after reconciling Notes deficit vs Sunday scale.  
Hassan asked for **accuracy, not flattering lows**. Update this file on every Sunday weekly log.

## Empirical finding (W1 → W11)

| Signal | Rating | Bias |
|--------|--------|------|
| Fitbit Air / Google Fit **total burn** | Direction strong · absolute soft | Likely **~10–15% high** on walk weeks |
| Food Log / Notes **intake** | Trend strong · absolute soft | Likely **~10–15% low** (oil + starch + “light” assumptions) |
| Notes **deficit** (burn − intake) | Soft as raw fat predictor | W1→W4 ≈ **1.4×**; **W5 ≈ 0.89×**; **W6 ≈ 2.7×**; **W7 ≈ 1.76×**; **W8 ≈ 1.28×**; **W9 ≈ 0.95×**; **W10 ≈ 4.0×**; **W11 ≈ 1.49×** (rolling W10+W11 ≈ **1.91×**) |

- W1→W4 scale: **−2.3 kg**. Notes deficit sum ≈ **25.6k kcal** → predicts **~3.3 kg** fat @ 7,700 kcal/kg.
- **W5 (8 Nov):** deficit **8,921** → pred **~1.16 kg** · scale **−1.3 kg** · ratio **~0.89** → hold.
- **W6 (15 Nov):** deficit **8,210** → pred **~1.07 kg** · scale **−0.4 kg** · ratio **~2.7** · rolling W5+W6 ≈ **1.31** → **tighten** ambiguous sauces/pasta.
- **W7 (22 Nov):** deficit **10,883** → pred **~1.41 kg** · scale **−0.8 kg** · ratio **~1.76** · rolling W6+W7 ≈ **2.07** → **tighten** unweighed salan/gravy (Notes also −1 meal).
- **W8 (29 Nov):** deficit **9,873** → pred **~1.28 kg** · scale **−1.0 kg** · ratio **~1.28** · rolling W7+W8 ≈ **1.50** → **tighten** one step on unweighed qorma/qeema/salan portions (hold spray).
- **W9 (6 Dec):** deficit **11,681** → pred **~1.52 kg** · scale **−1.6 kg** · ratio **~0.95** · rolling W8+W9 ≈ **1.08** → **hold** (shopping NEAT kept burn high with no formal walks).
- **W10 (13 Dec):** deficit **6,169** → pred **~0.80 kg** · scale **−0.2 kg** · ratio **~4.0** · rolling W9+W10 ≈ **1.29** → **tighten** multi-starch / sweets / unweighed extras (intake ~1,785 + no walks; water noise likely).
- **W11 (20 Dec):** deficit **11,475** → pred **~1.49 kg** · scale **−1.0 kg** · ratio **~1.49** · rolling W10+W11 ≈ **1.91** → **tighten** unweighed household mixed plates (Notes matched chat logs 13–19 Dec).
- W4/W6/W10 (no walks): burn dropped — Fitbit **direction** trusted; don’t eat burn back. W9/W11 no-walk: burn stayed high — trust direction, still don’t eat burn back.

**Planning rule:** treat Notes deficit × **~0.65–0.75** when forecasting fat loss (still useful on multi-week windows). Judge the cut by **scale + waist**, not deficit cosplay.

## Cook-fat default (locked 2 Nov 2026)

Hassan confirmed: **via spray for ~last 3 weeks** (≈ since mid-Oct).  
→ Default household sabzi / bhujia / gosht / qatliyan / shallow cook = **1 spray** (~5–10 kcal), **not** ladle oil — unless he says pot oil, tarka, baghaar, or “oily.”

## Active logging nudges (apply until next Sunday says otherwise)

Bias **up** on ambiguous energy **except** where spray default applies — never invent kcal on pack labels / weighed plain protein.

1. **Sabzi / bhujia / gosht / qatliyan (spray era):** use **spray fat only** (~5–10 kcal on the plate). Do **not** add 9–12 g oil. If he says oily / pot oil / tarka → then use mid–high cut-pot share.
2. **Unweighed medium house roti:** use **~120 kcal · P 4 · C 23 · F 3** (not 115). Big/2-ball still higher.
3. **Mayo / fusion / burger / pasta sauces** (**tightened W6**): if unspecified → **mid–high** drizzle (not light, not shy moderate); if “heavy” keep heavy; never default to “light” for feel-good.
4. **Photo-only plates / takeout pasta–burger:** honest mid–high fat; spray default still applies for home sabzi unless sheen looks ladled.
5. **Labels + weighed AF chicken / egg whites / whey / bread / tostas:** use label math — **no** +10% pad.
6. **Unweighed chicken/anda salan gravy** (**tightened W7**): mid–high plate share (not light gravy); browned/seared eggs → include cook fat unless he says spray-only.
7. **Multi-starch stacks / sweets / butter extras** (**tightened W10**): if Bimbo/tortilla/rice/roti stack or mithai/chocolate extras are unweighed → prefer **mid–high** (not shy); call out starch stacking in notes.
8. **Unweighed household mixed plates** (**tightened W11**): gosht / salan / biryani / bhujia plate with no grams → **mid–high** serving (not a light plate). Spray default still applies unless he says pot oil.

## Sunday weekly-log procedure (mandatory)

When Hassan pastes a weekly Notes row (date · weight · waist · tapes · steps · intake · burn · deficit · motiv):

1. Append the row + derived block in `weekly-metrics.md`.
2. Compute for the week just closed:
   - `predicted_kg = week_deficit_kcal / 7700`
   - `actual_kg = prior_Sunday_weight − this_Sunday_weight` (positive = loss)
   - `ratio = predicted_kg / actual_kg` (if actual ≈ 0, note water/stall; don’t explode the nudge)
3. **Nudge intake logging for the coming week:**
   - `ratio ≥ 1.3` for this week **or** rolling 2-week ratio ≥ 1.3 → **tighten accuracy up** one step (more oil/starch on ambiguous plates). Record in “Nudge log” below.
   - `ratio ≤ 0.7` with clear loss → **ease** one step (were overshooting logs).
   - `0.7–1.3` → hold current nudges.
4. Note Fitbit burn vs walks (motiv / skipped walks) — if burn didn’t move when walks did, flag device oddity.
5. Sync `profile.md`, `docs/data.js`, site UI; state the active nudge briefly in the reply (one line).

## Nudge log

| From week | Ratio (pred/act) | Action | Active defaults |
|-----------|------------------|--------|-----------------|
| W4 review (1 Nov) | W1→W4 ≈ **1.4** | **Raise** oil/roti/sauce assumptions | Oil plate ~9–12 g · roti ~120 · mayo default moderate |
| **2 Nov correction** | User: spray × ~3 weeks | **Override oil default → spray** | Sabzi/gosht = **spray** · roti ~120 · mayo moderate · pot oil only if stated |
| **W5 (8 Nov)** | W5 ≈ **0.89** · W4+W5 rolling ≈ **1.24** | **Hold** | Sabzi/gosht = **spray** · roti ~120 · mayo moderate · pot oil only if stated |
| **W6 (15 Nov)** | W6 ≈ **2.7** · W5+W6 rolling ≈ **1.31** | **Tighten** ambiguous sauces | Sabzi/gosht = **spray** · roti ~120 · mayo/fusion/pasta/burger sauce **mid–high** · pot oil only if stated |
| **W7 (22 Nov)** | W7 ≈ **1.76** · W6+W7 rolling ≈ **2.07** | **Tighten** unweighed salan | Sabzi/gosht = **spray** · roti ~120 · sauces **mid–high** · unweighed salan/gravy **mid–high** · pot oil only if stated |
| **W8 (29 Nov)** | W8 ≈ **1.28** · W7+W8 rolling ≈ **1.50** | **Tighten** unweighed qorma/qeema/salan portions | Sabzi/gosht = **spray** · roti ~120 · sauces **mid–high** · qorma/qeema/salan portions **mid–high** · pot oil only if stated |
| **W9 (6 Dec)** | W9 ≈ **0.95** · W8+W9 rolling ≈ **1.08** | **Hold** | Sabzi/gosht = **spray** · roti ~120 · sauces **mid–high** · qorma/qeema/salan portions **mid–high** · pot oil only if stated |
| **W10 (13 Dec)** | W10 ≈ **4.0** · W9+W10 rolling ≈ **1.29** | **Tighten** multi-starch / sweets / extras | Sabzi/gosht = **spray** · roti ~120 · sauces **mid–high** · qorma/qeema/salan **mid–high** · multi-starch & sweets **mid–high** · pot oil only if stated |
| **W11 (20 Dec)** | W11 ≈ **1.49** · W10+W11 rolling ≈ **1.91** | **Tighten** unweighed mixed plates | Sabzi/gosht = **spray** · roti ~120 · sauces **mid–high** · qorma/qeema/salan **mid–high** · multi-starch & sweets **mid–high** · unweighed gosht/salan/biryani/bhujia plates **mid–high** · pot oil only if stated |

## Takeout refresh (monthly)

Hassan sends a **Takeout slim** zip ~monthly. Ingest with `scripts/ingest_takeout_slim.py` (see `takeout.md`). Latest: **16 Nov 2026** → Fitbit through **13 Nov**. Use export burn/steps for activity ranking vs Notes TILSD; still never eat burn back.

## Fitbit / burn (locked interpretation)

- Quiet / no-walk day: plan ~**2,550–2,650** true TDEE more than raw ~2,629 print
- Walk day: plan ~**2,800–2,900** more than raw ~3,000 print
- **Never** tell him to eat the burn back
- Prefer Fitbit burn over TILSD steps for activity ranking
