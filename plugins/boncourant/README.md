# Boncourant for Claude

Boncourant calculates electricity costs in France. This plugin connects Claude
to the public Boncourant MCP server (`https://boncourant.fr/mcp`, no account,
no authentication) and adds a skill that tells Claude which tool answers which
question.

With it, Claude can:

- recommend the best supported tariff for a household or a small business, or
  say that staying is best;
- audit a bill or contract: totals, taxes (accise, CTA, VAT), network charges;
- check subscribed power from a year of Linky meter peaks, and C4 power
  options;
- date a renewal notice deadline and read business supply quotes against EEX
  forward prices;
- assess a PPA and produce a report with a PDF.

Every result is computed by versioned, published methods and cites its dated
sources (CRE, Enedis, Médiateur national de l'énergie, EEX). Calculations are
stateless; documents are read in memory and not kept, and a temporary study
keeps its result for at most 24 hours. No action is ever taken with a supplier
or a customer account.

- Documentation: https://boncourant.fr/agents
- Methods: https://boncourant.fr/methodology
- Support: https://boncourant.fr/aide
- Privacy: https://boncourant.fr/rgpd · Terms: https://boncourant.fr/cgu

Published by AnalyticoTech (SARL, 983 361 924 RCS Metz). The plugin files are
under the MIT licence; the methods are published under CC BY 4.0.
