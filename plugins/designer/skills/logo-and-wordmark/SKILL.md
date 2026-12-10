---
name: logo-and-wordmark
description: Develop a brand's logo and wordmark and the identity work around them, through an interview, rounds of drawn sketches the person picks from, and a finished file set with usage rules written into the brand's own home. Covers the mark, the wordmark, lockups, color and type tie-in, light and dark versions, one-color versions, small sizes like favicons and app icons, and the rules for using all of it. Use when a brand needs a logo, a wordmark, a favicon, or a refresh of an existing mark, or when someone asks to be interviewed for one. Inherits color and type from the brand kit or design system when they exist and asks only when they don't. designer has no house mark; every brand gets its own.
---

# Logo and Wordmark

This skill takes a brand from "we need a logo" to a set of files a site can use the same day, plus the rules for using them. It runs in four stages, and each one waits for the person before the next starts.

1. **Interview** the person, one question at a time.
2. **Sketch** several different directions, drawn, and let the person pick.
3. **Refine** the pick and test it at every size it has to survive.
4. **Ship** the file set and the usage spec into the brand's own home.

A logo has one job, which is to let people recognize the brand quickly, in places the brand doesn't control: a browser tab, a slide footer, a social avatar, a sticker. Every choice in this skill is judged by that job. The mark doesn't have to explain the business, and trying to make it explain the business is how logos end up as clip art.

## Where this sits

`honor-the-vibe` runs first, and its precedence order holds here. The brand's own commitments win.

- **An existing logo is starting material.** Ask whether this is a refresh or a new mark before you sketch anything, because a refresh keeps the recognition the old one built.
- **Color and type are inherited.** Read `brand-kit.md`, the design tokens, and any decisions the person already made about the site. Use those colors and fonts in every sketch. Ask about color or type only when the brand has none, and then keep it to what the logo needs (one or two colors and one typeface); hand anything bigger to `brand-kit` and `build-design-system`.
- **The output lands in the brand's home.** Before you start, ask where the brand's identity lives: a repo, a `docs/` or `brand/` folder, or a shared drive. The files and the spec go there, and never into designer.

## How to run the interview

The interview is for the person's judgment, so make every question easy to answer and easy to react to.

- Ask one question per message, and wait for the answer.
- When your tool offers multiple-choice question cards, use them, with two to four options and the option you recommend first. The person can always write their own answer.
- Give every option a one-line reason tied to something the person said or something you found in the brand. An option without a reason is a guess, and the person can't weigh a guess.
- Show, don't describe. When a question is about how something looks, draw two or three small samples in the brand's own fonts and colors and show them with the question.
- Read before you ask. If the repo, the brand kit, or the site already answers a question, show what you found and ask the person to confirm it.
- Don't fill a gap with a guess. If an answer depends on a fact about the business you don't have, ask for it.

### The questions, in order

1. **Where will people see it most?** Offer the likely places from what you know of the brand: a browser tab, a dashboard header, slide decks, social avatars, print, or merch. This sets the size the mark has to work at first. A brand that lives in browser tabs needs a mark that reads at 16 pixels, and that rules out fine detail before any sketching starts.
2. **What is the name, exactly, as people say it and see it?** Confirm the spelling, the casing, and whether people use an abbreviation or initials. A long name pushes toward a short mark beside the wordmark; a short or unusual name can carry the whole logo as a wordmark.
3. **What kind of logo fits?** Draw one quick sample of each kind in the brand's type and color, and recommend the one that fits the answers to questions 1 and 2.
   - A **wordmark** is the name set as the logo, with custom spacing or a drawn detail.
   - A **lettermark** is initials or a single letter, built to work alone.
   - A **symbol** is a shape that stands for the brand, abstract or drawn from something real.
   - A **combination** pairs a symbol with the wordmark, so each can also appear alone.
4. **What idea should the mark carry?** Offer three concepts drawn from the brand's own material (what it does, who it serves, how it works, or a phrase the person uses), each with a reason. Avoid concepts any business in the category could claim.
5. **What should it never look like?** Ask for logos they dislike, competitors to stay apart from, and the clichés of their field. Offer the clichés you'd expect, like bar charts for analytics, lightbulbs for ideas, brains for ai, or globes for anything international, and ask which to rule out.
6. **Do the inherited colors and fonts hold for the logo?** Show the brand colors and type you found, and confirm which color leads. Skip this question when the person already decided it for this brand.

Stop as soon as you have enough to sketch, even if that's before question 6.

## Sketch round: diverge

Draw six to nine directions that differ in idea and structure. Three options that differ only in color are one option. Each direction gets a name, a drawing, and one line on why it fits, tied to an interview answer.

Draw every sketch as SVG, in the brand's real fonts and colors, and put them all on one page the person can open on a phone. Publish the page as an artifact if your tool can, or write a local HTML file and give the person its path. For each direction, show it:

- large, at about 300 pixels wide,
- at 32 and 16 pixels, the sizes of a favicon,
- on the light background and on the dark background,
- in one color.

Showing the small and one-color versions from the first round keeps the person from falling for a direction that falls apart in a browser tab.

Refuse the defaults that make a logo look like every other one:

- a letter in a rounded square or a circle, used out of habit rather than for a reason,
- a gradient blob or a mesh,
- a generic icon from the category, like a chart, a lightbulb, or a speech bubble,
- the name in the brand's body font with nothing changed, presented as a wordmark,
- a mark that only works with its container behind it.

Ask the person to pick one or two directions and say what to keep and what to change. If nothing lands, ask what was closest and why, and sketch a new round from that answer rather than from scratch.

## Refine round: converge and test

Draw three or four variations of the pick, changing one thing at a time: the weight, the letter spacing, the size of the mark against the word, or a single detail. Show them side by side at the same sizes as the first round.

Before the person approves, run these tests and show the results on the page.

- **Small sizes.** It reads at 16 pixels. Simplify the favicon version if it needs it, since a separate small version is normal and expected.
- **One color.** It works in solid black and in solid white, with no gradient or second color doing the work.
- **Light and dark.** Both versions keep the mark readable. The Web Content Accessibility Guidelines exempt logos from contrast minimums, but hold 3 to 1 against the background anyway, because a mark people can't see does no work. Compute each ratio with the WCAG relative luminance formula in a short script, since estimates are often wrong.
- **Accidental shapes.** Flip it, rotate it, squint at it, and crop it the way a social avatar does. Check that it doesn't form a body part, a hate symbol, or a rude word, and read the wordmark's letter pairs for the same. If it could read two ways, change it, even when the bad reading is a stretch.
- **Lookalikes.** Search the web and the trademark office's search tool for marks in the same field that look close to this one, and show the person anything near it. Say plainly that this is a first look and not legal clearance.
- **Optical fixes.** Adjust what looks wrong even when it measures right. Round shapes need to overshoot flat ones to look the same size, and a wordmark's spacing needs adjusting pair by pair, since the font's default spacing was set for text, not for a logo.

The person approves the final mark. Don't treat silence or a "looks fine" on one size as approval of all of them; show the whole set and ask.

## The system: lockups, color, and small sizes

Once the mark is approved, build the pieces around it and show them on one page for a last check.

- **Lockups.** A horizontal lockup (mark beside the wordmark) and a stacked lockup (mark above it), with the spacing between them set from a unit in the mark, like the height of the mark or the wordmark's x-height.
- **Color versions.** Full color on light, full color on dark, one color black, and one color white. When the brand's main color is too dark to read on the dark background, use a lighter tint of the same color for the dark version and record both values.
- **Small sizes.** A favicon, an app icon, and a social avatar. The favicon and app icon often need the simplified mark from the refine round, and the social avatar needs to survive a circle crop.

## The file set

Write the files into the brand's home, in a `logo/` folder unless the brand already has a place for them. Convert all text to outlines (paths) in the final SVGs, so the logo renders the same on a machine without the brand's fonts. Keep a copy with live text in a `source/` folder for later edits.

| File | What it is |
|---|---|
| `mark.svg`, `mark-on-dark.svg`, `mark-black.svg`, `mark-white.svg` | The mark alone, in each color version |
| `wordmark.svg` and its three other versions | The wordmark alone |
| `lockup-horizontal.svg` and its three other versions | Mark beside the wordmark |
| `lockup-stacked.svg` and its three other versions | Mark above the wordmark |
| `favicon.svg` | The small mark, with a `prefers-color-scheme` media query inside it so it swaps for dark browser tabs |
| `favicon.ico` | 16, 32, and 48 pixel sizes, for older browsers |
| `apple-touch-icon.png` | 180 pixels, with the background filled, since iOS adds no background |
| `icon-192.png`, `icon-512.png` | For the web app manifest |
| `avatar.png` | 1080 pixels square, tested in a circle crop |

Set each SVG's viewBox tight to the artwork, so clear space comes from the usage rules rather than from padding baked into the file. Use the brand's exact color values as fills. Render the PNGs from the SVGs with a command-line tool like `rsvg-convert` or a headless browser, and look at each PNG before you call it done.

## The usage spec

Write the rules into the brand's home: fill the Logo section of `brand-kit.md` if the brand has one, or write `logo/README.md` and link it from wherever the brand describes itself. Describe the logo as it is now, and log the decision and its date in the brand's decisions or history doc if it keeps one. The spec covers:

- **What it is and why.** The idea behind the mark, in two or three sentences, tied to what the person said in the interview.
- **Which version goes where.** The lockup for headers and slides, the mark alone for avatars and favicons, the wordmark alone where the mark already appears nearby.
- **Clear space.** The space to keep empty around the logo, in the unit you used for the lockups.
- **Minimum sizes.** The smallest width for each version on screen and in print, and the point where the simplified mark takes over.
- **Color.** Each version's exact values, which backgrounds each one may sit on, and the measured contrast for each pair.
- **Don'ts, drawn.** Show each one as a small picture: stretched, recolored, rotated, outlined, with an effect added, on a busy photo, or rebuilt in another font.
- **Files.** The list of files and what each is for.

## Done means

- The person approved the mark, the lockups, and the small sizes by looking at them.
- Every file in the file set exists in the brand's home, renders, and has outlined text.
- The usage spec is written in the brand's home and links to the files.
- The site or app, if the brand has one, points at the new favicon and icons.

## Where the other skills fit

- `honor-the-vibe` runs first and sets the precedence.
- `detect-design-system` and `brand-kit` supply the colors, type, and existing assets this skill inherits.
- `apply-color` helps when the dark version needs a tint of the brand color.
- `build-design-system` turns new logo colors into tokens when the brand didn't have them.
- `ux-principles` covers the contrast and accessibility checks.
- `taste-skill` and `impeccable` sharpen a direction once it's picked.
