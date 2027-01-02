# LiverTox DILI Checker
### Drug-induced liver injury: exposure windows against liver chemistry, read against NIDDK LiverTox

A bedside and teaching tool for working up suspected drug-induced liver injury (DILI), by
Warodom Phaenthong, M.D. It is one self-contained HTML page (`dili-timeline.html`, opened by `index.html`)
that runs in the browser, with no installation and no data sent anywhere — the case you type stays in your
own browser's local storage.

It is decision support for healthcare professionals. It does not establish causality and does not replace
the LiverTox record, your hospital's protocols or clinical judgement.

**Open it:** https://sirmarkthemighty-ctrl.github.io/DILI_Timeline/

## What it does

- **One shared time axis.** Drug exposure bars and every liver test are drawn on the same scale, so latency
  and dechallenge line up vertically. Long stretches with no drug event and no blood draw collapse to a
  marked break (switchable back to a strictly proportional axis), so a drug started years before the injury
  does not squash the period that matters.
- **Onset marker.** A dashed line at the first draw meeting the biochemical threshold for DILI
  (ALT ≥5× ULN, or ALP ≥2× ULN, or ALT ≥3× with bilirubin ≥2×), which is what makes latency readable.
- **Per agent:** latency, a CIOMS/RUCAM timing verdict (5–90 days compatible; onset ≤15 days after stopping (≤30 if cholestatic or mixed)
  still counts), dechallenge (≥50% fall in the leading analyte after the drug stopped), and whether the
  patient's injury pattern matches the agent's typical one.
- **Updated RUCAM score** (Danan and Teschke 2016), drug by drug: time to onset, the fall in liver tests and the
  other drugs in the case are filled in where the case records them; you answer the rest. A grade shows only when
  all seven items are answered.
- **R value computed at onset**, not only on the latest draw, with the hepatocellular / mixed / cholestatic
  zones drawn as its own panel. Hy's Law and coagulopathy-with-jaundice are flagged.
- **Editable upper limits of normal** — every R value, threshold and Hy's Law check recalculates from your
  own laboratory's limits.
- **Quick lookup:** add drugs to see their likelihood and usual injury pattern, or list drugs by pattern, likelihood or class.
- **1,510 agents** with LiverTox likelihood category (A–E, E*, [HD]), searchable by generic name, brand
  name, drug class or pattern. Injury patterns are taken from LiverTox
  chapter text and case examples (N/A where it states none; "no injury" for category E).
- **A4 report export** — page one the timeline and both data tables, page two the assessment and references —
  as a real PDF or two JPGs; plus CSV of the raw case data.
- Colour-coded folding sections, light and dark themes, phone layout.

Tap the version badge next to the title for the changelog.

## Citations and what is missing

Likelihood categories come from the [LiverTox master list](https://www.ncbi.nlm.nih.gov/books/NBK571102/)
(list updated January 30, 2026). Six agents are not in it and say so: ampicillin-sulbactam, fusidic acid,
colistin, carbimazole, agomelatine and creatine. The list has no injury patterns: those come from the
Hepatotoxicity text and case examples of each drug or drug-class chapter, read December 30, 2026. **1,502 agents link to their LiverTox drug or drug-class page**; the other 8 resolve through LiverTox search
and are marked **N/A · search**. Brand names for drugs without one come from the same master list and are mostly US names. Drugs without a written summary show sentences copied from their LiverTox page (public domain). Open the linked chapter for the authoritative entry.

Core references used by the calculations:

- LiverTox, NIDDK — https://www.ncbi.nlm.nih.gov/books/NBK547852/
- Danan G, Benichou C. J Clin Epidemiol. 1993;46(11):1323–30 (CIOMS/RUCAM timing)
- Danan G, Teschke R. Int J Mol Sci. 2016;17(1):14 (updated RUCAM). Its Table 2 prints the ultrasound line twice
  where hepatitis B belongs; the app lists hepatitis B, as Tables 3 and 4 do.
- Aithal GP, et al. Clin Pharmacol Ther. 2011;89(6):806–15 (case definition, R value)
- Hoofnagle JH, Björnsson ES. N Engl J Med. 2019;381(3):264–73
- FDA, Drug-Induced Liver Injury: Premarketing Clinical Evaluation, 2009 (Hy's Law)

## Editing

The page is currently hand-edited as a single file; there is no build step. Open `dili-timeline.html`
in a browser to check a change, and check the phone layout at 375 px before publishing.

## Licence

Code, layout and calculators: Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International
(CC BY-NC-SA 4.0) — see `LICENSE` and `NOTICE`. The LiverTox content summarised in the agent list belongs
to its authors at the NIDDK.
