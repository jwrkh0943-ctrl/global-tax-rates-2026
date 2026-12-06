# Global Tax & Compliance Rules — 2026

A machine-readable snapshot of the 2026 / 2027 tax, payroll and compliance constants behind [rulecalc.io](https://rulecalc.io) — 100 free, sign-up-free calculators for freelancers, sellers and small businesses in 30+ jurisdictions.

The same dataset, with a browsable table, citation block and free vs paid comparison, is published at **https://rulecalc.io/data/** (v2.0.0, 31 jurisdictions). Every value in this repository is the value the live calculator uses. Each entry names the authority it follows and links the page that implements it, so a number can be traced and challenged rather than trusted.

```
rules-2026.json        # 37 rule objects, one per rule change or rate set
rules-2026.csv         # the same rows for spreadsheets (key_figure included)
rules.schema.json      # JSON Schema (draft 2020-12) for the JSON file
```

## Why this exists

Most tax data online is either a paywalled table, a PDF that changes every January, or a blog post with no date on it. We rebuild these constants every time a country changes a threshold, and we were already keeping them in one place — so we are publishing them.

The dataset is deliberately narrow. It covers the rules that change the answer to "how much do I actually keep?" — contribution rates, thresholds, effective dates — not every bracket in every tax code.

## What's inside (37 entries)

| Country / scope | Rule | Effective |
|---|---|---|
| AU | Payday Super: 12% SG paid each pay cycle, 7-business-day deadline | 2026-07-01 |
| AE | Small Business Relief: 0% on revenue ≤ AED 3,000,000 (to 2029) | 2023-06-01 |
| US | Form 1040-ES safe harbor (90% / 100% / 110%) and due dates | 2026-01-01 |
| US | Overtime rules and exempt-salary floors for CA, NY, TX, FL, IL, WA | 2026-01-01 |
| US | S-corp election: 2026 SS wage base $184,500, 12.4% + 2.9% | 2026-01-01 |
| GB | Making Tax Digital for Income Tax: £50k / £30k / £20k start dates | 2026-04-06 |
| GB | 2026/27 dividend tax (10.75/35.75/39.35%) and CGT (18/24%) | 2026-04-06 |
| JP | 10.21% withholding on freelance fees (20.42% above ¥1,000,000) | 2026-01-01 |
| JP | Furusato nozei cap: levy × 20% ÷ (90% − rate × 1.021) + ¥2,000, pay by 31 Dec | 2026-01-01 |
| DE | §19 UStG Kleinunternehmer limits: €25,000 / €100,000 | 2025-01-01 |
| DE | Minijob €603, Übergangsbereich to €2,000, employer 31.17% / 14.62% | 2026-01-01 |
| DE | Elterngeld 65–67%, €300–1,800 a month, €175,000 income limit (births from 1 Apr 2025) | 2025-04-01 |
| FR | URSSAF micro-entrepreneur rates 12.3 / 21.2 / 23.2 / 25.6% | 2026-01-01 |
| IT | Regime forfettario: €100,000 tax / €85,000 VAT / €115,000 exit | 2027-01-01 |
| RO | Micro-enterprise 1% (3% abolished), ceiling €100,000 | 2026-01-01 |
| CZ | Paušální daň 9,661 / 16,745 / 27,139 CZK per month | 2027-01-01 |
| SG | CPF ordinary wage ceiling SGD 8,000, +1.5pp for ages 55–65 | 2026-01-01 |
| NZ | KiwiSaver 3.5% employee / 3.5% employer, 4% from 2028 | 2026-04-01 |
| IE | Auto-enrolment: 1.5% / 1.5% / 0.5% State top-up | 2026-01-01 |
| SE | ISK schablon tax 1.065% (2026) → 1.164% (2027), SEK 300,000 free | 2027-01-01 |
| DK | Three-tier state tax: 7.5% over 641,200 / 7.5% over 777,900 / 5% over 2,592,700 | 2026-01-01 |
| MY | MyInvois exemption up to RM3,000,000; RM200–20,000 penalties | 2026-09-01 |
| BR | PIS/Cofins replaced: CBS 11.2% + IBS 0.1% | 2027-01-01 |
| BE | 10% capital gains tax, €10,000 exemption, 31-12-2025 valuation | 2026-01-01 |
| PL | KSeF 2.0 obligation, 10,000 zł consumer-invoice limit | 2026-02-01 |
| PH | Stock transaction tax 0.6% → 0.1% (CMEPA) | 2026-01-01 |
| AT | €170 / 15 hours tax-free overtime; Aktivpension €1,250 from 2027 | 2026-01-01 |
| PT | IRS Jovem 100/75/50/25%, cap 55 × IAS = €29,542.15 | 2026-01-01 |
| IN | Income-tax Act 2025: ₹75,000 standard deduction, ₹60,000 rebate | 2026-04-01 |
| TW | NHI 58 insured-amount levels, NT$29,500–313,000, 4× bonus threshold | 2026-01-01 |
| ES | Autónomo cotización by real earnings: 15 tramos, 7% generic expenses | 2026-01-01 |
| NL | Wet DBA enforcement and the low-hourly-rate presumption | 2027-01-01 |
| ID | Shopee order processing fee Rp1,250, UMKM final 0.5% | 2026-12-01 |
| Global | Etsy fee stack: 6.5% + 3% + $0.25 + $0.20 listing + offsite ads | 2026-01-01 |
| CA | FHSA $8,000 / $40,000, HBP $60,000, 2026 RRSP $33,810 | 2026-01-01 |
| CH | Quellensteuer vs NOV: 26 cantons, NOV application by 31 Mar 2027 | 2026-01-01 |
| KR | Year-end settlement: card 15% / cash 30% / transit 40% above 25%, rent cap ₩10m | 2026-01-01 |

## Changes in 2.0.0

- Four new entries: Switzerland (26 cantons, NOV), Japan furusato nozei, German Elterngeld 2026 and the Korean year-end settlement.
- Every entry gains `countryName`, `keyFigure` (a citation-ready sentence), `sourceUrl` (the authority's own page) and `checkedOn`.
- `rules-2026.csv` added.

## Format

```json
{
  "id": "de-kleinunternehmer-2025",
  "country": "DE",
  "jurisdiction": "Germany (federal)",
  "topic": "vat",
  "title": "Kleinunternehmerregelung thresholds under §19 UStG (2025 wording onwards)",
  "effectiveFrom": "2025-01-01",
  "values": {
    "priorYearTurnoverLimitEur": 25000,
    "currentYearTurnoverLimitEur": 100000,
    "standardVatPct": 19,
    "reducedVatPct": 7
  },
  "authority": "§19 UStG as amended by the Wachstumschancengesetz",
  "calculator": "https://rulecalc.io/de-rechner/kleinunternehmer-rechner.html"
}
```

`authority` is the law, agency publication or platform policy the value comes from. `calculator` is the page where the value is applied and tested — if a number looks wrong, that page is where to reproduce it.

## Use it

```bash
curl -s https://raw.githubusercontent.com/jwrkh0943-ctrl/global-tax-rates-2026/main/rules-2026.json \
  | jq '.rules[] | select(.country=="JP") | {title, values}'
```

Or, in Python:

```python
import json, urllib.request
data = json.load(urllib.request.urlopen(
    "https://raw.githubusercontent.com/jwrkh0943-ctrl/global-tax-rates-2026/main/rules-2026.json"))
jp = next(r for r in data["rules"] if r["id"] == "jp-freelance-withholding-2026")
print(jp["values"]["withholdingRatePct"])   # 10.21
```

## Coverage and limits

- **Not tax advice.** These are the constants, not your answer. Filing status, deductions, treaties and local surtaxes decide the rest.
- **A snapshot, not a feed.** `asOf` is 2026-12-06. Rules already legislated for 2027 are included with `effectiveFrom` in the future — check that field before applying a value.
- **Where a rule is territorial, the jurisdiction says so.** US overtime covers six states, not fifty; the calculator page lists which and why.
- **Rates that a marketplace sets unilaterally** (Etsy, Shopee) come from the platform's published fee schedule, checked on the date above.

## Related calculators

- Hub: <https://rulecalc.io/>
- Etsy, POD, Twitch, TikTok, YouTube payouts: <https://rulecalc.io/microcalc/>
- US/UK/CA/AU/PL/EU business & regulatory calculators: <https://rulecalc.io/b2b-calc/>
- Japan: <https://rulecalc.io/jp-calc/> — Germany: <https://rulecalc.io/de-rechner/> — France: <https://rulecalc.io/fr-calc/> — Spain: <https://rulecalc.io/es-calc/>
- India, Singapore, Indonesia, Taiwan, Brazil and 20 more: <https://rulecalc.io/#tools>

All calculators are static HTML + JavaScript, run entirely in the browser, need no account, and upload nothing.

## Contributing

Corrections are welcome and are the point of publishing this. Open an issue with:

1. the entry `id`,
2. the value you believe is right,
3. a link to the primary source (tax authority, statute, or platform policy page) and the date you checked it.

We will not merge a change that cites a secondary blog as its only source.

## License

MIT — see [LICENSE](LICENSE). Attribution appreciated but not required; a link to <https://rulecalc.io/> is the polite version.
