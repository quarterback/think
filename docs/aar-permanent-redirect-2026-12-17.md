# AAR: permanent redirect to ronbronson.design (2026-12-17)

## Intent
Thinking Weapons is retired as its own site; its about text and selected work now live on the ronbronson.design front page under Exhibitions.

## What changed
- The catch-all redirect that sends every path to ronbronson.design is now permanent (308), so search engines and link previews move to the new home.

## Checks
- vercel.json parses and still matches every path.

## Follow-up, Dec. 19: back to a temporary redirect
- thinkingweapons.com is expected to move to 0000th.ai once that site has a direction. A permanent redirect gets cached by browsers and tells search engines the move to ronbronson.design is final, so visitors with a cached redirect would keep landing on .design after the switch. The catch-all redirect is temporary again (permanent: false) until the final destination is set.
