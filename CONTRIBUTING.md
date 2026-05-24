# Contributing

Thanks for considering a contribution. This repo is opinionated — improvements are welcome, but the bar is high because the value of the frameworks comes from their distinctive structure, not from being a generic career-advice template.

## Before you open a PR

**Open an issue first** if your change is anything more than a typo or a small clarification. The maintainer wants to see the reasoning before reviewing a diff. "Hey, I think section X should also do Y because Z" is a great issue. A PR with no prior conversation might get closed without merge.

## The methodology constraint

These frameworks have three distinctive methodologies. Improvements should sharpen them, not dilute them:

1. **Audience-routing** (Master Narrative): every piece of content has explicit "when to use" and "when not to use" guidance for specific audience types. Don't replace this with a generic "tailor as needed" instruction.
2. **Archetype-first classification** (Core Function Alignment): companies are classified into research/product/engineer/sales/deployment-led archetypes before any role evaluation happens. Don't collapse the archetypes or replace them with a generic culture-fit framework.
3. **Gap-driven evaluation** (Next Role Strategy): roles are evaluated on whether they close specific capability gaps between the user and their north-star goal. Don't replace this with a generic "is this role a good fit?" scoring system.

If a proposed change makes any of these less distinctive, more generic, or more like every other career planning template on the internet, it will likely be rejected.

## Adding examples

Examples for additional personas and goal types are welcome. They help readers see what "good" looks like for their situation.

Format: `examples/{persona-slug}-{framework-name}.md`

Examples should:
- Use a fictional persona (clearly labeled as such at the top of the file)
- Cover one specific north-star goal (founder, exec, IC craft mastery, career pivot, financial independence, etc.)
- Demonstrate the methodology working at full fidelity — short or hedged examples are less useful than a long, dense one
- Not include real names, real companies, or real outcomes unless they are explicitly public (e.g., publicly stated achievements of public figures)

## Reporting bugs / unclear sections

Open an issue. Specific is better than general — "section 3 of the intake guide is confusing" is less actionable than "Q14 of the Next Role Strategy intake assumes I've already done Step 2; should we hint at the dependency?"

## What this repo is NOT

To save everyone's time, here are types of contributions that are out of scope:

- **Generic career advice content** — "tips for writing a great resume" lives elsewhere
- **Tools / scripts / web apps** — this is a documentation repo; if you want to build tooling around it, fork it and link back
- **Industry-specific templates** — the abstraction is intentional; one general framework that anyone can adapt beats N industry-specific variants
- **Personality assessments / strengths-finder integrations** — these frameworks evaluate situations, not personalities
- **Job board features** — there are no job listings here and won't be

## License

By contributing, you agree your contribution will be licensed under the MIT License (see [LICENSE](LICENSE)).
