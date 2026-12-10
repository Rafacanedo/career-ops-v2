---
description: Enforce permanent CV layout rules (no Professional Summary section and configurable exact per-company bullet counts).
---

# CV Layout Rules

- **No Professional Summary:** Never include or render a Professional Summary section at the beginning of generated CVs. Every CV must start directly with **Work Experience** (`summary` is omitted/ignored).
- **Configured Exact Bullet Counts:** Respect any exact per-company bullet counts configured under `cv_rules.company_exact_bullets` in `config/profile.yml` (enforced deterministically by `career-ops cv render`).
