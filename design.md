# Design

Before designing a screen, logo, poster or deck, consult the **designer** companion repository (sibling checkout `../designer`, starting at its `README.md`). It keeps references, editable sources and notes on accepted and rejected designs. Pick an example for its audience and medium, and say what you want to borrow from it.

- **NHS websites:** use [NHS.UK frontend](https://github.com/nhsuk/nhsuk-frontend) for sites intended to look and behave like NHS services.
- **Clinical interfaces:** use Gabe Rijpma's [Common User Interface for React](https://github.com/giussepe198/common-user-interface/) for clinical components. On an NHS service these can sit within the NHS site layout. Follow [ui.md](ui.md) for interaction and verification.
- **Slides:** see [presentations.md](presentations.md) for the Reveal.js default. For Markdown slides intended for print or PDF, study the Digital PEWS [Marp source](https://github.com/ohtf/pcht2026/blob/main/slides.md) and [theme](https://github.com/ohtf/pcht2026/blob/main/ohtf-pews.css).
- **Posters and illustrations:** prefer a small program that emits SVG when geometry, labels or layout need repeated adjustment. Keep the generator, its inputs and the render command together; inspect the export at its intended size. See Simon Willison on [code-driven AI illustrations](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/).
- **Logos:** compare candidates at favicon size and in monochrome. Keep the chosen vector master and the reason for the decision; a rejected version with a specific critique can be as useful to the next designer as the final mark.
