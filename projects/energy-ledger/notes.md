# Notes — energy-ledger

## 2026-11-08
Site v1 built (`~/dev/energy-ledger`): ledger-book design, three pages
(concept / LENR pilot / method), real pilot numbers, honest validation status.
Born from the 9-domain home-researcher leverage scan: every domain
independently flagged the same missing artifact — a neutral claims-vs-reality
ledger. LENR pilot is the prototype.

## 2026-11-09
Reassessed: two products, not one site — a research data release (dataset +
methods + error rates) and a separate educational site. Institute framing,
naming and the other seven domain ledgers are parked. The existing site is a
design prototype and its numbers are now stale.

Research release progress (`~/dev/coldfusion`):
- Mechanical quote check added: ~95% of quotes sit exactly on the cited page.
- Revised extraction prompt (ext-v2) run: 99 papers, 193 experiment records.
  One 132-page report excluded.
- Second-model check: absence encoding fixed; record-count consistency not
  improved (8 of 20 papers differ); result class agrees 75%.
- `release/v0.1/` drafted (three CSV tables, data dictionary, README). Not published.
- Review tool built: `npm run review:serve` → 250-row sample, 0 reviewed.
- Pilot spend about $39–41 of the $50 budget.

### 2026-11-09 evening — validation closed out without a person
- Model review of the 250-row sample by a different model (Fable 5.2, five
  passes + adjudication): 228 supported, 7 true to the paper but in the wrong
  field, 1 not stated, 14 undecided. 96.6% supported among decided rows
  (93.5–98.3%); floor 91.2%.
- Recall probe: 8 random papers re-read; 8 of 430 "absent" fields arguably
  stated (all judgment calls); 2 experiments with no record.
- The 5 zero-experiment papers: 3 correctly empty, 2 borderline.
- Human part cut from 250 rows to a blind 42-row spot check. 0 done.
- `release/v0.1/` now carries `validation/` and states plainly that no person
  has checked a value. Still unpublished; licence and outreach are open.
- Prototype site figures brought up to the current run.
- No API spend in this step (reviewers ran in the Claude session); pilot
  spend unchanged at about $39–41 of $50.
