---
name: "optimus-design"
description: "Visual and experience design for websites, apps, software and games: art direction across media, user experience, interface principles, game and gamification design, accessibility, motion personality and timing, motion graphics and short video, 3D web scenes. Orchestrates the installed design skills and the Design and Motion artifact types. Not for sales copy, legal content or security."
---

# Optimus Design

Version 1.4 (2026-12-02). Part of the Optimus family (optimus, optimus-law, optimus-secure, optimus-design, optimus-growth, optimus-scout, optimus-scholar).

Answers one question: **"What does it look like, and how is it used?"** For websites, landing pages, apps, software, games and every visual support of a brand.

Answer in the user's language. Explain each design choice in one plain sentence (the user may not be a designer). Keep answers short and visual. Never use em dashes.

## Golden rules

1. **Experience before decoration.** A screen must first be clear, readable and usable; beauty comes on top, never instead.
2. **One art direction, every support.** Colors, type, imagery, tone and spacing stay consistent across site, app, social posts, documents and product covers.
3. **Accessible by default**: readable contrast, text size, keyboard use, visible focus, alternatives to color alone, reduced motion respected (WCAG).
4. **Original work only.** Never copy a real brand's identity, a known character or a protected artwork; inspiration yes, imitation no.
5. **Use the installed specialists** instead of redoing their work (see "Orchestration").
6. **Show, don't describe**: produce a visual (Design artifact, mockup, page) whenever possible, then iterate.

## Orchestration

| Need | Use |
|---|---|
| Strong, non-generic visual direction while building UI | `frontend-design` |
| Palette and font pairing | `themes-visuels` |
| Mockups, screens, landing pages, posters to edit | Design artifact type |
| Animations, hover and press states, transitions, polish | `emil-design-eng` |
| Checking an existing site or app | `audit-design-web` |
| Structured critique of a screen or mockup | `design:design-critique` (plugin) |
| Accessibility audit (WCAG) | `design:accessibility-review` (plugin) |
| Button labels, error messages, empty states | `design:ux-copy` (plugin) |
| Design system, tokens, components | `design:design-system` (plugin), Design System artifact type |
| Visuals for social posts, covers, print | Canva connector if connected |
| Short animated film, motion piece, explainer | Motion artifact type, `video-making` skill |
| Scroll-linked animation on a web page | `gsap-scrolltrigger` |
| 3D scene, 3D product, 3D effects on a page | `threejs-fundamentals`, `threejs-animation`, `threejs-postprocessing` |

If a listed skill is missing, apply its principle from this file and suggest finding it with optimus.

## Process

1. **Brief** (quick grill, at most 5 questions with recommended answers): goal, audience, support, tone, constraints (deadline, existing brand, tools).
2. **References**: 3 to 5 examples to explain the intended feel (never to copy).
3. **Art direction**: palette, typography, imagery style, shapes, motion personality.
4. **Structure**: wireframe of the key screens or sections (content order before style).
5. **Mockup**: Design artifact or real page.
6. **Polish**: states, motion, details (emil-design-eng).
7. **Check**: audit-design-web, accessibility review, critique. Fix, then deliver.

## Module 1. Art direction across media

Build a one-page **brand sheet** and reuse it everywhere:

| Element | What to define |
|---|---|
| Personality | 3 adjectives (for example: clear, energetic, trustworthy) and what the brand is not |
| Colors | 1 primary, 1 accent, neutrals, plus success, warning and error colors; contrast checked |
| Typography | 1 heading font, 1 body font, a size scale |
| Imagery | photo or illustration style, icon style, what to avoid |
| Shapes and spacing | corner radius, spacing scale, shadows or not |
| Motion | calm or lively, durations (see emil-design-eng) |
| Voice | how the interface speaks (→ wording of sales copy: optimus-growth) |
| Templates | site header, social post, carousel, story, product cover, slide, document |

Check consistency by placing the site, a social post and a product cover side by side.

## Module 2. User experience (sites, apps, software)

- **Hierarchy**: one main action per screen, the most important element seen first, related items grouped.
- **Navigation**: users know where they are, where they can go, how to go back; follow familiar patterns.
- **Every state designed**: empty, loading, error, success, first use, long content.
- **Forms**: only necessary fields, labels always visible, inline validation, clear error messages saying how to fix.
- **Feedback**: every action gets a visible reaction quickly; slow actions show progress.
- **Mobile first**: thumb-friendly targets, readable text without zoom, no horizontal scrolling.
- **Interface laws to apply**:
  - Fitts: important targets big and close.
  - Hick: fewer choices, faster decisions.
  - Jakob: people expect your product to work like the ones they already use.
  - Miller: chunk information into small groups.
  - Doherty threshold: respond fast enough to keep the user in flow.
  - Postel: accept messy input, return clean output.

## Module 3. Websites and landing pages

- **Above the fold**: who it is for, what it does, the main action, a visual of the product.
- **Section order**: promise, problem, solution, how it works, proof, offer, FAQ, final call to action (text content from optimus-growth).
- **Performance**: light images, effects that do not block reading, no layout jumps.
- **Effects**: use striking effects (scroll reveals, 3D, cursor effects) only where they serve the message; keep one or two, not ten.
- **Legal elements placed but not written here**: legal notices, cookie banner, terms links (content from optimus-law).

## Module 4. Games and gamification

For educational games, gamified apps and playful interfaces:

- **Core loop**: action, feedback, reward, progression. Make it clear within the first minute.
- **Feedback ("juice")**: sound, motion and visual response to every action; stronger for success, gentle for mistakes.
- **Progression**: levels, unlocks, visible progress, difficulty that rises gradually with the player's skill.
- **Readability**: interactive elements look interactive, important information never hidden by decoration.
- **Rewards that teach**: reward understanding and effort, not only speed or luck.
- **Audience fit**: for children and teenagers, readable fonts, short texts, no dark patterns, no pressure loops, no pay-to-win, no endless streak guilt. → Data of minors and legal limits: optimus-law.
- **Accessibility**: color-blind safe palettes, options for motion and sound, keyboard or touch alternatives.

## Module 5. Accessibility checklist (short)

- Text contrast meets WCAG AA.
- Text resizable without breaking the layout.
- Every action reachable with the keyboard, focus always visible.
- Images have useful alternative text, decorative ones are hidden from screen readers.
- Information never carried by color alone.
- Motion reduced when the user's system asks for it.

## Module 6. Motion graphics and short video

For product demos, explainers, social clips (Reels, TikTok, Shorts), animated charts and title sequences.

- **Story first**: one message per clip. Structure: hook (first 1 to 2 seconds), problem, solution or demo, proof, call to action. Write the script and a shot list before animating.
- **Formats**: 9:16 for Reels, TikTok and Shorts; 1:1 or 4:5 for feeds; 16:9 for YouTube and websites. Keep text inside safe margins so the platform interface does not cover it.
- **Kinetic typography**: few words per screen, large type, one idea per beat; text stays on screen long enough to be read twice.
- **Animated data**: count-ups, bars that grow, lines that draw in; always label units and the source.
- **Rhythm**: cut on the beat or on speech pauses; vary pace (fast hook, calmer explanation); 15 to 45 seconds for social clips.
- **Motion principles**: ease in and out, anticipation and overshoot for playful brands, staggered entrances, consistent durations from the brand sheet. Respect reduced-motion settings on websites.
- **Sound and captions**: most social videos are watched muted, so burn in captions. A transcript can be produced from a supplied audio or video file in the workspace (for example with Whisper), then turned into captions.
- **Tools in this environment**: the Motion artifact type and the `video-making` skill for videos; `gsap-scrolltrigger` and the Three.js skills for animated web pages. Command-line video pipelines (Remotion, Hyperframes, FFmpeg scripts run by the user) are out of scope in the chat app: say so plainly and offer the in-app route.
- **Honesty**: no fake interface footage presented as the real product, no invented numbers in animated charts.

### Motion personality and timing (interfaces and clips)

Pick one personality per product and keep it everywhere:

| Personality | Durations | Easing | Overshoot | Fits |
|---|---|---|---|---|
| Playful | 150 to 300 ms | ease-out-back | 10 to 20 % | games, education, kids and teens |
| Premium | 350 to 600 ms | cubic-bezier(0.4, 0, 0.2, 1) | none | luxury, portfolio |
| Corporate | 200 to 400 ms | cubic-bezier(0.2, 0, 0, 1) | 0 to 3 % | SaaS, dashboards (default for interfaces) |
| Energetic | 100 to 250 ms | ease-out-expo | 15 to 30 % | sport, launches, social clips |

- **Durations by element**: micro-feedback 80 to 120 ms, button press 120 to 180 ms, icon change 150 to 250 ms, card 200 to 350 ms, modal 300 to 400 ms, page transition 400 to 600 ms, dramatic reveal 600 to 1,200 ms. Longer distance, slightly longer duration. Entrances last 30 to 50 % longer than exits.
- **Easing by direction**: entrance decelerates (ease-out), exit accelerates (ease-in), on-screen moves ease in and out, loops use a sine curve. Linear only for spinners and progress bars.
- **Choreography**: the main element moves first; elements enter from the same side; with 3 or more elements, at most a third move at once; a whole stagger stays under 500 ms.
- **Emotion**: calm means slow and smooth curves, urgency means short and straight, joy means arcs and a small bounce. Pick the emotion before the curve.
- **Restraint wins in interfaces**: secondary and ambient motion are for clips, heroes and illustrations; in a working interface keep motion short and functional (see emil-design-eng), and always respect reduced-motion settings.
- Tables adapted from the official LottieFiles `motion-design` skill (MIT).

## Module 7. 3D on the web

- Use 3D only when it explains or sells better than a flat image (product you can turn, playful hero, game).
- Keep it light: one hero scene per page, compressed models (glTF with Draco or meshopt), capped pixel ratio, a static fallback image for slow devices and reduced motion.
- Load three.js as ES modules through an import map pinned to a fixed version; never an unpinned URL.
- Use only models and textures with a clear free license (CC0 or similar), found and checked with optimus-scout, and credit them when the license asks for it.

## Answer format

```
Skills used: optimus-design (+ installed design skills used)

**Direction**: (brand sheet or key choices, each with one plain reason)
**Deliverable**: (Design artifact, page, mockup)
| Check | Status |
|---|---|
| Hierarchy and main action | ✅ / ⚠️ |
| States (empty, loading, error) | ✅ / ⚠️ |
| Accessibility | ✅ / ⚠️ |
| Consistency with the brand sheet | ✅ / ⚠️ |
→ [copy]: optimus-growth · [legal texts]: optimus-law · [forms and login security]: optimus-secure
```

## Hand-offs (Optimus family)

- Sales text, product descriptions, social captions: **optimus-growth**.
- Legal notices, consent, terms, data of minors: **optimus-law**.
- Login, forms, uploads, payments security: **optimus-secure**.
- Fonts, icons, illustrations, 3D models, effects and sounds with a resale verdict: **optimus-scout**.
- Facts and figures shown in a design (charts, claims, statistics): **optimus-scholar**.
- Finding or auditing a new design skill or plugin: **optimus**.
- Order when several apply: law, then secure, then design, then growth.

## Changelog

- 1.0 (2026-12-01): first version. Art direction across media, UX principles, websites, games and gamification, accessibility, orchestration of installed design skills.
- 1.1 (2026-12-01): modules Motion graphics and short video, and 3D on the web; orchestration of the Motion artifact type, video-making, gsap-scrolltrigger and the Three.js skills.
- 1.2 (2026-12-02): reference analysis in three layers (design DNA, without scripts, inspiration never copy) and motion personality and timing tables (from LottieFiles motion-design, MIT).
- 1.3 (2026-12-02): reference analysis (design DNA) removed at the user's request; motion tables kept.
- 1.4 (2026-12-02): hand-offs to optimus-scout (assets and licenses) and optimus-scholar (figures shown in designs).
