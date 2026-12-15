# Commerce Ops Agent Skills — free commerce-journey QA, fr-CA audit + payout check

Free Agent Skills (`SKILL.md`) for three commerce-operations jobs that quietly
cost money when done by eye:

1. **Commerce Journey QA Lite** — first-pass audit of a localized
   ecommerce/SaaS journey (pricing, account, checkout, confirmation email,
   cancellation/refund, password recovery, support) in any locale pair.
   Flags broken placeholders/ICU structure, changed amounts or currency
   identity, flipped conditions, register mixing, terminology drift, totals
   that do not reconcile, and source language left in high-trust paths.
   Severity-ranked findings with quoted text. The Québec French skill below
   is the locale-specific companion, not a duplicate: use it when the target
   is fr-CA and you need Québec register, calque, and formatting rules.
2. **Québec French Commerce Audit Lite** — first-pass audit of
   English-to-Québec-French (fr-CA / French Canadian) commerce copy for
   Shopify/WooCommerce stores, SaaS teams, and agencies selling to Québec.
   Catches tu/vous register mixing, calques such as « méthode de paiement »
   and « ordre » for a purchase, broken placeholders (including ICU
   MessageFormat structure), US formatting inside French copy (`$9.99`
   instead of `9,99 $`), currency-identity flips (`US$29` must stay
   `29 $ US`, never a bare `29 $`), and English left in checkout, account,
   confirmation, email, cancellation, password-recovery, or support paths
   after the homepage has been translated. Severity-ranked findings
   (blocker / major / minor), invariant checks, Québec formatting rules,
   and 10 locked FR-CA commerce terms with an avoid-list.
3. **Payout Bridge Check Lite** — quick check whether a Stripe, PayPal,
   Square, or Shopify Payments payout equals the sum of its charges minus
   fees, refunds, and disputes, to the cent, and why the bank deposit is
   not revenue. For SMB owners and bookkeepers doing a month-end sanity
   check before a full payout-to-ledger reconciliation. Totals only.

Keywords: agent skills, Claude Code, Codex, Cursor, fr-CA, Québec French,
French Canadian localization, i18n, l10n, ecommerce localization QA,
checkout translation, Bill 96-aware flagging, Stripe payout reconciliation,
PayPal payout, bookkeeping, month-end close, payment processor fees.

## Install

Install one skill (recommended — install only what you need):

```bash
npx skills add simpleanswers99-tech/commerce-ops-agent-skills --skill commerce-journey-qa-lite
npx skills add simpleanswers99-tech/commerce-ops-agent-skills --skill quebec-french-commerce-audit-lite
npx skills add simpleanswers99-tech/commerce-ops-agent-skills --skill payout-bridge-check-lite
```

Or with GitHub CLI:

```bash
gh skill install simpleanswers99-tech/commerce-ops-agent-skills commerce-journey-qa-lite
gh skill install simpleanswers99-tech/commerce-ops-agent-skills quebec-french-commerce-audit-lite
gh skill install simpleanswers99-tech/commerce-ops-agent-skills payout-bridge-check-lite
```

Or copy the skill folder (`skills/<name>/`) into your agent's skills
directory (e.g. `.claude/skills/<name>/`). Read the `SKILL.md` before
installing, as with any third-party skill.

## Examples

**fr-CA audit.** Input:
`Checkout — Payment method: $29.00. Tu peux annuler ton plan en tout temps.`
Findings the skill is built to return include: « méthode de paiement » →
« mode de paiement »; `$29.00` → `29,00 $` (and flag if the price is
actually USD); `tu` register mixed into a `vous` checkout; « plan » →
« forfait »; English left in a high-trust checkout step = major finding.

**Payout check.** Input: a payout of 970.00 composed of charges, a refund,
and fees. The skill totals gross, fees, and net separately, reports
`sum(net) + documented payout-level adjustments − payout` to the cent
(reserve retained/released, prior negative balance, payout-level fees),
names likely causes of any difference as
hypotheses to check (not conclusions), and states the booking warning:
the deposit is not new revenue, fees are an expense, and gross charged
is not automatically revenue (it may include sales tax, shipping, or
tips) — counting both the original charges and the deposit
double-counts.

## Full versions

These lite skills are first passes. They do not include:

- the eight-stage surface matrix, locked-glossary method and template,
  localize + QA workflow, journey invariants (input acceptance, locale
  persistence, search/sort, displayed vs charged state, locale-vs-market,
  payment-failure charge state, principal/role separation, message-scope separation, exit-state separation, promise-version separation, review-evidence separation, evidence-basis separation, remedy separation), or the flagship Québec French pack (54-term locked
  glossary CSV, register/formatting rules, surface-by-surface examples) in
  the paid **Commerce Journey QA — Checkout to Support, Any Locale** skill; or
- ledger matching, duplicate/ambiguous-match detection, or the 11-code
  exception taxonomy (exact-decimal computation rules; duplicates and
  ambiguous matches flagged, never forced)
  in the paid **Payout Proof — Processor Payout Reconciliation** skill.
Example of the paid journey-invariant audit (synthetic input, not a client
result): a Québec storefront in fluent French whose checkout rejects the
accented name « Marie-Ève », promises « retours sous 30 jours » without
saying from order, shipment, or delivery, and bills under a card-statement
descriptor matching nothing on the storefront — blocker (valid input
rejected), major (return window with no anchor), major (merchant identity
breaks between storefront, receipt, and statement). The lite skills above
do not check these journey invariants; the paid skill does.

Availability: the paid full versions are not yet listed for sale, so
there is no purchase link yet; searching the exact titles above will
not find a listing from this seller until this section is updated with
the live URL(s).

<!-- When a paid listing goes live, replace the Availability paragraph
     above with its URL(s). Do not link a listing that does not exist
     yet, and do not leave the not-yet-listed wording up after launch. -->

## Disclosure and limits

Disclosure: these skills were produced with AI assistance. The account
holder is responsible for the repository and support. No human line-edit,
native-speaker review, OTTIAQ certification, human bookkeeping review,
legal advice, accounting or tax advice, audit, or Québec language-law
compliance guarantee is claimed. Do not use them as the sole process for
legal, contractual, medical, safety-critical, official, or accounting
decisions. If you require human-only or certified translation, hire a
certified translator; for accounting, consult a qualified professional.

## Licence

MIT — use, adapt, and redistribute these lite skills freely, including
commercially, with attribution (see `LICENSE`). The paid full skills are
separate works and are not covered by this licence.
