# Changelog

All notable changes to this repository are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are signed tags. Call-text packages delivered to the host are tagged `vX.Y-call-text`.

## [Unreleased]

### Added
- `workshops/W3-bsaq-2026-11-30.md` and `workshops/W4-pqc4b-2026-12-13.md` (draft v0): the single-workshop records of BSAQ 2026 (30 November 2026) and of the SSR 2026 PQC for Blockchains workshop (13 December 2026), each prepared outside the day under the Chatham House Rule, in the form of the BSAQ 2026 IKP record (draft of 3 December 2026). The conveners' own W4 record (`W4-ssr-2026-12-13.md`) is unchanged; `W4-pqc4b-2026-12-13.md` is a second, outside record of the same day. Agreements are candidates until the working group confirms them.
- `workshops/W3-W4-2026-11-30-12-13-bsaq-pqc4b-combined.md` (draft v0): a combined record of BSAQ 2026 (30 November 2026) and the SSR 2026 PQC for Blockchains workshop (13 December 2026), prepared outside the day from the BSAQ 2026 IKP record (draft of 3 December 2026), the PQC4B public programme, the overview slides and a speaker-labelled transcript of the room recording. Chatham House Rule throughout; agreements are candidates until the working group confirms them. The W4 record proper stays the conveners' to fill.
- `workshops/W4-ssr-2026-12-13.md`: a stub record for the SSR 2026 PQC for Blockchains workshop with the programme as published (as updated 13 December 2026: overview 09:05, Panel A 16:15–17:00 as *Expectations from Public and Standards* with its panellists, Panel B 17:15–18:00, close 18:10). `workshops/ROADMAP.md` gains a section on where the series stands against the September plan and a two-part timeline (what has been done; what remains to establish the competition, with proposed dates and owners), and the README status and calendar carry the workshop and the February 2027 call-text date from the workshop page. Resources: NIST IR 8547 marked final (27 October 2026).
- Resources: the PQC Audit Index (secondary, primaries linked) — FIPS 206 status with its primary, LMS sizes corrected, the on-ramp round-3 candidates named as out of scope by G1, M-19 checklist seeds (six sections plus per-scheme audit-focus items), the five published migration timelines for governance fit, and the ACVP / CAVP wording of the T1 correctness gate.
- `harness/`: the calibration harness as a dual-agent instance in the record — `upstream/` vendors the agentprivacy dual-agent harness default distribution at a pinned commit (`UPSTREAM.json`, sha256 per file; `scripts/sync-harness.sh` = harness-only sync, `--verify`), `instance/` is the pqc-calibration instance (config with the fixture draw as the Gap, `tools/measure.mjs`, ledgers, a stub round on record verified by `verify_run`); CI runs `scripts/ci/check-harness.sh`. Two upstream defects found on the first round (biased draw for large N; short expansion counter) are recorded and reported.
- `testbed/tracks/` (proposed): the calibration-track contract, the T1 `verify-single` draft (manifest, rules, runner spec, fixtures README), and the submission-note template; result schema gains `manifest.runner`, `manifest.draw`, `track`, `scalar`; the register gains proposed directions; the COI policy gains the measurement-seat and attribution clause; HARNESS §5 gains the promotion rule and the draw; CI validates track manifests.
- `docs/AUTORESEARCH.md` and `decisions/0001-open-benchmark-model.md` (proposed): the open-benchmark model for the testbed's calibration tracks and the boundary with the prize evaluation.
- Resources: the PRX Quantum paper the GDC26 scene-setting was built on (DOI, arXiv, ePrint), the scene-setting deck as hosted on the BGIN website, the Discourse launch / workshop / nominations topics, the roadmap and CoDecFin threads, CoDecFin 2027 as an event; the Block 14 meeting report noted for the resources list.
- Metric open question 6 carries the on-spend / at-rest / on-setup taxonomy with its source; S-05 and C-05 carry the September 2026 evidence (state-reuse key recovery; lattice zkVM and client-side proving).
- `outreach/`: launch drafts and the record of what was posted on 2026-09-11.
- `docs/CONFIDENTIALITY.md`: the public rule for what is held and how it is released.

### Changed
- 2026-09-13: `main` ruleset — required approving reviews 1 → 0, code-owner review and last-push approval off while a single convener is seated; PR-only, signatures, DCO, linear history and the three checks unchanged; squash merges disallowed in the ruleset and the repository settings. Restore the approval posture when the second convener is seated.
- 2026-09-13: the first four merges (#4–#7) were made with GitHub's squash button and produced commits signed by GitHub's key, authored under the account display name, three without a sign-off — which the repository's own history check rejects. `main` was rebuilt the same hour from the pull requests' signed heads (16 commits, identical tree, `verify-history` clean) by a one-time force-push under a temporarily lifted no-force-push rule, restored immediately after. Merges are fast-forward pushes of the signed head from now on (`CONTRIBUTING.md`).
- README status names the open public channel and the hub; the calendar carries the Block 15 venue and sessions and CoDecFin 2027.
- The Trust over IP framing is dropped from README, DCO, the security model, the rulesets note and dependabot; the controls stand on their own.
- Public channel named precisely: the *Post-Quantum Crypto Agility Competition* category on the BGIN Discourse (README, GOVERNANCE §7, CONTRIBUTING, SUPPORT, resources); the IKP working-group link in SUPPORT corrected.

### Notes
- 2026-09-05: repository created under `mitchuski/pqc-agility-competition` with the full hardening, then transferred the same day into `bgin-global` (history, signatures, rulesets, and settings carried over; teams `pqc-conveners`, `pqc-maintainers`, `pqc-evaluation`, `pqc-testbed` created).

### Added
- Repository charter: README, governance (evaluation committee phases, composition, decision process), empty roster, core outcomes O1–O6, contributing guide.
- Evaluation drafts: metric register M-01…M-22, rubric skeleton with gates G1–G4, conflict-of-interest policy.
- Testbed drafts: BSafe.network-concept node model, signature scheme register (S/B/C rows), reference harness spec, JSON result schema.
- Workshop roadmap W1–W6 (Sep 2026 → Feb 2027) and record template; ADR-style decision records.
- Resources with provenance: METI/NEDO community briefing (July 2026) and digest, Discourse threads, GDC26 meeting report links.
- Integrity layer: DCO, signed-commit requirement, client hooks, provenance CI, rulesets for main / all branches / tags, signing and security-model documentation, bootstrap script.
- Community files: licenses (Apache-2.0 code, CC BY 4.0 documents), code of conduct, support, maintainers, citation metadata, OpenSSF Scorecard workflow.
