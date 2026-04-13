# Contributing to Awesome Small Business Tax Structure

Thank you for contributing! Small business tax decisions have multi-year financial consequences. Accuracy is critical — especially on SE tax rates, S-Corp reasonable compensation, and contribution limits that change annually.

## Standards

**We prioritize:**
- IRC section references (§162, §199A, §401, §1372, etc.)
- IRS publication citations with year
- Code that produces correct numerical output with documented assumptions
- Clear disclosure of audit risk for aggressive strategies

**We do not accept:**
- "Guaranteed SE tax savings" claims without mentioning admin cost break-even
- Strategies that misrepresent reasonable compensation requirements
- Affiliate links to payroll services or incorporation services
- Tax avoidance schemes that misuse entity structure (e.g., S-Corp with $1 salary)

## How to Contribute

1. Fork this repository
2. Add resource: `- [Title](URL) — description + IRC/IRS citation`
3. For code: include sample inputs and expected output
4. Open a Pull Request with a brief explanation

## Annual Update Checklist

These figures change each year (announced in October/November):
- [ ] SE tax SS wage base (e.g., $176,100 in 2026 — verify annually)
- [ ] Solo 401(k) employee contribution limit
- [ ] Solo 401(k) / SEP-IRA total contribution limit
- [ ] SIMPLE IRA contribution limit
- [ ] Section 179 deduction limit
- [ ] Bonus depreciation percentage (phasing down per TCJA)
- [ ] QBI phase-in threshold (§199A — inflation-adjusted)
- [ ] Standard deduction (if TCJA sunsets, adjust accordingly)
- [ ] Additional Medicare Tax threshold ($200k single / $250k MFJ — not indexed)

## Audit Risk Labeling

Label aggressive strategies clearly:
```
⚠️ IRS Audit Risk: HIGH — IRS scrutinizes S-Corp officer compensation.
   Document reasonable salary methodology using BLS data or comparable wages.
```

## Code of Conduct

Many small business owners reading this list are making decisions that affect their livelihood. Be precise, practical, and honest about limitations. Always recommend professional consultation for implementation.
