# DESIGN PLAYBOOK — Practical Rules for Critiquing & Creating Visual Work

Audience: non-designer + the assistant when it critiques or produces covers, social posts, dashboards, branding.
Principle: every rule below is actionable — a checklist item, a number, or a do/don't. Theory only where it changes a decision.

## 1. COLOR

**Build palettes with a system, not taste**
- **60-30-10 rule:** 60% dominant/neutral (background), 30% secondary (sections, cards), 10% accent (CTAs, highlights). One accent only in dashboards; max two in covers/posts.
- **Start from one seed color.** Derive the rest by shifting lightness/saturation, then pick an accent from a harmony. Tools: Coolors.co, Adobe Color.
- **Functional color assignment:** in dashboards, assign each color a JOB (blue = primary action, green = success/up, red = error/down, amber = warning) and never reuse that job's color for decoration.
- **Neutrals carry the design.** Warm grays (#F5F3F0 family) feel human; cool grays (#F4F6F8) feel techy. Pure #000 and pure #FFF look harsh — use near-black (#111/#1A1A1A) and off-white (#FAFAF8).

**Harmonies (pick ONE per design)**
- **Complementary** (opposites, e.g. blue/orange): maximum pop, accent only — full-strength complements vibrate if overused.
- **Analogous** (neighbors, e.g. teal/blue/green): calm, cohesive; needs a contrast accent or it goes flat.
- **Triadic** (three equidistant): energetic; keep two muted, one loud.
- **Monochromatic** (one hue, varied lightness): safest for dashboards and professional docs; elegance comes free.

**Contrast & accessibility (WCAG — non-negotiable for anything public)**
- **AA standard:** normal text ≥ 4.5:1, large text (≥18pt / ≥14pt bold) ≥ 3:1, UI components/icons ≥ 3:1. AAA: 7:1 normal, 4.5:1 large.
- **Never rely on color alone** to convey meaning (red/green up/down fails color-blind users). Always pair with label, icon, or pattern.
- **The #1 amateur mistake:** medium-gray text on white or on dark — invisible. Check with WebAIM Contrast Checker or Stark.
- **Text on images:** dark gradient scrim or solid overlay behind text; never body text directly on busy photos.

**Dark mode rules**
- Don't just invert. Dark surfaces: #121212 base, elevated layers get LIGHTER (#1E1E1E, #2A2A2A) — inverse of light-mode shadows.
- Desaturate bright colors in dark mode (full-saturation red vibrates on black). Raise lightness instead.
- Body text: off-white (#E8EAED), secondary ~#9AA0A6 (still ≥4.5:1).
- Dark mode is default-expectation for dashboards.

**Color psychology — quick reference:** Blue = trust/tech/calm. Green = health/growth/money. Red = urgency/energy/error. Orange = friendly, action (best CTA on white). Purple = creativity/premium. Black = luxury/power. White = simplicity. Warm earth tones (terracotta, mocha) = comfort/authenticity — trending.

## 2. TYPOGRAPHY

**Classifications:** Serif (tradition, editorial, books — book interiors, literary covers). Sans-serif (modern, neutral — UI, dashboards, screen body, most social posts). Mono (code/data — dashboard figures; digits align). Display/decorative: headlines and covers ONLY, never body.

**Pairing:** Max 2 typefaces per design (3 absolute ceiling). Pair for contrast (serif display + sans body, e.g. Playfair Display + Inter) OR harmony (same family, different weights) — never two similar-but-different fonts, which reads as a mistake. Safe default: Inter for UI/body + a display serif for personality; print books: text serif (Garamond, Source Serif) + matching sans for chapter heads.

**Hierarchy:** size first, weight second, color third — never color alone. Type scale ratio 1.25 or 1.333 (e.g. 12/16/21/28/37). Line length 45–75 chars (~65 ideal); line-height 1.4–1.6 body, 1.1–1.25 headings; ALL CAPS headings need +5–15% tracking; never body text in all caps.

**Instant "amateur" signals:** >3 fonts, centered body paragraphs, text on busy backgrounds, pure black on pure white body, fake bold/italic, stretched type, thin fonts at small sizes, default system fonts.

## 3. LAYOUT & COMPOSITION

**Grid & alignment:** use a grid even when invisible (12-col web, 3-col print/social). One alignment per axis; left-align body; consistent spacing scale (4/8/16/24/32/48/64px).

**Whitespace:** when a design feels "off," the fix is usually MORE space. Section margins ≥ 2× internal spacing.

**Hierarchy:** eye goes big → bold → color → top-left. One focal point per view; dashboards: the KPI number IS the headline.

**Balance:** symmetry = formal/stable (covers, corporate); asymmetry = dynamic/modern (social, dashboards). Rule of thirds for focal placement.

**Gestalt, applied:** proximity (group with spacing, not boxes); similarity (identical button styles = identical meaning); figure/ground (subject pops via contrast/blur/scrim); continuity (lead the eye toward the CTA).

**Squint test:** blur it or view as thumbnail — one focal point, readable hierarchy, clean alignment must survive. Mandatory for book covers (most buyers see them as thumbnails first).

## 4. BRANDING & LOGO

Four tests, all must pass: **simple** (works at 16px favicon), **memorable** (describable in one sentence), **scalable** (billboard to app icon, one color), **versatile** (works on light, dark, pure black/white). Design in black first. Avoid: gradients as core identity, thin lines, stock icons, tiny text.

**Types:** wordmark (short distinctive name), lettermark/monogram (long names), pictorial icon (needs awareness — pair with wordmark early), combination mark (safest default for a new brand).

**Consistency:** every brand needs a one-pager — logo usage (min size, clear space, don'ts), 3–5 HEX colors, 2 typefaces with roles, 2–3 example layouts.

## 5. IMAGERY

One focal point per image; rule of thirds + leading lines; leave copy space for text. **Consistency beats quality** — one treatment (filter/duotone/crop ratio) across a feed looks more professional than mismatched great shots. Photos = real/trustworthy; illustration = conceptual/ownable (illustrated covers trending over stock in 2026). Never: stretched, low-res-upscaled, watermarked, or mixed-style images. AI images: check hands and in-image text; keep series style consistent.

## 6. WHAT'S CURRENT (2025–2026)

Max ONE trend per design.

**Book covers:** massive typography as hero (title 70–80% of cover; type IS the visual); high-contrast vivid color / jewel tones even in serious genres; illustration/abstract over stock photos; thumbnail test is everything (must read at ~100px AND reward zoom).

**Social graphics:** bold minimalism / neo-brutalism (stark contrast, visible structure); expressive kinetic typography; handcrafted imperfection (hand-drawn, textures — the "human" signal in an AI-content flood); neon disciplined — punctuation on dark/muted foundations, never wallpaper.

**Dashboards:** bento grid layouts; dark mode first-class; sparklines in KPI cards; micro-animations on data change; progressive disclosure; one accent color for data, semantic colors strictly for status.

**Color 2026:** deep teals/blue-greens (dominant UI hue); warm "unbleached" neutrals (bone white, warm limestone #F2EFE9) over sterile white; espresso/chocolate as the "new black"; muted pastels (Mist Green #9CAD98, Soft Lapis #8FA3BF) for calm interfaces.

## 7. TOOLS — honest picks for a non-designer

- **Canva** — default choice. Social posts, quick covers, presentations; huge templates. Free tier generous.
- **Figma** — dashboards, wireframes, component systems. Free for individuals; slight learning curve, worth it.
- **Photopea** — browser Photoshop clone; photo edits Canva can't do. Free, no install.
- **Inkscape** — free vector/logo work (Illustrator alternative); anything that must scale.
- Never design a logo in Canva (template-look risk, limited vector control). Workflow: Canva for posts/cover drafts → Figma for dashboards → Photopea for photo cleanup → Inkscape for a real logo.

## MASTER CHECKLIST — before shipping anything visual

1. One focal point; squint test passes
2. Max 2 typefaces; line length 45–75 chars; line-height 1.4–1.6
3. Palette 60-30-10; one accent; contrast ≥ 4.5:1 (3:1 large); meaning never by color alone
4. One alignment per axis; grid; consistent spacing scale
5. Whitespace: section gaps ≥ 2× internal spacing
6. Imagery: one treatment throughout; no stretched/blurry/watermarked images; copy space for text
7. Logo passes 16px test; brand one-pager followed
8. Max one trend; design still works with the trend removed
