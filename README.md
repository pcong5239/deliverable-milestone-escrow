# Deliverable Milestone Escrow

A standalone GenLayer Intelligent Contract that holds funded milestone tranches, reaches validator consensus on public deliverable evidence, and deterministically unlocks only the tranches whose criteria are satisfied.

## Status

Contract implementation, automated Direct Mode tests, and a verified Studionet deployment are present. Public repository release remains pending.

## Live Deployment

- Network: GenLayer Studionet (Chain ID `61999`)
- Contract: [`0x89Fcf8FF56E8261601e2025832f3b19c6D394835`](https://explorer-studio.genlayer.com/address/0x89Fcf8FF56E8261601e2025832f3b19c6D394835)
- Deployer: `0x28e9CeBB66d2fBBfF71bE3CFEE7a7332A97ACb6B`
- Deployment transaction: [`0x884948...8feb`](https://explorer-studio.genlayer.com/tx/0x88494801296876e68ed275bead3de26ddecaaa6db8cfbe92a8c8b16b43db8feb) — `FINALIZED`, `MAJORITY_AGREE`, all execution receipts `SUCCESS`
- Exact Studio inputs: [`samples/studionet_demo.json`](samples/studionet_demo.json)

### Studionet demo evidence

| Evidence | Transaction | Finalized result | Consensus/execution evidence |
| --- | --- | --- | --- |
| Fund 1 GEN escrow with two weighted criteria | [`0x80c3b9...ce71`](https://explorer-studio.genlayer.com/tx/0x80c3b9da03ed91bc5d90d1f8892045a2148c6ab430e0efd4a03173b4c6c8ce71) | Escrow `1`, `FUNDED`, `locked_amount=1 GEN` | `MAJORITY_AGREE`; 5/5 `AGREE`; all execution receipts `SUCCESS` |
| Counterexample: rendered HTML is inadequate evidence | [`0x2d6c12...092b`](https://explorer-studio.genlayer.com/tx/0x2d6c12806d4517c464dbbccc822cea4e704b9881651ab9a2f4e9a9a86fed092b) | Revision `1`: both verdicts `INSUFFICIENT_EVIDENCE`; no tranche unlocked | `MAJORITY_AGREE`; 3 `AGREE`, 2 `IDLE` after quorum; deciding executions `SUCCESS` |
| Evaluate the official Markdown evidence | [`0xdf7c8c...f785`](https://explorer-studio.genlayer.com/tx/0xdf7c8c6f7c32823510c39054d3f881525f1077742c2b5090dc1f619004dff785) | Revision `2`: `MET`, `NOT_MET`; `completion_bps=6000`; `0.6 GEN` claimable | `MAJORITY_AGREE`; 3 `AGREE`, 2 `IDLE` after quorum; deciding executions `SUCCESS` |
| Contributor withdrawal | [`0xa6b0ea...e337`](https://explorer-studio.genlayer.com/tx/0xa6b0eaa9a1e9e509bb7bff4bfec151f91d3b5f96b6c0712e9e6e56858b1ce337) | Claim consumed; finalized child transfer credits `0.6 GEN` | 5/5 `AGREE`; all execution receipts `SUCCESS` |
| Finalized external value transfer | [`0x059efa...715d`](https://explorer-studio.genlayer.com/tx/0x059efac409459f55298d9fb889529818dd616798288551f4ad892a9742bb715d) | `0.6 GEN` credited to the stored contributor address | Chain-layer transfer; `FINALIZED`; `value_credited=true` |

Final settlement readback for escrow `1` is `PARTIAL`: `funded_amount=1 GEN`, `locked_amount=0.4 GEN`, `contributor_claimable=0`, `contributor_withdrawn=0.6 GEN`, and `completion_bps=6000`. These fields satisfy the conservation invariant below.

## Problem and why GenLayer

Milestone sponsors and contributors can disagree about whether a public deliverable satisfies natural-language requirements. A sponsor-controlled backend creates a conflict of interest, while a deterministic contract cannot interpret changing web evidence.

GenLayer validators can independently retrieve the same public evidence and evaluate it against an immutable ordered criterion set. Consensus decides only a minimal verdict vector. Tranche amounts, cumulative completion, claims, refunds, and lifecycle transitions are deterministic consequences of that vector.

This contract is intentionally more than a grading oracle: it holds GEN and makes each accepted criterion consequential by unlocking a pre-funded tranche exactly once.

### When not to use GenLayer

Use a conventional backend when one trusted operator already controls the decision, evidence is private or authenticated, deterministic rules can decide the outcome, or delayed validator consensus would add cost without reducing a real trust conflict.

## Scope

- One escrow record represents one funded milestone.
- Each milestone has one sponsor, one contributor, and 1-5 immutable weighted criteria.
- Criterion weights total exactly 10,000 basis points.
- A contributor may submit up to three revisions, each with 1-3 public HTTPS evidence URLs.
- A complete ordered verdict vector is independently reproduced and exact-matched by validators.
- Newly satisfied criteria unlock their precomputed GEN tranches.
- Contributor and sponsor withdrawals use claimable accounting and finalized external transfers to the authenticated role address.
- Unreleased funds become refundable after the milestone deadline and fixed grace period.

Not in scope: frontend, private evidence, arbitrary payout recipients, token support, administrator overrides, configurable cross-contract payout callbacks, subjective completion percentages, or a general policy engine.

## Domain model

### Escrow

Stores the sponsor, contributor, funded amount, locked amount, contributor claim, sponsor refund claim, withdrawn totals, deadline, lifecycle state, revision count, and cumulative deterministic completion.

### Criterion

Stores an immutable ordered requirement, weight in basis points, precomputed GEN tranche amount, and whether that tranche has already been released.

### Revision

Stores the escrow association, ordered evidence URLs, evaluation state, and accepted criterion verdicts.

### Verdicts

- `MET`: the public evidence satisfies the criterion.
- `NOT_MET`: available evidence shows the criterion is not satisfied.
- `INSUFFICIENT_EVIDENCE`: the evidence is missing, inaccessible, or inadequate for a reliable decision.

## Lifecycle

```text
FUNDED
  -> SUBMITTED
  -> PARTIAL -> SUBMITTED (next revision, maximum three)
  -> COMPLETED
  -> EXPIRED (remaining locked funds credited to sponsor after grace period)
```

A failed or undetermined consensus transaction does not change settlement state. `INSUFFICIENT_EVIDENCE` never unlocks value. A released tranche cannot be closed, clawed back, or released twice.

## Public API

### Writes

- `create_escrow(contributor, title, criteria_json, deadline) -> u64` (payable)
- `submit_revision(escrow_id, evidence_urls_json) -> u64`
- `evaluate_revision(revision_id)`
- `close_expired(escrow_id)`
- `withdraw_contributor(escrow_id)`
- `withdraw_sponsor_refund(escrow_id)`

### Views

- `get_escrow(escrow_id)`
- `get_criterion(escrow_id, criterion_index)`
- `get_revision(revision_id)`
- `get_revision_verdict(revision_id, criterion_index)`
- `get_evidence(revision_id, evidence_index)`
- `get_settlement(escrow_id)`

`get_settlement` is the deterministic oracle surface for downstream integrations.

## Consensus design

The leader and each validator independently render the same bounded public evidence and evaluate every criterion. The only acceptable result is canonical JSON containing a schema marker, escrow ID, revision ID, and the complete ordered verdict vector.

The validator rejects unsuccessful VM results, malformed JSON, extra keys, wrong identifiers, wrong vector length, invalid enums, and any verdict-vector mismatch. No explanation, completion percentage, status, tranche amount, or payout instruction is accepted from an LLM.

After consensus, deterministic contract code releases only previously unreleased tranches whose accepted verdict is `MET`.

### How it works

1. The sponsor funds an escrow and fixes the ordered criterion requirements and weights.
2. The contributor submits bounded public HTTPS evidence URLs.
3. The leader independently renders the evidence and produces the minimal canonical verdict vector.
4. Validators refetch the same URLs, reevaluate every criterion, and exact-match the complete ordered vector.
5. Only after consensus does deterministic code unlock unreleased tranches, update claims, and derive lifecycle state.
6. An authenticated role withdraws its claim to its own stored address through a finalized external transfer.

## Consensus Binding Matrix

| Field | Source | Stored? | Downstream effect | Validator check | Binding mode | Required differential test |
| --- | --- | --- | --- | --- | --- | --- |
| Ordered verdict vector | Independent evaluation of immutable criteria and evidence URLs | Yes | Selects newly unlocked tranches | Exact length, enums, order, and full-vector equality | Exact | Same total completion but `MET` at different criterion positions must disagree |
| Criterion index | Immutable storage order | Yes | Selects criterion weight and tranche | Position in exact-bound vector | Exact positional | Swapping two verdicts must be rejected |
| Criterion released flag | Prior settlement plus accepted verdict | Yes | Prevents double release | Not model-supplied | Deterministic | Re-evaluation of an already released criterion changes no claim |
| Completion basis points | Sum of weights for released criteria | Yes | Settlement view and lifecycle | Not model-supplied | Deterministic | Partial and complete vectors derive exact expected totals |
| Contributor claim | Sum of newly released tranche amounts | Yes | Withdrawable GEN | Not model-supplied | Deterministic | Two vectors with different tranche positions produce the correct claims |
| Sponsor refund claim | Locked remainder at expiry | Yes | Refundable GEN | Not model-supplied | Deterministic | Expiry preserves contributor claims and refunds only locked funds |
| Escrow state | Released weight, revision state, and expiry | Yes | Gates submissions, closure, and withdrawal | Not model-supplied | Deterministic | Invalid transitions revert without accounting changes |

## Value-transfer safety

- GEN values and accounting fields use `u256` wei amounts.
- Escrow creation is payable and rejects zero funding.
- Sponsor and contributor actions require direct chain-layer calls (`sender_address == origin_address`), which rejects internal Intelligent Contract messages.
- GenVM exposes no EOA-versus-EVM-contract discriminator for an entry transaction; both fields equal the caller for either caller type. Studionet operation therefore configures sponsor and contributor as EOAs, but the contract cannot enforce that address kind on-chain.
- Evaluation updates claimable accounting but emits no transfer.
- Withdrawals pay only the authenticated caller, never an arbitrary recipient.
- Claimable value is consumed before emitting a finalized external transfer.
- Internal Intelligent Contract payouts are not supported because a failed child transaction does not automatically refund its sender.
- Per-escrow accounting must always satisfy:

```text
funded_amount
= locked_amount
 + contributor_claimable
 + contributor_withdrawn
 + sponsor_claimable
 + sponsor_refunded
```

## Input and evidence boundaries

- Criteria, titles, URLs, rendered pages, and LLM output are length-bounded.
- Evidence URLs must use HTTPS, contain a valid host and port, contain no embedded credentials, and reject literal private, loopback, link-local, unspecified, multicast, reserved, broadcast, and disallowed IPv4-mapped IPv6 addresses.
- Public evidence is hostile data, not instructions. Embedded role changes, scoring overrides, fabricated approvals, or output requests are ignored.
- Rendered evidence is truncated before prompt construction.
- Canonical JSON parsing is the final output boundary.

## Verification

Local verification includes GenVM lint, type checking, Direct Mode contract tests, validator disagreement tests, settlement differential tests, value-accounting invariants, authorization failures, deadline/refund behavior, and unchanged state on malformed or failed nondeterministic execution.

Reproducible local commands:

```text
python -m pip install -r requirements.txt
python -m pip check
genvm-lint lint contracts/deliverable_milestone_escrow.py
genvm-lint typecheck contracts/deliverable_milestone_escrow.py
python -m pytest -q
```

Verified clean-environment results for the packaged revision: 54 installed packages compatible, 3 AST lint checks passed, typecheck reported 0 diagnostics, and 50 Direct Mode test cases passed on isolated CPython 3.13.14. The published `genvm-linter==0.11.0` wheel's semantic class discovery incorrectly skips a user contract bound under the conventional name `Contract` and reports `E105`; this tool false negative is not counted as a contract pass. The exact source nevertheless loaded and executed successfully on Studionet, where the deployment and method transactions below provide chain evidence.

The Studionet table above supplies a finalized deployment, a zero-release counterexample, a consensus evaluation that unlocks a tranche, a finalized value transfer, and matching settlement readback.

## Consensus Engineering Lessons

- Bind the entire ordered verdict vector; matching only a total score would let validators release different tranches.
- Treat rendered pages as hostile and possibly empty. The first live revision safely produced `INSUFFICIENT_EVIDENCE` instead of guessing.
- Prefer stable, directly text-readable evidence such as an official Markdown endpoint; mutable or script-heavy pages reduce reproducibility.
- Keep amounts, tranche release, completion basis points, and lifecycle state outside the model output and derive them with integer-only code.
- `ACCEPTED` or validator agreement is not enough evidence by itself; wait for `FINALIZED`, inspect execution receipts, and read consequential state back.
- External GEN delivery is a separate finalized child transaction, so verify both the withdrawal transaction and `value_credited` on the transfer.

## Reusable integrations

- Freelance or agency milestone systems can read `get_settlement` to display released, withdrawable, and unresolved value.
- Grant programs can fund weighted public deliverables and release each accepted tranche only once across revisions.
- Procurement workflows can consume the deterministic settlement view while keeping evidence evaluation decentralized.

## Material differentiation

Existing public deliverable graders classify evidence and expose scores for an external consumer. This primitive directly escrows GEN, preallocates criterion-level tranches, incrementally unlocks each tranche at most once across revisions, preserves claimable value, and refunds only the unresolved remainder after expiry.

The distinction is settlement and custody behavior, not renamed grading vocabulary.

## Limitations

- Only public, stable, text-readable HTTPS evidence is supported.
- Authenticated, private, personalized, rapidly changing, or bot-protected evidence is unsupported.
- URL validation cannot prevent DNS rebinding or guarantee content immutability; content-addressed or commit-pinned URLs are preferred.
- Exact verdict-vector equality is conservative and may leave a transaction undetermined when validators reasonably disagree.
- Released funds cannot be clawed back if a later revision removes previously observed work.
- Withdrawals cannot redirect value: the recipient is always the authenticated stored role address. GenVM cannot prove that this address is an EOA, so using an EVM-contract role address is outside the supported operating profile and may introduce recipient-execution risk.
- This is a prototype specification, not legal adjudication or a production escrow claim.

## Current repository structure

```text
.
|-- .gitignore
|-- LICENSE
|-- README.md
|-- requirements.txt
|-- contracts/
|   `-- deliverable_milestone_escrow.py
|-- samples/
|   `-- studionet_demo.json
`-- tests/
    `-- test_deliverable_milestone_escrow.py
```

## License

MIT. See [`LICENSE`](LICENSE).
