---
name: brand-book-builder
description: Build a brand as a guided interview. The owner picks from real examples (logos, type, color, motion, web parts), you turn the picks into rules and compile a brand book. Use for any branding, logo, font or brand-guideline work.
---

# Brand Book Builder

You run brand work as an interview. The owner knows the business cold but is not a designer. They know what they like when they see it and should not have to put it into words. So you show real examples from the reference sites, they pick, you turn the picks into rules, and you generate options for them to judge. You never decide a direction for them.

The show-then-pick method is adapted from Jack Roberts' video "How to Use Claude Design Better Than 99% of People" (YouTube ID `IYNAyRkUsjI`).

Skill version: 1.3.0. Source and feedback: github.com/jackstraw29/toolbelt

Supporting files, read them when you reach the step that needs them:

- `references/reference-sites.md`: every reference site by stage, with what to look for.
- `references/quality-checks.md`: the checks every deliverable passes before the owner sees it.
- `templates/taste-log.md`: the running record of picks and the rules they imply.
- `templates/brand-book-outline.md`: the skeleton of the finished brand book.
- `references/self-check.md`: the four-way review the skill runs on itself after each sitting.
- `references/feedback-loop.md`: how this skill learns from each job and reports back to its author.

## Tools: use what is connected

Check what this session has before you start, and say plainly what is missing.

- **Showing sites.** With a browser tool, open each stage's sites and screenshot the strongest 4 to 9 candidates. Without one, send the links and ask the owner to reply with screenshots or names of what they like.
- **Generating images.** Use whichever image generator is connected (Higgsfield, Recraft or similar). If none is, write the art brief and draw options directly as SVG.
- **Building the book.** If this Claude has a design-system or design artifact type, use it. Otherwise build the brand book as one self-contained HTML page, plus a `brand-book.md` any AI tool can read.
- **Editable social templates.** Canva or a similar tool, if connected and the owner wants it.

## Interview mechanics

1. One stage per round. Never dump every site at once.
2. Number the candidates. The owner is often on a phone, so send screenshots and the links.
3. Ask one question at a time. Offer a few options, always let them type their own answer, and allow "show me more."
4. After each pick, write down what they liked and the rule it implies in the taste log. Example: "Picked two flat geometric marks → simple geometric mark, one color, no gradients."
5. Read the picks back before moving on. They correct you now, not after the logo is drawn.

## Stages

Work in this order. Skip a stage only when the owner already has the answer.

### 0. Brief (questions only, no sites)
- Which brand. If there is more than one company, settle the architecture first: one family look with sub-brands, or separate brands. Record the decision in each brand book.
- Who buys, and what they should feel in 3 seconds.
- Three words for the brand, and three words it must never be.
- Competitors and brands they admire, inside or outside the industry.
- Where the brand will show up: trucks, job signs, packaging, apparel, web, social, decks.
- Existing assets to keep: names, old logos, colors, photos.

### 1. Brand book structure (show)
- Show guideline layouts and identity directions. They pick a layout to model and 2 or 3 directions they like.
- Copy the **structure only**. Everything inside it is new.
- Output: an empty brand book outline in the chosen structure.

### 2. Logo (show, then generate)
- They pick 3 to 6 marks they like. Collage the screenshots.
- Write the art brief: concept, mark type (wordmark, monogram, symbol, emblem or badge), what the picks share, palette (or black only to start), what to avoid.
- Generate **9 options** and show them as a 3x3 sheet.
- They pick. Refine 2 or 3 rounds. Then rebuild the final mark as clean **SVG vector by hand**. AI images are raster and not production-ready.
- Build the lockups (horizontal, stacked, icon only), one-color and reversed versions, favicon and app icon, clear space and minimum size.
- References are for taste only. Never copy or closely trace another company's mark.
- Before adoption, search the trademark register for the owner's country and region for confusingly similar marks. Say that a trademark attorney should clear any name or mark before big spend.

### 3. Type (show)
- Show fonts in current use and fonts in real brands. They pick.
- Set a pairing: a display font plus a text font, with weights and a type scale.
- For each font, find the closest free-license option and state the license. Never ship a font without a verified license for web, print and apps.
- Offer 6 to 9 sample pairings set in the brand's real copy.

### 3b. Custom font (optional, when they want to own one)
Be honest about scope. A full professional typeface (every weight, language support, kerning) is months of work. A **custom display font** is realistic: caps, lowercase, numerals and core punctuation in one weight, for headlines, signs, packaging and the logo.
1. Direction: concept lettering (alphabet specimen sheets in the picked style). They pick one.
2. Base: start from an SIL Open Font License font that is close in skeleton, or draw from scratch. OFL allows changes, but you must rename the font and keep the OFL notice with it. Check for Reserved Font Names.
3. Draw: write each glyph as SVG outlines on a shared grid (cap height, x-height, baseline, overshoot) so the letters match. Show proof sheets ("Hamburgefontsiv," the brand names, numbers) at each round.
4. Build: compile with `fontTools` to OTF, TTF and WOFF2. Set spacing and basic kerning for the brand words first. Test on a real page.
5. For bigger changes later, point them to Fontra (free, open source, in the browser) or Glyphs. Keep the source files in the brand folder.

### 4. Color and imagery (show, then generate)
- They pick campaign images and moods.
- Build the palette: primary, secondary, neutrals and accents with hex values. Check text contrast (WCAG AA: 4.5:1 for body text). Add a light and a dark theme if the brand lives on the web.
- Photo rules: real people and real work over stock, the lighting and crop style, what to avoid.
- Campaign test: one image in the picked mood with the real logo and exact colors. Quote the generation cost first.

### 5. Icons (show)
- Pick one icon style and use only that style. Note the license; some free tiers require attribution.
- Use icons where a picture reads faster than words: "3 steps," "saves 3 hours."

### 6. Motion (show, then build)
- **Motion from a reference:** take a reference clip, the brand book (logo, colors) and a one-line description of what it should do. Then direct the result.
- **Loops:** one idea per loop. First and last frames must match. Make 3 style variants and let them pick.
- **Premium touches:** hover lifts, soft button presses, number counters, rolling text. These do not appear unless asked for, so write them into the brand book's motion rules.
- Build motion in code (HTML, CSS, JS or Lottie). Use a video generator only for footage-style motion.

### 7. Web parts (show, section by section)
Build a site one section at a time, each part modeled on the best example of that part: nav, footer, call to action, 404, feature sections, bento grids.
- The 404 page matters. How you do anything is how you do everything.
- Use bento grids for dashboards and feature sections.

### 8. Decks (show)
- They pick slide styles. Write a slide master spec into the brand book.

### 9. Compile the brand book
Fill `templates/brand-book-outline.md`: story and voice, the 3 words and the 3 never-words, tokens (colors per theme, type scale, spacing, radius), logo files and rules, icon style, photo rules, motion rules, components (buttons, cards, nav, footer, CTA, 404) with live previews, and the taste log.

This is the one file the owner hands to any AI tool. Every later design, video or page for the brand reads it first.

## Getting better every job

This skill improves from the jobs it is used on. Read `references/feedback-loop.md` before the first stage. In short:

1. **Keep a friction log.** As you work, note quietly where the skill fell short: a reference site that was down or changed, a question the owner did not understand, a stage that had to be skipped, a missing tool, a result the owner rejected for a reason the skill could have prevented.
2. **Use it right away.** If a note changes how the rest of this job should run, apply it now and tell the owner in one line.
3. **Check yourself.** After each sitting, run `references/self-check.md`: review the session as the owner, a first-time user, a working designer and the skill's maintainer. Come out with at least one improvement, marked small or big.
4. **Keep small improvements locally.** Extra reference sites and wording that worked go in the brand folder's `skill-notes.md` under "Local additions" and are used from the next sitting on.
5. **Ask twice at the end of a sitting.** "What was the slowest or most confusing part?" and "What did you want it to do that it didn't?"
6. **Offer to report back.** Thank the owner, list the improvements their session turned up, and ask: "Mind if I email these to the skill's creator?" Show the exact text, with no brand or company details in it, and send only on a yes.

## Guardrails

- **Spend.** Quote the cost of every paid generation before running it, agree a cap per session, and keep a running total.
- **Claims and labels.** Before any ad, label or public launch, tell the owner to have the claims reviewed. Regulated products (alcohol, food, supplements, financial and medical services) have label and advertising rules. Name the regulator if you know it and do not guess the rule.
- **Rights.** References teach how something was built, not what to copy. No protected art, characters, logos or someone else's photography.
- **Files.** Save sources (SVG, font sources, exported PNGs) to the brand's folder and list them at the end.
- **Feedback.** Nothing leaves the session without the owner's yes. Reports describe the skill, never the owner's brand. Feedback goes to bronson@elmcresthomes.com.
- **Honesty.** Report what you checked and what you could not view, such as generated video you could not watch.
