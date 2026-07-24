# Awesome Small Business Tax Structure [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of formulas, IRS resources, and analysis tools for choosing the optimal US small business tax structure — covering Sole Proprietorship, Single-Member LLC, S-Corp election, and the QBI deduction.

**Financial & Legal Disclaimer**: Business entity and tax decisions have long-term legal and financial consequences. This repository is for educational purposes only. Always consult a CPA and attorney before making entity structure decisions. Nothing here constitutes tax or legal advice.

_Last reviewed: April 2026 | IRS Publication 334, 15, 535 | Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md)_

---

## Why Entity Structure Matters Financially

The same $150,000 of business income can result in **dramatically different tax bills** depending on how the business is structured:

| Structure | Self-Employment Tax | Income Tax | Total Federal | Notes |
|-----------|--------------------|-----------|-|------|
| Sole Prop / SMLLC | 14.13% on all income | 22%+ | ~36%+ | Simple, no payroll |
| S-Corp (optimal salary) | 14.13% on salary only | 22%+ on all income | ~30%+ | Payroll + admin costs |
| S-Corp (aggressive) | 14.13% on low salary | 22%+ | ~27%+ | Audit risk if salary unreasonable |

The **S-Corp election breakeven point** is often cited as ~$80,000–$100,000 of net profit, after accounting for the added cost of payroll administration ($1,000–$3,000/year).

---

## Contents

- [Entity Types Overview](#entity-types-overview)
- [Self-Employment Tax Formula](#self-employment-tax-formula)
- [S-Corp Election: The Core Math](#s-corp-election-the-core-math)
- [Reasonable Compensation Analysis](#reasonable-compensation-analysis)
- [Estimated Quarterly Tax Calculator](#estimated-quarterly-tax-calculator)
- [QBI Deduction (§199A) for Small Businesses](#qbi-deduction-199a-for-small-businesses)
- [Section 179 & Bonus Depreciation](#section-179--bonus-depreciation)
- [Home Office Deduction](#home-office-deduction)
- [Self-Employed Health Insurance Deduction](#self-employed-health-insurance-deduction)
- [Solo 401k & SEP-IRA Contribution Limits](#solo-401k--sep-ira-contribution-limits)
- [Official IRS Resources](#official-irs-resources)
- [Further Reading](#further-reading)

---

## Entity Types Overview

| Entity | Tax Filing | SE Tax? | Liability Protection | Complexity |
|--------|-----------|---------|---------------------|-----------|
| Sole Proprietorship | Schedule C | Yes — 100% of net profit | None | Lowest |
| Single-Member LLC | Schedule C (default) | Yes — 100% of net profit | Yes (state-level) | Low |
| Partnership / Multi-Member LLC | Form 1065 + K-1 | Yes — on each partner's share | Yes | Medium |
| S-Corporation | Form 1120-S + W-2 | Only on W-2 salary | Yes | High |
| C-Corporation | Form 1120 | No SE tax; payroll taxes on wages | Yes | Highest |

**Most common path**: Sole Prop → LLC (liability protection) → S-Corp election (tax optimization when profitable enough).

---

## Self-Employment Tax Formula

Self-employment (SE) tax covers Social Security (12.4%) and Medicare (2.9%) = 15.3% on net self-employment income. However, only **92.35%** of net SE income is subject to SE tax (because employees only pay half):

```python
def self_employment_tax(net_self_employment_income: float, year: int = 2026) -> dict:
    """
    Calculate self-employment tax for Schedule C / SMLLC filers.

    2026 SS wage base: $176,100 (verify — adjusts annually)
    SE tax = 15.3% on first $176,100 of SE income × 92.35%
           + 2.9% (Medicare only) on SE income above $176,100 × 92.35%
           + 0.9% Additional Medicare Tax on income above $200k (single) / $250k (MFJ)
    """
    SS_WAGE_BASE_2026 = 176100
    ADDITIONAL_MEDICARE_THRESHOLD_SINGLE = 200000

    # SE income subject to tax: 92.35% of net (self-employment deduction proxy)
    se_taxable = net_self_employment_income * 0.9235

    # Social Security portion (12.4%, capped)
    ss_taxable = min(se_taxable, SS_WAGE_BASE_2026)
    ss_tax = ss_taxable * 0.124

    # Medicare portion (2.9%, uncapped)
    medicare_tax = se_taxable * 0.029

    # Additional Medicare (0.9%) for high earners
    additional_medicare = max(0, se_taxable - ADDITIONAL_MEDICARE_THRESHOLD_SINGLE) * 0.009

    total_se_tax = ss_tax + medicare_tax + additional_medicare

    # Deductible half of SE tax (above-the-line deduction)
    deductible_half = total_se_tax / 2

    return {
        "net_se_income": round(net_self_employment_income, 0),
        "se_taxable_income_92pct": round(se_taxable, 0),
        "social_security_tax": round(ss_tax, 0),
        "medicare_tax": round(medicare_tax, 0),
        "additional_medicare_tax": round(additional_medicare, 0),
        "total_se_tax": round(total_se_tax, 0),
        "deductible_half_on_form_1040": round(deductible_half, 0),
        "effective_se_tax_rate": f"{total_se_tax / net_self_employment_income:.2%}",
    }

for income in [50000, 100000, 150000, 200000]:
    result = self_employment_tax(income)
    print(f"Net SE income ${income:,}: SE Tax ${result['total_se_tax']:,} "
          f"({result['effective_se_tax_rate']})")
```

---

## S-Corp Election: The Core Math

An S-Corp pays you a **W-2 salary** (subject to payroll taxes = SE tax equivalent), then distributes remaining profit as **distributions** (not subject to SE tax). The savings come from SE tax avoided on distributions.

```python
def scorp_vs_sole_prop(
    net_business_profit: float,
    reasonable_salary: float,       # W-2 salary you'd pay yourself
    payroll_admin_annual_cost: float = 2000,  # Payroll service + extra CPA cost
    marginal_income_tax_rate: float = 0.24,
    ss_wage_base_2026: float = 176100,
) -> dict:
    """
    Compare total tax: Sole Proprietorship vs. S-Corp election.

    Key insight: S-Corp avoids 15.3% SE tax on the distribution portion.
    Above the SS wage base, only 2.9% Medicare is avoided (smaller benefit).
    """
    if reasonable_salary > net_business_profit:
        return {"error": "Reasonable salary cannot exceed total profit"}

    distribution = net_business_profit - reasonable_salary

    # --- Sole Proprietorship ---
    sp_se_tax = self_employment_tax(net_business_profit)["total_se_tax"]
    sp_se_deduction = sp_se_tax / 2
    sp_taxable_income = net_business_profit - sp_se_deduction
    sp_income_tax = sp_taxable_income * marginal_income_tax_rate
    sp_total_tax = sp_se_tax + sp_income_tax

    # --- S-Corporation ---
    # Payroll taxes on salary (employer + employee share = same as SE tax)
    salary_se_equivalent = self_employment_tax(reasonable_salary)["total_se_tax"]
    # Employer's half is deductible business expense; employee's half via W-2
    employer_fica = salary_se_equivalent / 2  # Employer pays half

    # Taxable income: profit - employer FICA - payroll admin cost
    scorp_business_deductions = employer_fica + payroll_admin_annual_cost
    scorp_taxable_income = net_business_profit - scorp_business_deductions
    scorp_income_tax = scorp_taxable_income * marginal_income_tax_rate
    scorp_total_tax = salary_se_equivalent + scorp_income_tax + payroll_admin_annual_cost

    annual_savings = sp_total_tax - scorp_total_tax

    return {
        "net_business_profit": round(net_business_profit, 0),
        "sole_prop_se_tax": round(sp_se_tax, 0),
        "sole_prop_income_tax": round(sp_income_tax, 0),
        "sole_prop_total_tax": round(sp_total_tax, 0),
        "scorp_salary": round(reasonable_salary, 0),
        "scorp_distribution": round(distribution, 0),
        "scorp_payroll_tax": round(salary_se_equivalent, 0),
        "scorp_income_tax": round(scorp_income_tax, 0),
        "scorp_admin_cost": round(payroll_admin_annual_cost, 0),
        "scorp_total_cost": round(scorp_total_tax, 0),
        "annual_savings_from_scorp": round(annual_savings, 0),
        "breakeven": "S-Corp saves money" if annual_savings > 0 else "Sole Prop cheaper at this income",
    }

# Test across income levels
for profit in [60000, 100000, 150000, 250000]:
    salary = min(profit * 0.5, 80000)  # Simplified reasonable salary estimate
    result = scorp_vs_sole_prop(profit, salary)
    print(f"Profit ${profit:,} | Salary ${salary:,} | "
          f"S-Corp saves: ${result['annual_savings_from_scorp']:,}/yr")
```

### S-Corp Breakeven Rule of Thumb

The S-Corp election generally makes financial sense when:
- Net business profit > **$80,000–$100,000** annually
- The SE tax savings exceed payroll administration costs (~$2,000–$4,000/year)
- You have the discipline to run payroll and file Form 1120-S annually

---

## Reasonable Compensation Analysis

The IRS requires S-Corp owner-employees to pay themselves a **"reasonable" W-2 salary** before taking distributions. Paying an artificially low salary to maximize tax-free distributions is the #1 S-Corp audit trigger.

### IRS Factors for Reasonable Compensation

The IRS examines:
1. Training, experience, duties, and responsibilities
2. Time and effort devoted to the business
3. Dividend history of the corporation
4. Payments to non-shareholder employees for similar services
5. What comparable businesses pay for similar services (the primary standard)

### Data Sources for Comp Benchmarking

- [Bureau of Labor Statistics — Occupational Outlook Handbook](https://www.bls.gov/ooh/) — Median wages by occupation
- [Salary.com](https://www.salary.com/) — Market compensation data
- [RCReports](https://www.rcreports.com/) — Purpose-built S-Corp reasonable comp software (used by CPAs)
- [IRS Job Aid on Reasonable Compensation](https://www.irs.gov/pub/irs-utl/framing_the_issue_reasonableness_of_compensation_for_s_corporation_officer_shareholders.pdf) — Official IRS guidance document

```python
def reasonable_salary_range(
    annual_hours_worked: int,
    industry_median_hourly_rate: float,
    industry_percentile_25_hourly: float,
    industry_percentile_75_hourly: float,
) -> dict:
    """
    Estimate reasonable salary range based on market rates and time worked.
    For a working owner, hourly rate × hours is a common defensible methodology.
    """
    low = annual_hours_worked * industry_percentile_25_hourly
    median = annual_hours_worked * industry_median_hourly_rate
    high = annual_hours_worked * industry_percentile_75_hourly

    return {
        "annual_hours_worked": annual_hours_worked,
        "reasonable_salary_low": round(low, 0),
        "reasonable_salary_median": round(median, 0),
        "reasonable_salary_high": round(high, 0),
        "note": "Document the methodology used. BLS OOH and industry surveys are defensible sources.",
    }

# Freelance software developer, 1,500 hours/year, $75-$120/hr market rate
result = reasonable_salary_range(1500, 95, 75, 120)
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## Estimated Quarterly Tax Calculator

Self-employed individuals and S-Corp shareholders with significant distributions must pay **estimated quarterly taxes** (Form 1040-ES) to avoid underpayment penalties.

### 2026 Estimated Tax Due Dates

| Period | Due Date |
|--------|----------|
| January 1 – March 31 | April 15, 2026 |
| April 1 – May 31 | June 16, 2026 |
| June 1 – August 31 | September 15, 2026 |
| September 1 – December 31 | January 15, 2027 |

```python
def quarterly_estimated_tax(
    expected_annual_net_income: float,
    expected_se_tax: float,          # From self_employment_tax() above
    expected_income_tax: float,      # Estimated annual federal income tax
    withholding_from_w2: float = 0,  # If you also have a W-2 job
    prior_year_tax: float = None,    # For safe harbor calculation
) -> dict:
    """
    Calculate quarterly estimated tax payments.

    Safe Harbor methods (to avoid underpayment penalty):
    1. Pay 100% of prior year tax (110% if AGI > $150k)
    2. Pay 90% of current year tax

    Always pay the LESSER of the two methods to minimize cash flow.
    """
    total_expected_tax = expected_se_tax + expected_income_tax
    net_tax_after_withholding = max(0, total_expected_tax - withholding_from_w2)

    # Method 1: 90% of current year
    quarterly_90pct = net_tax_after_withholding * 0.90 / 4

    # Method 2: Prior year safe harbor (100% or 110%)
    if prior_year_tax:
        safe_harbor_pct = 1.10 if expected_annual_net_income > 150000 else 1.00
        quarterly_prior_year = (prior_year_tax * safe_harbor_pct) / 4
    else:
        quarterly_prior_year = None

    return {
        "total_expected_annual_tax": round(total_expected_tax, 0),
        "quarterly_90pct_current_year": round(quarterly_90pct, 0),
        "quarterly_prior_year_safe_harbor": round(quarterly_prior_year, 0) if quarterly_prior_year else "N/A (provide prior year tax)",
        "recommended_quarterly_payment": round(
            min(quarterly_90pct, quarterly_prior_year) if quarterly_prior_year else quarterly_90pct, 0
        ),
        "due_dates": ["Apr 15", "Jun 16", "Sep 15", "Jan 15 (next year)"],
    }

# $120k net income, SE tax ~$16,955, income tax ~$18,000, prior year tax $30,000
result = quarterly_estimated_tax(120000, 16955, 18000, 0, 30000)
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## QBI Deduction (§199A) for Small Businesses

The 20% QBI deduction reduces taxable income for qualifying pass-through businesses. Key rules:

- **Specified Service Trade or Business (SSTB)**: Law, accounting, health, financial services, consulting — QBI deduction phases out for high-income SSTBs
- **Non-SSTB**: Full QBI deduction available (subject to W-2 wage limits above income thresholds)
- **TCJA sunset risk**: §199A expires December 31, 2025 if TCJA is not extended

See the [awesome-tcja-2026-sunset](https://github.com/search?q=awesome-tcja-2026-sunset) companion repo for the QBI formula and sunset planning details.

---

## Section 179 & Bonus Depreciation

Small businesses can **immediately expense** business equipment and software rather than depreciating over years.

| Provision | 2025 | 2026 | Notes |
|-----------|------|------|-------|
| Section 179 deduction limit | $1,220,000 | ~$1,250,000 (adj.) | Cannot exceed net income |
| Bonus depreciation | 40% | 20% | Phasing down per TCJA schedule |

```python
def section_179_benefit(
    asset_cost: float,
    business_income: float,         # §179 cannot create a loss
    marginal_tax_rate: float,
    bonus_depreciation_pct: float = 0.20,  # 2026: 20% per TCJA phase-down
    section_179_limit: float = 1250000,    # Approx. 2026
) -> dict:
    """
    Calculate first-year deduction using Section 179 + bonus depreciation.
    """
    # Section 179 (limited to business income)
    sec_179 = min(asset_cost, section_179_limit, business_income)
    remaining = asset_cost - sec_179

    # Bonus depreciation on remaining balance
    bonus = remaining * bonus_depreciation_pct
    total_year1_deduction = sec_179 + bonus
    tax_saving = total_year1_deduction * marginal_tax_rate

    return {
        "asset_cost": round(asset_cost, 0),
        "section_179_deduction": round(sec_179, 0),
        "bonus_depreciation": round(bonus, 0),
        "total_year1_deduction": round(total_year1_deduction, 0),
        "first_year_tax_saving": round(tax_saving, 0),
        "remaining_to_depreciate": round(asset_cost - total_year1_deduction, 0),
    }

# $50,000 equipment purchase, $150k net income, 24% bracket
result = section_179_benefit(50000, 150000, 0.24)
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## Home Office Deduction

Two methods: **Simplified** (flat rate) vs. **Regular** (actual expenses):

```python
def home_office_deduction(
    home_office_sq_ft: float,
    total_home_sq_ft: float,
    annual_rent_or_mortgage_interest: float,
    annual_utilities: float,
    annual_home_insurance: float,
    annual_repairs_allocated: float = 0,
    use_simplified: bool = False,
) -> dict:
    """
    Calculate home office deduction.
    Simplified method: $5/sq ft, max 300 sq ft = max $1,500/year.
    Regular method: Actual expenses × business use percentage.

    IMPORTANT: Home office must be used REGULARLY and EXCLUSIVELY for business.
    """
    if use_simplified:
        deduction = min(home_office_sq_ft, 300) * 5
        return {
            "method": "Simplified",
            "deduction": round(deduction, 0),
            "note": "Cannot also claim home depreciation. No carryforward of excess.",
        }

    business_use_pct = home_office_sq_ft / total_home_sq_ft
    total_home_expenses = (
        annual_rent_or_mortgage_interest
        + annual_utilities
        + annual_home_insurance
        + annual_repairs_allocated
    )
    deduction = total_home_expenses * business_use_pct

    return {
        "method": "Regular (Actual Expenses)",
        "business_use_percentage": f"{business_use_pct:.1%}",
        "total_home_expenses": round(total_home_expenses, 0),
        "deduction": round(deduction, 0),
        "note": "Also allocate depreciation of the home (Form 8829). Keep detailed records.",
    }

# 200 sq ft office in 1,500 sq ft home, $24k rent + $3,600 utilities + $1,200 insurance
result = home_office_deduction(200, 1500, 24000, 3600, 1200)
for k, v in result.items():
    print(f"{k}: {v}")
# Business use: 13.3% | Deduction: ~$3,840
```

---

## Self-Employed Health Insurance Deduction

Self-employed individuals can deduct **100% of health insurance premiums** (including family coverage) as an above-the-line deduction — reducing AGI dollar for dollar. This includes dental and qualified long-term care premiums.

```python
def self_employed_health_deduction(
    annual_premiums_paid: float,
    net_business_profit: float,
    w2_employer_sponsored_plan_available: bool = False,
) -> dict:
    """
    Self-employed health insurance deduction (IRC §162(l)).
    Cannot exceed net profit from the business.
    Not available if eligible for employer-sponsored plan through employer or spouse's employer.
    """
    if w2_employer_sponsored_plan_available:
        return {
            "deduction": 0,
            "note": "No deduction if eligible for employer-sponsored plan (even if you don't enroll)",
        }
    deduction = min(annual_premiums_paid, net_business_profit)
    return {
        "premiums_paid": round(annual_premiums_paid, 0),
        "deduction": round(deduction, 0),
        "note": "Above-the-line deduction — reduces AGI. Claim on Form 1040 Schedule 1.",
    }
```

---

## Solo 401k & SEP-IRA Contribution Limits

Self-employed individuals have access to powerful retirement accounts:

| Account | 2026 Employee Contribution | Employer (Self) Contribution | Total Max |
|---------|--------------------------|------------------------------|-----------|
| Solo 401(k) | $23,500 ($31,000 age 50+) | 25% of W-2 or 20% of net SE income | $70,000 |
| SEP-IRA | N/A | 25% of W-2 or 20% of net SE income | $70,000 |
| SIMPLE IRA | $16,500 ($20,000 age 50+) | 2% fixed or 3% match | ~$35,000 |

```python
def solo_401k_max_contribution(
    net_se_income: float,           # Schedule C net profit
    age: int,
    employee_contribution: float = None,  # Default to max
) -> dict:
    """
    Calculate maximum Solo 401(k) contribution for self-employed individuals.
    Employee contribution limit 2026: $23,500 ($31,000 age 50+)
    Employer contribution: 20% of net SE income (after SE tax deduction)
    Total limit: $70,000 ($77,500 age 50+)
    """
    EMPLOYEE_MAX = 31000 if age >= 50 else 23500
    TOTAL_LIMIT = 77500 if age >= 50 else 70000

    employee_contrib = employee_contribution if employee_contribution else EMPLOYEE_MAX
    employee_contrib = min(employee_contrib, EMPLOYEE_MAX, net_se_income)

    # Employer contribution: 20% of net SE income (after deduction for ½ SE tax)
    # Exact formula: net SE income × (1 - 0.9235 × 0.153 / 2) ≈ × 0.9293 × 0.20
    se_tax_deduction = net_se_income * 0.9235 * 0.153 / 2
    adjusted_se_income = net_se_income - se_tax_deduction
    employer_contrib = adjusted_se_income * 0.20

    total = min(employee_contrib + employer_contrib, TOTAL_LIMIT)

    return {
        "net_se_income": round(net_se_income, 0),
        "employee_contribution": round(employee_contrib, 0),
        "employer_contribution": round(employer_contrib, 0),
        "total_contribution": round(total, 0),
        "tax_savings_at_24pct": round(total * 0.24, 0),
    }

for income in [60000, 100000, 150000]:
    result = solo_401k_max_contribution(income, age=40)
    print(f"Net SE ${income:,}: Max contribution ${result['total_contribution']:,} "
          f"(saves ~${result['tax_savings_at_24pct']:,} in taxes)")
```

---

## Official IRS Resources

- [IRS Publication 334 — Tax Guide for Small Business](https://www.irs.gov/publications/p334) — Schedule C comprehensive guide
- [IRS Publication 15 — Employer's Tax Guide](https://www.irs.gov/publications/p15) — Payroll tax withholding and deposit rules
- [IRS Publication 535 — Business Expenses](https://www.irs.gov/publications/p535) — Deductible business expenses
- [IRS Publication 587 — Business Use of Your Home](https://www.irs.gov/publications/p587) — Home office deduction
- [Form 2553 — Election by a Small Business Corporation](https://www.irs.gov/forms-pubs/about-form-2553) — S-Corp election (must file within 75 days of formation, or by March 15 for next year)
- [IRS Topic 407 — Business Income](https://www.irs.gov/taxtopics/tc407)
- [IRS Audit Technique Guide — S Corporations](https://www.irs.gov/pub/irs-mssp/s_corp.pdf) — What IRS looks for in S-Corp audits

---

## Further Reading

- **Mike Piper — "LLC vs. S-Corp vs. C-Corp Explained in 100 Pages or Less"** — Most accessible single-volume guide
- **The Tax Advisor (AICPA)** — S-Corporation Reasonable Compensation articles — Practitioner-level analysis
- **r/tax (Reddit)** — "S-Corp Election FAQ" pinned post — Community experience with real-world transition stories
- **Intuit ProConnect Blog** — QBI deduction SSTB classification analysis — Important for consultants, accountants, lawyers

For modeling your net take-home pay under different entity structures and salary levels, [TaxLogic.cc](https://taxlogic.cc) provides free salary calculators covering all 50 US states.

[SmartBizCalc](https://smartbizcalc.com) — Free browser-based calculators covering self-employment tax, quarterly estimated tax, S-Corp salary optimization, LLC vs S-Corp comparison, payroll tax, and 1099 vs W-2 cost analysis. No signup required.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs with updated contribution limits, corrected IRC citations, or additional entity comparison examples are especially welcome.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
