# Lead Generation Agency Email Readiness Index, 2026-12

The public email records (MX, SPF, DMARC, with DKIM, BIMI, MTA-STS and TLS-RPT reported) of 348 B2B lead generation, cold email, appointment setting and SDR outsourcing agency domains, read from DNS and graded A to F. Totals cover every domain; only agencies graded A or B are named.

- **Canonical page:** https://roimaxi.com/research/lead-generation-agency-email-readiness-index
- **Publisher:** ROI Maximizer (https://roimaxi.com), itself a lead generation agency (see Disclosure)
- **Edition:** 2026-12 (the first)
- **Records read:** 9 December 2026
- **Published on the canonical page:** 9 December 2026. This repository copy: 11 December 2026
- **Licence:** CC BY 4.0 (see `LICENSE`)
- **Also on:** Hugging Face, https://huggingface.co/datasets/muhalaa/lead-generation-agency-email-readiness-index ; Kaggle, https://www.kaggle.com/datasets/moealhosni/lead-generation-agency-email-readiness-2026-12
- **Sister datasets:** the same checks on US banks (https://github.com/muhalaa/us-bank-email-readiness-index), US credit unions (https://github.com/muhalaa/us-credit-union-email-readiness-index) and UK banks and building societies (https://github.com/muhalaa/uk-bank-email-readiness-index)

## What is in it

| File | Rows | What it is |
|---|---|---|
| `data/lead-generation-agency-email-readiness-aggregates.csv` | 17 | Totals for all 348 graded domains, and by listed size, headquarters country and source. No agency is named. |
| `data/lead-generation-agency-email-readiness-a-b.csv` | 259 | The agencies graded A (103) or B (156), on 260 domains, with each one's DMARC policy, SPF ending, mail provider, DKIM, BIMI and MTA-STS, and for a B, the setting that kept it from an A. |

The 88 domains graded C, D or F are counted in the totals and never named. This is the rule the canonical page follows, and this copy follows it too: the named file is the same list the page publishes.

The data is about companies and their public DNS records. It contains no personal data: no names of people, no email addresses, no contact details.

## Headline figures (2026-12)

All 348 agency domains (records read 9 December 2026):

| Reading | Value |
|---|---|
| Grade A | 29.9% (104 domains) |
| Grade A or B | 74.7% |
| Grade D or F | 21% |
| Enforcing DMARC (quarantine or reject) | 40.8% |
| DMARC at p=none | 44.3% |
| No DMARC record | 14.9% |
| Any SPF error | 11.5% |

Grades by domain: A 104, B 156, C 15, D 59, F 14. Most B grades come from one setting: 129 of the 156 B domains publish DMARC at `p=none` and have no other warning.

By size, agencies with 1 to 9 employees enforce DMARC 30.2% of the time, against 52.1% for agencies with 250 or more. For comparison, 72.4% of every FDIC-insured US bank with a website enforce DMARC (read 9 November 2026 by the same code).

## Disclosure

ROI Maximizer is a lead generation agency. roimaxi.com was checked the same way on the same day and is kept out of every total. It scores A (p=quarantine, SPF ~all, DKIM found; no DMARC reporting address, no BIMI, no MTA-STS).

## Method

**The population.** Agencies that sell B2B lead generation, cold email, appointment setting or SDR outsourcing, from three sources read on 9 December 2026 without a login: Clutch's lead generation (pages 1 to 4), appointment setting (1 to 3) and sales outsourcing (1 to 2) category pages, 225 unique profiles; GoodFirms' lead generation category (pages 1 to 3), 144 listings; and the 66 agencies roimaxi.com's own pages already link to as lead generation, cold email, appointment setting or SDR providers. Each list was read in its default order.

**The domain.** The website on each listing (Clutch's "Visit website" link, or the most-linked website on the profile; GoodFirms' "Visit Website" link; the domain our pages link to), cut to its registrable domain. 435 source entries gave 351 unique domains; 34 Clutch entries had no website that could be read. 3 dead domains (no A and no MX record) were dropped, leaving 348 graded. 43 domains came from more than one source.

**Size and country** come from the directory listing. Where Clutch and GoodFirms disagree, Clutch (read first) wins. Agencies found only on roimaxi.com pages have neither.

**The checks.** The same code as the free email setup checker at https://roimaxi.com/tools/email-setup-checker and the bank indexes: MX records; the SPF record, its includes followed and its DNS lookups counted against the limit of 10 in RFC 7208; the DMARC record, parsed for `p=`, `sp=`, `pct=` and `rua=`; DKIM keys looked for on 10 common selectors (google, selector1, selector2, default, k1, s1, s2, resend, mail, dkim). MX, SPF and DMARC are graded. DKIM, BIMI (`default._bimi`), MTA-STS (the `_mta-sts` record, then the mode in the policy file) and TLS-RPT (`_smtp._tls`) are reported only.

**DNS.** Cloudflare DNS-over-HTTPS (`cloudflare-dns.com`), with Google DNS-over-HTTPS (`dns.google`) as the fallback, read on 9 December 2026. At most 8 queries in flight; a domain whose graded lookup failed was retried once. Every domain got a grade.

## How grades are computed

MX, SPF and DMARC each end in pass, warn or fail. The grade is capped by the worst findings, never averaged:

| Grade | Rule | Meaning |
|---|---|---|
| A | no fail, no warn | Nothing in the records will stop mail |
| B | one warn | One setting does less than it seems to |
| C | two or more warns | Two settings do less than they seem to |
| D | one fail | One required record is missing or broken |
| F | two or more fails | Two or more essentials are missing or broken |

DMARC at `p=none` is a warning, and a missing DMARC record is a fail.

## Columns

### `lead-generation-agency-email-readiness-aggregates.csv`

One row per group. Shares (`_pct`) are percentages of graded domains, to one decimal place.

| Column | Description |
|---|---|
| `group` | `all`, `size` (employee band on the directory listing), `country` (headquarters on the listing; countries with fewer than 10 graded domains are summed in one row) or `source` (a domain can come from more than one source, so source rows add up to more than 348). |
| `label` | The group's label. |
| `agencies`, `graded` | Agency domains in the group; graded. |
| `grade_a` ... `grade_f` | Count at each grade. |
| `grade_a_or_b_pct`, `grade_d_or_f_pct` | Share at A or B; share at D or F. |
| `dmarc_reject`, `dmarc_quarantine`, `dmarc_enforcing_pct` | Count at p=reject; at p=quarantine; share enforcing (either). |
| `dmarc_none`, `dmarc_none_pct`, `dmarc_missing`, `dmarc_missing_pct` | At p=none; no DMARC record; with shares. |
| `spf_missing`, `spf_multiple`, `spf_over_10_lookups` | No SPF record; two or more records; over 10 lookups (estimate). |
| `spf_any_error`, `spf_any_error_pct` | Any SPF error: no record, two records, over 10 lookups, `+all`, or a failing SPF check. |
| `dkim_found_pct` | Share with a DKIM key on at least one of 10 common selectors (a lower bound). |
| `bimi`, `mta_sts`, `mta_sts_enforce`, `tls_rpt` | Domains with a BIMI record; an MTA-STS record; MTA-STS in enforce mode; a TLS-RPT record. |
| `mx_google`, `mx_microsoft`, `mx_other`, `mx_none` | Count by inbound mail provider, inferred from MX host names. |
| `fewer_than_20_graded` | `yes` when fewer than 20 domains were graded. Read those rows as small samples. |

### `lead-generation-agency-email-readiness-a-b.csv`

| Column | Description |
|---|---|
| `agency` | Agency name as listed. |
| `domain` | The agency's main web domain, as checked. One agency on two domains lists both, separated by `; `. |
| `grade` | A or B. |
| `dmarc_policy` | DMARC `p=` value: reject, quarantine or none. |
| `spf_all` | How the SPF record ends: `-all` or `~all`. |
| `mx_provider` | Inbound mail provider inferred from MX host names only: google, microsoft, proofpoint, self, other. |
| `dkim_found` | `yes`, or `not found` on the 10 common selectors (not proof that there is no DKIM). |
| `bimi` | `no`, `yes`, or `yes, with certificate`. |
| `mta_sts` | `no`, or `yes` with the mode in the policy file. |
| `why_not_a` | For a B, the one setting that kept it from an A. Empty for an A. |
| `checked` | Date the records were read (YYYY-MM-DD). |

## Limitations

- **Paid placement.** Both directories' default order includes paid placement, so the sample leans toward agencies that pay for visibility. It is not a random sample of all agencies.
- **Clutch limited the read.** It refused further category pages and 34 profile pages (HTTP 403, rate limiting), so those agencies are not in the sample.
- **Call centres are included.** The directory categories hold some firms that are not B2B lead generation specialists: answering services, BPO call centres and a few consumer-lead firms. They are kept, because the directories list them there; none was removed by hand.
- **Deduped by domain.** Leadium and FunnL each appear under two domains, and each domain counts once in the totals, so the 348 graded domains are 346 agencies. The named list shows each agency once.
- **Small countries.** Only the United States, India and "country not listed" have 20 or more graded domains.
- **One domain, one day.** The grade is of the agency's main web domain on 9 December 2026. Agencies send campaigns from other domains, which this index does not read, and records change. A grade says nothing about an agency's deliverability or the quality of its work.
- DKIM is a lower bound, and BIMI is read only at the default selector.

## Corrections

An agency that has changed its records can ask for a re-check through the canonical page or by opening an issue on this repository.

## How to cite

> ROI Maximizer. *Lead Generation Agency Email Readiness Index*, edition 2026-12, records read 9 December 2026. https://roimaxi.com/research/lead-generation-agency-email-readiness-index

BibTeX:

```bibtex
@misc{roimaxi_leadgen_agency_email_readiness_2026_12,
  author       = {{ROI Maximizer}},
  title        = {Lead Generation Agency Email Readiness Index, 2026-12},
  year         = {2026},
  month        = dec,
  howpublished = {\url{https://roimaxi.com/research/lead-generation-agency-email-readiness-index}},
  note         = {Dataset, CC BY 4.0. Mirror: https://github.com/muhalaa/lead-generation-agency-email-readiness-index}
}
```

`CITATION.cff` holds the same citation in machine-readable form.

## Licence

Data released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). You may share and adapt it for any purpose, including commercial use, as long as you credit ROI Maximizer and link to https://roimaxi.com/research/lead-generation-agency-email-readiness-index. Full text in `LICENSE`.
