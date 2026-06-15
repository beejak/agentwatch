# LinkedIn carousel — WatchTower (6 slides)

Native PDF "document" post. Square (1080×1080) or 4:5 portrait (1080×1350) — portrait wins
more screen on mobile. One idea per slide, big type, lots of whitespace. Keep the green→red
visual language of the hero figure throughout.

Build hint: each slide = one page of a PDF; export at 1080×1350. The hero figure
(`hero_figure.png`) is slide 3.

---

## Slide 1 — Hook (the scroll-stopper)
**Your AI agent says it finished.**
**Can you prove it?**

(subtext, small) A lie detector for multi-agent AI systems →
*Visual: plain, bold, high-contrast. Maybe a green ✓ that's quietly cracking.*

## Slide 2 — The problem
A monitor that trusts what agents report about themselves caught
**0%** of silent failures.

Zero. Because the agent that failed is the one writing the success message.
*Visual: big "0%" in red on white.*

## Slide 3 — The reframe (use hero_figure.png)
Same three traces. Two views.

Left: self-report monitor → all green, no alert.
Right: WatchTower → three hidden failures.
*Visual: the green-vs-red hero figure.*

## Slide 4 — How it works
**Observation-first forensics.**

Don't ask the agent. Reconstruct what actually happened from the layers underneath:
• distributed spans
• token-cost curves
• tool-call topology
• host network events

Discrepancy = the signal.

## Slide 5 — The numbers (held-out, with CIs)
Silent failures: **0.86** synthetic / **1.00** real traffic
Cross-layer discrepancies: **1.00**
Self-report baseline, same data: **0.00**
Inline cost: sub-ms/trace, ~66k spans/sec, 1 CPU core, no GPU
*Visual: a 2-row bar — WatchTower (blue) towering over self-report (gray at zero).*

## Slide 6 — Honest + CTA
What it can't do yet: causal-root attribution on deep cascades (~0.5). Each detector
has an envelope below which it stays quiet. All blind spots are in the paper.

Paper + code + frozen data → github.com/beejak/agentwatch
*(on LinkedIn, also drop the link in the post's first comment)*

— Rohit Jinsiwale

---

### Slide-design tips
- Max ~25 words per slide; the deck is a teaser, the post + repo carry the detail.
- Consistent footer: small "WatchTower · github.com/beejak/agentwatch" on every slide.
- Slide 1 and slide 3 do the heavy lifting — make them the most visual.
- End on the repo, not on the limitations (limitations build trust mid-deck, CTA closes).
