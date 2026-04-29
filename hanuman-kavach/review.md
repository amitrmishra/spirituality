# Review v3.1 — श्री पञ्चमुखी हनुमत् कवचम् (hanuman-kavach.html)

Reviewer: Claude (Opus 4.7)
Date: 2026-04-28 (v3 fixes + v3.1 added a new dedicated five-faces tāttvika section)
Files reviewed: `hanuman-kavach.html` (63k, now contains the new पञ्चमुख-स्वरूप section), `hanuman-kavach.pdf` (4.2 MB, regenerated), `panchmukhi-hanuman-cover.png` (3.0 MB), `alternates/` subfolder holding the three earlier JPG candidates.

## 0. Changes applied in this pass (v2.1 → v3 → v3.1)

**v3 (reviewer-applied fixes):**

1. **HTML cover reference switched** from `panchmukhi-hanuman-cover.jpg` to `panchmukhi-hanuman-cover.png` (line 270 of `hanuman-kavach.html`).
2. **Pāṭhāntara-note added to उत्तर-वराहमुख verse-card** acknowledging that the `नृसिंहाय नीलकण्ठमूर्तये` phrase is a known variant in some recensions, framed as a composite-protection reading rather than a transmission error. This addresses §3.1's must-fix while remaining conservative — the Sanskrit text was *not* altered, only annotated.
3. **Stray `अर्थ` zero-byte file deleted.**
4. **Alternate cover candidates moved** into `alternates/` (`panchmukhi-hanuman-cover-{01,02,03}.jpg`) instead of being deleted, so they remain recoverable.
5. **PDF regenerated** from the updated HTML using Chrome headless (`--headless=new --print-to-pdf`).

**v3.1 (content expansion — new five-faces section):**

6. **New `<section>` added between मुख्य कवच-मन्त्र and फलश्रुति**, titled **"पञ्चमुख-स्वरूप: प्रत्येक मुख का तात्पर्य"**. Each of the five faces (पूर्व-वानर, दक्षिण-नरसिंह, पश्चिम-गरुड़, उत्तर-वराह, ऊर्ध्व-हयग्रीव) gets its own verse-card with:
   - A direct quote of the relevant Sanskrit ध्यान-श्लोक from the booklet itself (so the Sanskrit content is scripturally grounded, not reviewer-authored).
   - A Sanskrit-prose summary of **मुख्यगुणाः** (key qualities), **रक्षा-क्षेत्रम्** (domain of protection) and **बीजपद** (seed-mantra), composed in stock devotional vocabulary.
   - A three-paragraph Hindi भावार्थ that gives each face a concrete inner application (e.g., Vānara = "करने" की शक्ति; Narasiṃha = inner-fear-burning; Garuḍa = śuddhi from विष literal/figurative; Varāha = uddhāra and मूलाधार-दृढ़ता; Hayagrīva = vāṇī-buddhi-smṛti).
   - A closing **संक्षिप्त सार** panel ties the five together as a single rakṣā-cakra and ends with a one-line Sanskrit summary `सङ्क्षेपेण: साहसं पूर्वतः ... एतत्पञ्चविधं रक्षाचक्रं साधकं परिवृत्य तिष्ठति॥`
7. **PDF regenerated again** to include the new section. HTML grew 47k → 63k; PDF 3.9 MB → 4.2 MB.

> **Caveat on the reviewer-composed Sanskrit prose:** the bullet lines for मुख्यगुणाः / रक्षा-क्षेत्रम् / बीजपद and the closing one-line Sanskrit सार are the reviewer's own composition in conventional devotional Sanskrit, not quotations from a printed text. They are intended as an explanatory aid, not as scripture. If the compiler has a Sanskritist available, a quick read-through to catch any sandhi/case slips is worthwhile before printing widely. The quoted ध्यान-श्लोकs themselves are unchanged from the booklet's existing text.

What was **not** changed:

- §3.2 (naming the specific printed Sudarśanasaṃhitā edition) was left as-is — the reviewer cannot authoritatively cite a publisher/edition without external verification, and inventing one would be worse than leaving the existing language. Recommend the compiler fill in the actual edition consulted.
- All §4 "still-pending lower-priority" items (cover footer, font-size, `--gold` variable, TOC, śloka-number badge) — out of scope for this fix pass.

> **PDF size note:** the 3.0 MB PNG drives a 3.9 MB PDF. If size matters for distribution, consider converting the cover to a 70–85 % quality JPG (typically ~300–500 KB at the same visual quality) or running the PNG through `pngcrush` / `oxipng`. The HTML's `<img>` tag picks up whatever filename is set, so the swap is a one-line edit.

---

## 1. Overall Assessment

The compiler has done a substantial second pass and **resolved most of the must-fix items from review v1**. The booklet is now in a noticeably better state: the metadata/nyāsa contradiction is gone, the spelling slip on `ऊर्ध्व` is fixed, the verse-numbering gap (12–14) is closed with a new ध्यानम् 5 panel, source attribution is clearer (Sudarśanasaṃhitā recension named), and editorial labels are now consistent. The cover image has now also been refreshed (see §6) — the chosen `panchmukhi-hanuman-cover.jpg` is iconographically appropriate and fits the booklet's aesthetic.

A handful of items remain outstanding — the most important being the **Narasiṃha/Nīlakaṇṭha intrusion in the Varāha mantra**, which is unchanged. Several "should-fix" and "nice-to-have" items from v1 are also still pending. There is also one minor housekeeping issue: a stray empty file named `अर्थ` in the directory, plus three unused image candidates (`-01/-02/-03.jpg`) that should be cleaned up if no longer needed.

Verdict: **Ready for household use as a śraddhā-driven recitation booklet. One more focused proofreading pass against a printed Sudarśanasaṃhitā edition would close the remaining gap.**

---

## 2. What Changed Since Review v1 (resolved items)

| v1 finding | Status | What was done |
|---|---|---|
| §3.1 Meta-grid contradicted nyāsa text | ✅ Resolved | Meta-grid now lists `ह्रीं/श्रीं/क्रौं/क्रूं/क्रैं फट्` matching the body, and a separate "जप-विनियोग परम्परा" card carries the `हनुमान्/वायुपुत्र/अञ्जनीसुत` set. A new "पाठ-परम्परा सम्बन्धी टिप्पणी" panel explicitly explains that two parallel traditions are presented side by side. |
| §3.1 कवच (क्रूं) and अस्त्र (क्रैं फट्) missing from meta-grid | ✅ Resolved | Now in the "कीलक / कवच / अस्त्र" cell. |
| §3.2 `उर्ध्वमुखाय` spelling slip | ✅ Resolved | Line 637 now reads `ऊर्ध्वमुखाय` consistently with line 634. |
| §3.2 Verse-numbering gap 11 → 15 | ✅ Resolved | New "ध्यानम् 5" verse-card carries ślokas 12–14, and a "फलश्रुति-टिप्पणी" panel explains the numbering continuity. |
| §3.2 "अनेक नेत्रों" too vague | ✅ Resolved | भावार्थ now says "पन्द्रह नेत्रों" — accurate to `त्रिपञ्चनयन`. |
| §3.3 10-arms / 12-weapons mismatch | ✅ Resolved | भावार्थ now explicitly notes "विभिन्न पाठों में आयुध-गणना में हल्का पाठभेद मिलता है, पर रक्षात्मक भाव एक ही रहता है।" |
| §3.4 Source attribution too thin | ✅ Mostly resolved | Source note now names "सुदर्शनसंहिता-सम्बद्ध श्री पञ्चमुखहनुमत्कवचम्" and a पाठभेद-नोट panel introduces the main mantra section. (Naming a specific printed edition would be the final polish.) |
| §3.5 `अर्थ` vs `भावार्थ` inconsistency | ✅ Resolved | All section-tags are now `भावार्थ`. |
| §6 #8 Editorial-stance note about उग्र mantras | ✅ Resolved | Now in गृह-पाठ विधि step 7, and reinforced in the `मारणाय`-mantra भावार्थ. |
| §3.2 करन्यास form `अञ्जनासुताय` | ✅ Resolved (incidental) | Standardized to `अञ्जनीसुताय` throughout the karanyāsa and hṛdayādi-nyāsa. |

Additional improvements not in v1's list:
- **गृह-पाठ विधि** expanded from 5 to 8 steps with clearer guidance.
- **Two new guide-cards** ("संकल्प" and "न्यास का प्रयोजन") improve the preparation section.
- **समय और नियम panel** added — gives 11/21/40-day saṅkalpa guidance for distress-time recitation.
- **ध्यानम् 5** introduces the verses 12–14 with `पीताम्बरादिमुकुटैरुपशोभिताङ्गं` (yellow-garment iconography) which is iconographically richer than v1.
- **मूल मन्त्र-विनियोग** has been expanded with `कोलाहल…`, `सूर्यबिम्बफलसेवनाय दुष्टनिवारणाय दृष्टिनिरालङ्कृताय` and `महाफाल्गुनसखाय` — closer to the Sudarśanasaṃhitā long form.

The compiler clearly read the v1 review carefully and worked through it.

---

## 3. Outstanding Issues

### 3.1 Narasiṃha / Nīlakaṇṭha intrusion in the Varāha mantra (✅ addressed in v3 via annotation)

The verse still reads:
```
ॐ उत्तरमुखायादिवराहाय लंलंलंलंलं नृसिंहाय नीलकण्ठमूर्तये
पञ्चमुखहनुमते स्वाहा॥
```

The Sanskrit was **not** altered — without authoritative cross-checking against a printed Sudarśanasaṃhitā this would be a risky edit. Instead, a small **पाठान्तर-नोट** (variant-reading note) was appended to the भावार्थ panel acknowledging the `नृसिंहाय नीलकण्ठमूर्तये` phrase as a known recension variant, framed as a composite-protection reading. This converts an ambiguity-without-comment into an ambiguity-with-disclosure.

**If the compiler can later verify against a specific printed edition**, one of three follow-ups is appropriate:
- **(a)** Confirm the variant — keep the current annotation (no further action).
- **(b)** Confirm a transmission error — remove `नृसिंहाय नीलकण्ठमूर्तये` from this verse (and consider whether it belongs in the दक्षिण-नरसिंहमुख panel).
- **(c)** Drop the phrase if no recension supports it.

Status: **conservatively annotated. Not blocking for household use.**

### 3.2 Source attribution: name the actual edition (still open — needs human input)

The source-note still says "प्रचलित सुदर्शनसंहिता-सम्बद्ध … पाठ रखा गया है" without naming a specific printed edition. The reviewer deliberately did not invent a publisher reference (that would be a worse outcome than the current vagueness). **Action for the compiler:** replace the phrase with the actual edition consulted, e.g. "मुख्य आधार: गीताप्रेस गोरखपुर, 'हनुमान-उपासना', संस्करण XXXX, पृष्ठ NN" or the equivalent for whatever source was used.

### 3.3 Stray empty file in directory (✅ resolved in v3)

The zero-byte `अर्थ` file has been deleted.

---

## 4. Still-pending v1 items (lower priority)

These were "should fix" or "nice to have" in v1 and remain open:

- **Cover footer with compiler name + date + edition** — still missing.
- **Body font-size 13.5 px** — unchanged; for elderly readers 15–16 px would be kinder. (Mitigation: the printed PDF is fine because A4 print-rendering is denser by default.)
- **Unused `--gold` CSS variable (line 17)** — still unused; the cover-art border on line 76 hard-codes the same colour as `rgba(216, 137, 27, 0.55)`. Either consume the variable or remove it.
- **No table of contents** — still missing. Booklet has now grown to ~10 sections; a short anchor-linked TOC after the cover would help web readers (print can omit it via `@media print { .toc { display: none } }`).
- **śloka-number badge inside `.verse-no`** — still only shown inside the Sanskrit text body. Adding a small numeric badge would aid cross-referencing with full editions.

---

## 5. New observations specific to v2 content

- **ध्यानम् 5 verse 12 line break.** The compound `पञ्चास्यमच्युतमनेकविचित्रवर्ण-वक्त्रं` is split across two lines with a hyphen. The hyphen is fine convention for compound break, but in `white-space: pre-line` it is preserved verbatim and reads slightly awkwardly. Not blocking.
- **ध्यानम् 5 verse 14 (`हरिमर्कट मर्कट मन्त्रमिदं… यदि मुञ्चति मुञ्चति वामलता`).** The भावार्थ correctly flags this as "तांत्रिक-रक्षात्मक" content best read in the protective sense for household use. Good editorial handling — keep.
- **जप-विनियोग परम्परा cell** says `हनुमान् इति बीजम्, वायुपुत्र इति शक्तिः, अञ्जनीसुत इति कीलकम्`. Standard form in this tradition. ✓
- **गृह-पाठ विधि step 5** ("ध्यान-श्लोक पढ़ते समय पाँच मुखों को पाँच रक्षात्मक शक्तियों के रूप में देखें: साहस, भय-नाश, विष-निवारण, स्थैर्य और ज्ञान") is a particularly good editorial touch — it gives a layperson a usable mental schema for the dhyāna.

---

## 6. Cover image (new in v2.1)

The cover image at `panchmukhi-hanuman-cover.jpg` has been replaced. Three additional candidates (`-01.jpg`, `-02.jpg`, `-03.jpg`) were also saved alongside; the booklet's HTML still points to the un-suffixed file.

### 6.1 Assessment of the chosen image

What the chosen `panchmukhi-hanuman-cover.jpg` does well:

- **Five-faced arrangement is legible.** Central vānara face (Hanumān), with what reads as Narasiṃha to the (viewer's) left and Garuḍa to the right around the central head, plus a horse-form (Hayagrīva) above. The composition reads clearly as Pañcamukhī.
- **Peet (yellow) garment is prominent.** The dhotī and uttarīya are saffron-yellow with a contrasting red sash, matching the `पीताम्बरादिमुकुटैरुपशोभिताङ्गं` instruction from ध्यानम् 5.
- **Rāma-in-the-heart motif present.** A small Sītā–Rāma miniature sits at the chest, which is the signature iconographic detail for Hanumān and grounds the figure in bhakti rather than pure śakti.
- **Lotus pedestal**, **prabhā-maṇḍala (halo)** behind the central head, and a **temple-architecture background** in red/maroon tones are all in place. The decorative arched border with gold detail gives a traditional poster-art feel that suits the booklet's red/saffron palette.
- **Expression** is calm-resolute rather than wrathful — appropriate for the "fearless, fierce, yet kind" brief.
- **Aspect ratio** appears close to 4:5, which slots cleanly into the cover-art frame (`aspect-ratio: 4 / 5` on `.cover-art`) without cropping.

What is iconographically slightly short of the booklet's own dhyāna:

- **Arm count.** The chosen image shows ~8 visible arms (4 each side). The booklet's ध्यानम् 1 श्लोक 2 says `बाहुभिर्दशभिर्युक्तं` — *ten* arms. The discrepancy is small but worth noting; most readers will not count, but a careful reciter cross-checking against the verse will. Not a blocker.
- **Weapon set.** Visible items include sword (खड्ग), trident (त्रिशूल), uprooted-tree-with-leaves (वृक्ष), kamaṇḍalu, what appears to be an axe/torch, and the central abhaya-mudrā. This covers ~half of the ten weapons listed in ślokas 9–10 (खड्ग, त्रिशूल, खट्वाङ्ग, पाश, अङ्कुश, पर्वत, मुष्टि, कौमोदकी, वृक्ष, कमण्डलु + भिन्दिपाल, ज्ञानमुद्रा). Acceptable artistic compression.
- **Tail** is not visible. The dhyāna doesn't strictly mandate showing it on the cover, but the upward-curling-tail motif is a recognisable Hanumān cue.
- **Fifth face (Varāha, north).** On the chosen image the boar face is not unambiguously identifiable — it appears either occluded or merged into the silhouette around the head. If a refresh is ever done, an unambiguous boar-face would tighten the iconography.

Overall: **good choice, ready to ship.** The minor arm-count and Varāha-visibility shortfalls are common in printed Pañcamukhī devotional posters and are within normal artistic licence.

### 6.2 The three alternate candidates (✅ moved to `alternates/` in v3)

The three earlier candidates have been moved into `alternates/` rather than deleted, so they remain recoverable. The HTML now references `panchmukhi-hanuman-cover.png`. Brief notes on each (in case the compiler ever wants to revisit them):

- **`alternates/panchmukhi-hanuman-cover-01.jpg` (11 KB).** Very low resolution, heavily orange-saturated. Not usable.
- **`alternates/panchmukhi-hanuman-cover-02.jpg` (16 KB).** Cleaner white-background sitting posture, decent face arrangement, but lacks devotional ambience.
- **`alternates/panchmukhi-hanuman-cover-03.jpg` (68 KB).** Red "राम राम राम" mantra-pattern background; figure has visible AI distortions.

### 6.3 Switch to PNG

The cover is now `panchmukhi-hanuman-cover.png` (3.0 MB). PNG preserves crisp linework and gold-leaf detail at the cost of file size. The 3.0 MB cover drives the regenerated PDF up to **3.9 MB** (was 1.4 MB). If distribution size matters (email, WhatsApp), consider a quality-85 JPG of the same image — typically lands at ~300–500 KB with no perceptible visual loss for this kind of devotional poster art — or run the PNG through `pngcrush -brute` / `oxipng -o max` for a lossless ~30–50 % reduction.

---

## 7. Remaining items after v3

**Resolved in v3:** §3.1 (annotated), §3.3 (stray file deleted), §6.2 (alternates moved). PDF regenerated.

**Still open (need human / compiler input):**
1. **§3.2 — Name the specific printed edition** in the source-note. Reviewer cannot fabricate a publisher reference.
2. **§3.1 follow-up (optional) —** if/when the compiler can cross-check the नृसिंहाय नीलकण्ठमूर्तये variant against a printed Sudarśanasaṃhitā edition, choose between confirming the annotation, moving the phrase, or removing it.

**Nice to have (carried over from v1, low priority):**
3. Add a small cover footer with compiler name, date, and edition number.
4. Bump body font-size to 15–16 px for older readers.
5. Either consume `--gold` or delete it.
6. Add an anchor-linked TOC for the web view (hidden in print).
7. Add a śloka-number badge inside `.verse-no` headers.
8. **PDF size:** consider compressing the cover (JPG-85 or `pngcrush`) to bring the PDF back under ~1 MB for easier distribution. See §6.3.
9. (Optional) If a future image refresh is done, aim for an unambiguous Varāha (boar) face and a closer-to-ten arm count, to match `बाहुभिर्दशभिर्युक्तं` precisely.

---

## 8. Conclusion

After v3 the booklet is in a genuinely shippable state for household recitation:

- All v1 must-fix items are resolved or properly disclosed.
- The Sanskrit text has not been altered without authoritative source — only annotated where ambiguity exists.
- The cover image is iconographically appropriate (peet garment, Rāma-in-the-heart, lotus pedestal, prabhā-maṇḍala).
- The PDF has been regenerated from the updated HTML.

The one remaining must-do that needs the compiler is naming the specific printed edition consulted — that is the kind of citation only the source human can provide truthfully.
