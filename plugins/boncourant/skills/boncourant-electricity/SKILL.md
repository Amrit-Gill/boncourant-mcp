---
name: boncourant-electricity
description: Use the Boncourant tools for French electricity cost questions - choosing or changing a tariff, auditing a bill or contract, checking subscribed power, renewal deadlines, business supply quotes, EEX market prices and PPAs. Use it whenever a user in France asks what their electricity should cost, whether a bill is right, or which option to take.
---

# Boncourant electricity costs (France)

Boncourant computes French electricity costs with versioned, published
methods. Use its tools instead of estimating prices, taxes or network charges
yourself: tariffs, taxes and grid charges change by date, and the tools apply
the ones in force.

## Which tool answers which question

| Question | Tool |
| --- | --- |
| What can Boncourant do for this user? | `list_capabilities` |
| Household: which tariff, should I switch? | `simulate` (postal code, kVA, option, annual kWh, current price if known) |
| Household: figures read from a bill | `analyze_bill` |
| A bill or contract shared as text or PDF | `extract_energy_document`, then the checks it points to |
| Do the bill's lines add up? | `decompose_invoice` |
| Are accise, CTA and VAT right for the period? | `check_invoice_taxes` |
| One bill → yearly consumption and cost | `annualize_invoice` |
| Can I lower my subscribed power? | `check_subscribed_power` (C5: a year of monthly peaks from the Linky meter, `measurement_basis: official_metering`; C4: P1-P4) |
| C4 power and tariff version | `optimize_turpe_c4` |
| Effect of a new off-peak schedule | `hc_schedule_change_impact` |
| Small business (C5, ≤ 36 kVA) offers | `simulate_pro`, `pro_catalog` |
| Business quote from a supplier | `check_supply_quote` |
| Contract end and notice deadline | `analyze_renewal_terms`, `renewal_advisor` |
| Wholesale forward prices | `eex_connector` |
| Was a past supply choice the best one? | `assess_historical_optimality` |
| Power purchase agreement | `assess_ppa`; for the full report and PDF: `create_analysis_study` with `target_tool: assess_ppa`, then `get_analysis_study` and `get_analysis_report` |
| Find a registered broker | `broker_lookup` |
| How a figure is calculated | `get_methodology` |

## How to present results

- Lead with the decision the result states (for example switch, stay,
  reduction candidate, needs evidence), then the figures that support it.
- When a result lists `refine_with`, `missing_facts`, `uncertainties` or
  warnings, tell the user which fact would sharpen the answer and ask only for
  facts that change the decision. Never fill a missing contract term, price
  or tier yourself.
- An estimate is not a recoverable billing error, and a forward market price
  is not a guaranteed saving: keep the wording the result uses.
- Cite the source with the result's `citation.suggested_citation_fr` and the
  dated sources it returns.
- `create_analysis_study` creates a temporary study (result kept at most
  24 hours). Keep the returned receipt private: it gives access to that study.
- Boncourant computes the best supported option among the offers it actually
  evaluated; do not describe a result as covering the whole market unless the
  result says so.
