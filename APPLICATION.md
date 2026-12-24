# Starknet Seed Grant — application points (draft, not submitted)

- **Project:** cairo-audit-checker — dependency-free static security checker
  for Cairo/Starknet contracts (6 rules: missing owner check, unauthenticated
  upgrade, unchecked arithmetic, storage naming conflicts, missing events,
  unvalidated external entrypoints), JSON/text reports, CI-ready exit codes.
- **MVP evidence:** public MIT repo (to be pushed by parent) with a compilable
  example contract (`GuardedVault`: access control + upgradeable) that passes
  its own checker; vulnerable/fixed fixture pairs per rule; `scarb build`,
  `scarb test`, and the Python test suite all green; GitHub Actions CI.
- **Ask:** USD 20,000 equivalent in STRK (program max USD 25,000 in STRK,
  non-dilutive; confirm any lockup at agreement stage).
- **3-month plan:**
  - Month 1: rule pack v1 hardening (components, embed-v0 impls, maps),
    false-positive corpus from public Starknet contracts, CI polish.
  - Month 2: SARIF output, config/rule selection, documentation, examples.
  - Month 3: public release + packaging, builder feedback round, fixes,
    maintenance release; progress update as a blog post (no video).
- **Budget sketch:** solo developer time across 3 months (majority),
  CI/hosting and documentation costs (minority). No token, no revenue claim.
- **Honest status:** solo independent developer based in China; no users, no
  revenue, no company; AI assistance used in development and disclosed in the
  README. KYC understood to occur after approval, before disbursement.
- **Before submitting (parent checklist):** push repo public under
  steady-auditor-93 and verify CI green; create one genuine community trace
  (Starknet forum/Discord text post asking for feedback, or a real PR/issue
  on a Starknet open-source repo) and save the link; open the Airtable form
  and stop if company/phone/video/fee/pre-award-KYC is required.
