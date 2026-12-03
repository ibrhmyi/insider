# Contributing, Corrections, and Takedown Policy

The **PMIT Dataset** welcomes new documented cases, factual corrections, right-of-reply submissions, and removal requests.

Please use the GitHub issue templates in [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/):
- **Submit a case:** Provide a public source URL that alleges, charges, sanctions, or analyses suspected informed trading on a prediction market, naming a specific account, wallet, cluster, or market (`dataset/PROTOCOL.md` §4 & `dataset/v2/PROTOCOL_v2.md`). Cases are never added solely because a detector flagged them.
- **Correct a row:** Provide the row identifier (`claim_id`, `case_id`, `wallet`, or `condition_id`) and primary evidence. Claims are never edited in place; corrections are appended as new claims or `contradictions` rows.
- **Request removal / right of reply:** Provide the row identifier and reason (e.g., retracted sole source or personal-identification concern). See [`dataset/release/docs/DATA_PROTECTION.md`](dataset/release/docs/DATA_PROTECTION.md) and [`dataset/release_prep/TAKEDOWN_POLICY.md`](dataset/release_prep/TAKEDOWN_POLICY.md).

## Response Standards
- Acknowledgement within **7 days**; resolution within **30 days**.
- Credible identity/privacy concerns are handled first and rows may be suppressed pending review.
- Every rule or data change is pre-registered as a dated amendment in [`dataset/PROTOCOL.md`](dataset/PROTOCOL.md) and logged in [`dataset/release/docs/CHANGELOG.md`](dataset/release/docs/CHANGELOG.md).
- Post-freeze case additions follow [`dataset/tools/intake/README.md`](dataset/tools/intake/README.md).

## Private Contact
For private removal, privacy, or right-of-reply requests: `dribrahimhk@gmail.com`.
