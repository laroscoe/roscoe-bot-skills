---
name: trademark-screen
description: Use when a slogan, design phrase, product name, or brand name for a print-on-demand apparel store needs a trademark screen before listing or approval. Checks USPTO records for the exact full phrase, checks Etsy, Amazon, Redbubble, and Google Shopping for the exact phrase on sale, flags parody of a famous mark, and returns CLEAR, CAUTION, or BLOCKED with evidence links and the check date. A screen, not legal clearance. Read-only.
---

# Trademark screen

## Rule being applied (exact-phrase rule)
A phrase is **CLEAR** if no one has registered or is selling that **exact full phrase**. One shared word (for example a common word like COFFEE or LOVE inside a longer phrase) is not a conflict. If the owner uses a stricter rule, follow the owner's rule and say so.

Verdicts: **CLEAR**, **CAUTION**, **BLOCKED**.

This is a screening, not legal clearance and not legal advice. Flag CAUTION and BLOCKED for the owner, who decides whether to ask a trademark attorney.

## Inputs
- The exact phrase as it will appear on the product (check the final wording on the print file, not an earlier draft).
- Product type (tee, hoodie, hat, mug) so apparel listings can be told apart from other goods.

## Steps

1. **Normalize.** Compare case-insensitively, ignore punctuation and extra spaces, treat "&" as "and". "Exact full phrase" means the whole phrase in the same word order. A mark that adds or drops words is *not* exact; list it as context only.

2. **USPTO records: exact phrase, live status, class 25.**
   - Search USPTO trademark records for the exact phrase. The official search at tmsearch.uspto.gov is a JavaScript app, so a plain page fetch returns only the page shell. Use a mirror of USPTO records (for example Trademarkia), or a browser if available, and link each hit to its TSDR record by serial number.
   - Also search spelling variants that sound the same and record them as context.
   - Record for each hit: mark text, serial, registration number, owner, status, classes, TSDR link.
   - **Live** = registered or pending. Dead/abandoned marks do not count as registered.
   - An exact-phrase live mark in class 25 (apparel) is the strongest hit. An exact-phrase live mark in another class still means someone "has registered" the exact phrase, so it is not CLEAR either; note the class.

3. **Marketplaces: exact phrase on sale.**
   - Redbubble and web search engines can often be searched for the exact phrase.
   - Etsy, Amazon, and Google Shopping often block automated access or need a browser. Use web search with the quoted phrase, for example `"<exact phrase>" shirt` and `"<exact phrase>" etsy`. Read the result titles; count a hit only if the listing title or design text contains the exact full phrase on apparel or drinkware.
   - Record the URL of every exact-phrase listing.

4. **Parody of a famous mark.** Ask: does the phrase imitate, tweak, or joke on a famous brand, logo, or slogan (for example a twist on a well-known sportswear slogan)? If yes, flag it as parody even when the exact phrase is unregistered. Parody raises a separate risk that the exact-phrase rule does not settle, so it is at least CAUTION.

5. **Failed sources.** If any required source could not be checked, say which one and why. Never reuse an older screen as if it were today's, and never invent a record, serial number, or listing. A verdict cannot be CLEAR while a required source is unchecked.

6. **Verdict.**
   | Situation | Verdict |
   |---|---|
   | Live mark for the exact full phrase (any class; class 25 noted), or the exact full phrase on sale on apparel/drinkware | **BLOCKED** |
   | Any required source failed or unchecked | **CAUTION** |
   | Parody of a famous mark | **CAUTION** (owner decides) |
   | Close but not exact: the phrase sits inside a longer registered mark or listing, a listing shows the words with something inserted, or only dead marks match | **CLEAR** under the exact-phrase rule, with each near match listed as context. Use CAUTION only if the near match is the same phrase apart from punctuation, spacing, or plural/singular |
   | All sources checked, no live exact-phrase mark, no exact-phrase sale, no parody | **CLEAR** |

   One shared word with a registered mark never lowers CLEAR by itself.

## Output (one block per phrase)
```
Phrase: "<exact phrase>" | Checked: <date> | Verdict: CLEAR / CAUTION / BLOCKED
USPTO (via <source>): <exact live hits with serial/reg/class/TSDR link, or "no exact-phrase live mark found">
Marketplaces: <exact-phrase listings with URLs, or "none found"> ; sources checked: <list> ; sources failed: <list>
Parody of a famous mark: yes/no (<why>)
Context (not conflicts): <shared-word marks, variants>
This is a screening, not legal clearance or legal advice.
```

## Limits
- Never file anything, contact mark owners or shops, or pay for search services.
- Keep it cheap: one records search plus 1–2 web searches per phrase. Open a browser only if the owner asks.
