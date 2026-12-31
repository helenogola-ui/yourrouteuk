# yourrouteuk.com

Source for **[yourrouteuk.com](https://yourrouteuk.com)** — a free signposting site
for immigrants in the UK. It does not explain the immigration rules. It points
people to the organisations allowed to tell them what the rules are: GOV.UK, the
NHS, regulators, and charities whose advisers are regulated.

## The pages

| File | Live at | What it holds |
| --- | --- | --- |
| `index.html` | `/` | The links hub, organised by situation: students, graduates, workers, asylum seekers and refugees, family, EU/EEA, settlement, daily life, problems, getting advice. |
| `scotland.html` | `/scotland.html` | What works differently in Scotland — health, housing, money, travel, education, legal help — organised around the reserved/devolved split. |
| `updates.html` | `/updates.html` | Dated summaries of UK and Scottish rule changes, consultations and parliamentary briefings, each linked to the primary document. |

Each page is one self-contained HTML file with its CSS inline. There is no build
step, no framework and no dependencies. `netlify.toml` tells Netlify to publish
the repository root as-is.

## Editorial standards

These are printed on the updates page itself, so readers can hold the site to a
standard they can see:

- **Published sources only.** Government documents, parliamentary papers, NHS
  pages, regulator registers, and charities with regulated advisers. No social
  media, forums, law firm blogs or unnamed contacts.
- **Description, not advice.** An entry says what a document says. It does not
  tell a reader what to do or what it means for their case.
- **No opinion.** Changes are not characterised as good, bad, fair or harsh.
  Where a change is contested, the entry records that and links to the dispute.
- **The primary document is always linked.** Where a summary and its source
  disagree, the source is right.
- **Precision about status.** Proposed, consulted on, laid before Parliament,
  piloted, ended and in force are five different things.
- **Corrections stay visible.** Errors are fixed and marked, not quietly
  deleted. This repository's commit history is what makes that checkable.

## Eligibility marking

Links that lead to something classed as **public funds** carry a "Check your
status first" marker; links unaffected by immigration status carry "Open to
everyone". A marker is a prompt to check, never a ruling on anyone's case.
Every Social Security Scotland payment is public funds, as are social housing,
council homelessness assistance and Council Tax Reduction.

## How changes reach the live site

Netlify watches this repository. A commit to the default branch deploys
automatically; there is nothing to upload by hand.

A scheduled task checks these sources every Monday and drafts entries for the
updates page. Nothing is published without the site owner approving it first.

1. [Immigration Rules: statement of changes](https://www.gov.uk/government/collections/immigration-rules-statement-of-changes)
2. [House of Commons Library, immigration](https://commonslibrary.parliament.uk/topic/immigration/)
3. [GOV.UK news and communications](https://www.gov.uk/search/news-and-communications)
4. [GOV.UK policy papers and consultations](https://www.gov.uk/search/policy-papers-and-consultations)
5. [Scottish Government: asylum and refugees](https://www.gov.scot/policies/asylum-and-refugees/latest/)
6. [Scottish Parliament committees](https://www.parliament.scot/chamber-and-committees/committees)
7. [Transport Scotland: concessionary travel](https://transport.gov.scot/concessionary-travel/)

## Analytics

Cloudflare Web Analytics, which sets no cookies and does not profile visitors.
Chosen deliberately: people reading this site may be in a precarious position,
and their browsing should not be fed to an advertising business.

## Found an error?

Dead link, wrong fact, organisation that has closed:
**hello@yourrouteuk.com**. Corrections are welcome and are made quickly.

## Not legal advice

Nothing here is legal advice, and the site is not a substitute for advice about
an individual case. Anyone whose situation turns on it should speak to an
adviser regulated by the [Immigration Advice Authority](https://portal.oisc.gov.uk/s/adviser-finder).
