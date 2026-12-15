# Postfiatd LedgerStateFix repair safety assessment

Pinned upstream: postfiatorg/postfiatd `0085a1ff885d6a446369cf73a4430f75af22be55`. All file:line citations are at this commit, verified in a local checkout of the pinned commit.

Labels: [source-derived] = read directly from pinned source; [modelled] = deterministic harness model of that source, not a live node run; [unsupported] = not established by this pack.

## Source inventory [source-derived]
- `src/xrpld/app/tx/detail/LedgerStateFix.cpp#L30-L45` preflight: the only accepted FixType is nfTokenPageLink, which requires sfOwner (temINVALID if absent); any other type returns tefINVALID_LEDGER_FIX_TYPE.
- `LedgerStateFix.cpp#L47-L53` calculateBaseFee: fee is one owner reserve, like AccountDelete (calculateOwnerReserveFee).
- `LedgerStateFix.cpp#L55-L71` preclaim: owner account must exist, else tecOBJECT_NOT_FOUND; no check that the submitter equals the owner.
- `LedgerStateFix.cpp#L73-L87` doApply: calls nft::repairNFTokenDirectoryLinks; if nothing was repaired, tecFAILED_PROCESSING.
- Repair routine `src/xrpld/app/tx/detail/NFTokenUtils.cpp#L716-L834` repairNFTokenDirectoryLinks: single page must have no prev/next links; first page no previous link; walks pages fixing link fields, returns didRepair. It touches link fields only.
- No checkExtraFeatures override in LedgerStateFix.cpp [source-derived]: amendment gating, if any, is at transaction-type registration, not in this file [unsupported here].

## Harness cases [modelled]
Deterministic model in `harness/fix.py`, unedited output in `evidence/harness.log`, fresh-clone transcript in `evidence/transcript.txt`. 17 cases:
fix-single-page-stale-links, repeat-fix-idempotent, fix-multi-page-broken, healthy-multi-page-noop, no-pages-noop, malformed-fix-type, missing-owner-field, missing-owner-account, third-party-submits-fix, fee-below-owner-reserve, amendment-gating-modelled, pseudo-account-owner-modelled, account-deletion-interaction-modelled, resource-exhaustion-1000-pages, repair-preserves-token-entries-modelled, shrunk-manifest, manifest-tamper (full SHA-256 digests printed).

## Findings
1. **MEDIUM** [source-derived] Anyone can submit a fix for any owner (preclaim checks owner existence only, LedgerStateFix.cpp#L55-L71) — by design a permissionless repair, but the submitter pays an owner-reserve fee (L47-L53), so griefing is priced, and a no-op costs the fee and fails tecFAILED_PROCESSING. Remediation: none required; clients should pre-check link state before paying.
2. **MEDIUM** [modelled] Idempotency is enforced by failure, not success: repeat-fix-idempotent and healthy-multi-page-noop return tecFAILED_PROCESSING. Remediation: treat tecFAILED_PROCESSING as "already healthy" in tooling.
3. **LOW** [source-derived] Scope is narrow: exactly one FixType at this commit; unknown types are tefINVALID_LEDGER_FIX_TYPE in preflight, never reaching apply. Remediation: none.
4. **LOW** [modelled] Repair walks all NFToken pages for the owner; resource-exhaustion-1000-pages models linear work bounded by the owner's page count, paid for by the reserve-sized fee. Remediation: monitor very large directories.
5. **INFO** [unsupported] Live amendment status, pseudo-account owners with NFToken pages, and deleted-owner page remnants are not measured on a live network here.

## Claim-to-evidence index
- Fix types/permission: [source-derived] LedgerStateFix.cpp#L30-L45, L55-L71; cases malformed-fix-type, missing-owner-field, missing-owner-account, third-party-submits-fix.
- Fee: [source-derived] LedgerStateFix.cpp#L47-L53; case fee-below-owner-reserve.
- Repair/idempotency: [source-derived] LedgerStateFix.cpp#L73-L87, NFTokenUtils.cpp#L716-L834; cases fix-single-page-stale-links, fix-multi-page-broken, repeat-fix-idempotent, healthy-multi-page-noop, no-pages-noop, repair-preserves-token-entries-modelled.
- Amendments: [modelled] case amendment-gating-modelled; [unsupported] live activation.
- Pseudo-account/account deletion: [modelled] cases pseudo-account-owner-modelled, account-deletion-interaction-modelled.
- Resource exhaustion: [modelled] case resource-exhaustion-1000-pages.
- Manifest guards: [modelled] cases shrunk-manifest, manifest-tamper, full digests in evidence/harness.log.

## Reproduction
`git clone <repo> && cd <repo> && sha256sum -c evidence/SHA256SUMS && bash run_all.sh; echo exit=$?` — see `evidence/transcript.txt`. CI verifies the committed manifest before regeneration. Exit 0, `harness=PASS`.
