---
name: ssych-design-rules
description: Design landing pages, marketing pages and product screens in the ssych house style (near black ground, Sora type, two-tone titles, almost no outlines, real product screens, measured motion, short copy). Use when the user asks for the ssych style, a dark premium landing page, or a product screen that should look like ssych.
---

# ssych design rules

The ssych house style, written for AI agents. Follow every rule below for the page you're making, and when you're done, list any rule you couldn't follow and why. The latest version of these rules is at https://ssych.com/design.md.

## The look

1. Near black ground, `#08090a`. The top of the page stays dark; any glow sits low.
2. One family, Sora. Display type weight 500, tight tracking (-0.035em on the hero headline, -0.03em on section titles).
3. Two-tone titles: the subject in white, the claim at 35% white. "Components for" white, "high-stakes screens" dimmed.
4. Never all caps. No small labels above headings. Sentence case everywhere.
5. Grey is white at an opacity: text at 85, 55 and 50%, hairlines at 6 to 7%, surfaces at 2 to 4%.
6. One accent colour per page, used inside the product screen, never on the page chrome.
7. Almost no outlines. Space and a faint surface lift separate things; a line, when needed, is 1px at 6 to 10% white.
8. Two actions per page: one white button with black text, and one plain text link with a small chevron. No outlined second button.
9. Big air between sections, 112 to 176px, one content width of about 1120px.

## Visuals

1. Show the real product. The hero or the next screen holds a working product screen built as real UI, never a stock photo.
2. A visual always sits on something: the page black, a glass frame, or a quiet ground (rocks, dusk, a natural pattern) that melts into the page at its edges.
3. Screens on a ground are solid, so the ground never runs through the data.
4. One hero object at most, in the hero only, in a lit metal finish.
5. Simplify where the point is a shape: grey-bar wireframes for "the problem", hover-only captions, nothing that must be read shown as a thumbnail.
6. Real icons and logos only, outline style, one colour.

## Motion

1. Enter on a smooth out curve, `cubic-bezier(0.22, 1, 0.36, 1)`; leave faster than you came.
2. Section titles rise through a 3px blur as they near the middle of the screen, hold, and fade only as they leave.
3. The hero enters as one stagger, 80ms apart.
4. Tabs cycle on their own every 4.5 to 5 seconds until someone picks one; swapped content dissolves in place in 400ms.
5. Hover reveals wait 80ms. Everything has a reduced motion rest state.

## Copy

1. Short. Headlines of 3 to 7 words, a lead of one or two sentences.
2. No em or en dashes, no "not X but Y", no "rather than", no hype words.
3. No guarantees. Describe what the screen does.
4. Every number carries how it was worked out, or the set is marked illustrative.

## Sources

Your agent looks for visuals in this order. Edit this list.

1. The ssych kit (with the Generator): grounds, recipes, parts, 1,512 icons, metal marks.
2. Your libraries: add a line per library with where it lives and what to take from it.
   - ssych components: https://ssych.com/r/registry.json (shadcn registry)
   - _your library, its path or URL, what it is for_
3. The web, as a fallback, when nothing above fits or something there is clearly better. Report what came from the web and why, check its licence, and restyle it to these rules.

## More

The full kit (parts, grounds, recipes, icons and a finish check) is the ssych Generator: https://ssych.com/library/pricing
