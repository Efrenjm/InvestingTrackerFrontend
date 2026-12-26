# Finanzas Brand Mascots — Style, Personalities & UX Guidelines

All character illustrations and micro-animations in `frontend/` feature the **Compas Finanzas (México & Yucatán)** cast established in [mascots-cast-mockup.jpeg](../mockups/mascots-cast-mockup.jpeg), extending the **Warm Sketchbook Fintech** design system defined in [styles.css](../../src/styles.css) and [design-system.md](../../.agents/rules/design-system.md).

![Compas Finanzas — México & Yucatán Cast](../mockups/mascots-cast-mockup.jpeg)

---

## 1. Visual Style: *Peanuts*-Inspired Doodle & Dry Chalk (*Gis*)

Mascots intentionally contrast clean tabular financial data with warm, hand-crafted comic-strip charm inspired by classic 1960s *Peanuts* (*Snoopy & Woodstock*) doodles and dry pastel chalk:

- **Organic Dip-Pen Ink Linework**:
  - Loose, slightly wobbly fountain-pen / nib contours in Espresso Ink (`#1E1B18` / `#231F1C`) with subtle hand tremor, rounded caps/joins, and sketchy pen-hatched ground lines or motion ticks (e.g., wagging tail lines, scruffy head tufts).
  - **Minimalist Comic Faces**: Solid ink-dot or simple closed-arc eyes, single-stroke smiles, and expressive comic snouts/beaks. **Never** use glossy anime highlights, multi-layered irises, or 3D plush rendering.
- **Dry Chalk / Pastel (*Gis*) Coloring**:
  - Powdery, streaky dry-chalk fills where the toothy warm parchment surface (`#F6F1E5` / `#EFE9DC`) visibly breathes through the color strokes.
  - Slight intentional hand-coloring misregistration (chalk fills occasionally stopping shy of or drifting slightly outside the ink outline). **Avoid** smooth airbrushed gradients or realistic fur shading.
- **Strict Finanzas Palette Mapping**:
  - All mascot fills use the muted brand scales from `src/styles.css`: Warm Ochre (`#D29D54` / `#E5BC7E`), Sage Green (`#849D7D` / `#A8BFA2`), Terracotta Coral (`#C9735B` / `#E29983`), Slate Blue (`#758BA3` / `#9FB3C8`), Warm Taupe/Charcoal (`#786F64` / `#5C544B`), and Cream Parchment (`#F6F1E5` / `#E4DDD0`).
  - **Dark Mode Adaptation**: When rendering mascots on dark espresso surfaces (`#1C1917` / `#2A2521`), either frame them inside a warm parchment sticker/badge (`#F6F1E5` with `border-ink`) or ensure dark outer strokes (`#1E1B18`) sit over warm light fills/halos so silhouettes remain crisp and legible.

---

## 2. Character Roster, Personalities & Domain Mapping

The cast consists of **9 unique animals** inspired by Mexican and Yucatán Peninsula fauna, anchored by the **River Otter** as the central brand mascot.

| Mascot | Region / Inspiration | Signature Prop & Accent | Personality | Primary UI Moment |
| :--- | :--- | :--- | :--- | :--- |
| **River Otter** (*Nutria*) | Southeast Mexico wetlands (*perro de agua*) | Warm Ochre (`ochre-*`) bandana & coin pouch; waving paw | **Warm, optimistic host** — friendly, approachable brand leader who celebrates milestones without judgment. | Onboarding hero, dashboard greetings, net-worth milestones, and general celebrations. |
| **Yucatán Flamingo** (*Flamenco Yucateco*) | Celestún & Ría Lagartos estuaries | Terracotta-coral (`terracotta-*`) feathers, wire glasses & upward chart (`sage-*`) | **Observant, nerdy-chic analyst** — *Woodstock*-tufted numbers enthusiast who loves spotting trends and gains. | Investment yield summaries, portfolio performance charts, cash-flow analytics, and `+%` gain states. |
| **Turquoise-Browed Motmot** (*Pájaro Toh*) | Yucatán cenotes | Slate-blue & sage (`slate-blue-*`, `sage-*`) plumage, racket tail & ochre key | **Perceptive cenote gatekeeper** — punctual, welcoming guide who unlocks the user's financial space. | Sign-in / welcome-back views, account unlock flows, and new feature introductions. |
| **Keel-Billed Toucan** (*Tucán Maya*) | Maya tropical forest | Charcoal body, muted `sage` / `ochre` / `terracotta` beak & sealed `OTP` envelope | **Brisk, dependable courier** — upbeat messenger delivering time-sensitive codes right on schedule. | 6-digit OTP verification (`verify-code`), email confirmation prompts, resend cooldown states, and alerts. |
| **White-Nosed Coati** (*Coatí / Chi'ik*) | Yucatán jungle | Pointy comic snout, banded tail, `sage-*` bandana & magnifying glass | **Curious, sharp-eyed detective** — loves sniffing out specific transactions, filters, or duplicate charges. | Activity search/filtering, "no matching results" search empty states, and transaction auditing. |
| **Mexican Hairless Dog** (*Xoloitzcuintle*) | Classic Mexican heritage | Charcoal chalk coat, wagging tail ticks, `terracotta-*` bandana & checklist | **Loyal, encouraging budget coach** — keeps monthly spending organized and gives gentle heads-ups near limits. | Monthly budget tracking, near-limit / over-limit budget alerts, recurring bill checklists, and expense reviews. |
| **Nine-Banded Armadillo** (*Armadillo / Wech*) | Yucatán scrubland (*Monte del Mayab*) | Hand-hatched shell bands, `slate-blue-*` bandana & padlock shield | **Calm, steadfast guardian** — quietly reassuring whenever credentials, sessions, or security rules activate. | Security settings, password/email change confirmations, expired-session prompts, and protected states. |
| **Baby Maya Jaguar** (*Jaguar Bebé / Balam*) | Maya forest heritage | Warm Ochre (`ochre-*`) spotted coat, `sage-*` bandana & stacked coins | **Proud little treasure keeper** — patient and steady, cheering on consistent saving habits. | Savings accounts (`Ahorros`), emergency fund goals, deposit confirmations, and saving streaks. |
| **Mexican Opossum** (*Tlacuache / Och*) | Yucatán & nationwide Mexico | Cream face, pink-terracotta nose/tail, striped `sage` / `slate-blue` scarf & sprouting pot | **Resilient, patient gardener** — reminds users that every portfolio starts small and compounds over time. | First-time empty states ("plant your first goal/account"), long-term compound growth, and offline/sync states. |

---

## 3. General UX & Animation Rules (When Mascots Appear)

1. **One Contextual Mascot per Moment**:
   - Display **at most one mascot** on any given functional screen, empty state, banner, or modal so its domain cue remains unmistakable (e.g., seeing the Toucan immediately signals OTP/email delivery; seeing the Armadillo signals security).
   - Reserve multi-mascot groupings strictly for brand landing headers, about screens, or major annual/milestone recaps.
2. **Respect High-Frequency Task Speed**:
   - Never block or push down primary daily controls (`+ Gasto`, `+ Ingreso`, numeric account tables, or form inputs on mobile viewports) with oversized illustrations.
   - Trigger mascots at **emotional, transitional, or explanatory touchpoints**:
     - **Onboarding & Empty States**: River Otter (welcome) or Opossum (empty list waiting for its first item).
     - **Authentication & Security**: Motmot (login), Toucan (OTP code sent/waiting), Armadillo (password updated / session locked).
     - **Guidance & Alerts**: Xoloitzcuintle (budget at >=80% or 100%), Coati (zero search matches).
     - **Positive Reinforcement**: Baby Jaguar (savings goal deposit), Flamingo (positive monthly cash flow / yield summary), River Otter (goal completed).
3. **Comic-Doodle Micro-Animations & Reduced Motion**:
   - Keep animations lightweight, snappy, and faithful to classic comic strips: 2–3 frame "boil" or subtle gesture loops (ear perk, tail wag ticks, key dangle, envelope tilt, sprout bounce) using `--ease-tactile` (`cubic-bezier(0.2, 0, 0, 1)`), avoiding heavy physics or continuous distracting loops while the user reads numbers.
   - Always honor `@media (prefers-reduced-motion: reduce)` by disabling continuous or entrance motion and rendering the static illustration cleanly.
4. **Asset Delivery & Accessibility**:
   - Store standalone vector/raster mascot assets under `frontend/public/illustrations/` so PWA caching (`ngsw-config.json`) serves them offline.
   - Mark mascots that accompany self-explanatory UI copy with `aria-hidden="true"` (or `alt=""`), and provide descriptive `aria-label` / `alt` text only when an illustration conveys standalone status meaning.
