---
NEP: 671
Title: Sealed Transferable Token
Authors: Success Aje (@successaje)
Status: Draft
Type: Contract
Requires: 171, 177, 181, 297
Version: 1.0.0
Created: 2026-12-09
LastUpdated: 2026-12-18
---

## Summary

A sealed transferable token is an NEP-171 token that controls assets through a signer, such as NEAR
Chain Signatures, under one rule: **it can change hands only while it is sealed, and it can request
signatures only once it is opened.** Opening is one-way. While a token is sealed, the contract has
never asked for a signature for it, and it counts every request it ever makes. So a receiver who
reads `sealed` and `0` from one view call knows that no earlier holder can have a signature that
moves what the token controls: none exists, and none can be asked for until the receiver opens it.

This NEP standardizes the rule, the one view a receiver needs, the events that record a token's life,
and the check a receiver runs before accepting one. It is written from a contract that is deployed
and locked on both networks, and the reference implementation conforms as deployed.

## Client Impact

- [ ] New or changed VM host functions
- [ ] Transaction, action, receipt, account ID, or key/signature format changes
- [ ] Public JSON-RPC endpoints, schemas, or error variants
- [x] SDK (`near-sdk-rs`), client (`near-kit`, `near-api-js`, `py-near`), wallet, or indexer changes
- [ ] None (protocol-internal or documentation only)

A contract standard: nothing changes in the protocol, the RPC or any SDK. Wallets, marketplaces and
indexers that want to show whether a token is safe to accept read one view and three events; those
that don't still show and transfer it as an NEP-171 token.

## Motivation

A key can be copied. Anyone who passes on a wallet, a seed phrase or a pre-funded account could have
kept a copy, or a signed transaction waiting to be broadcast, and the receiver can't tell. So assets
on Bitcoin, Ethereum or Solana change hands today by moving them, a transaction and a fee on every
chain and the receiver's address first, or by trusting whoever hands them over.

Chain Signatures lets a NEAR contract control addresses on other chains, so control can belong to a
token instead of a key: whoever holds the token can have the contract sign. That alone doesn't
protect a receiver, because an earlier holder could have had a withdrawal signed and kept it. The
seal closes that gap. Signing and transferring exclude each other, and the count of signature
requests is part of the token's state, so "sealed, 0 signatures" is a fact anyone can read without
trusting the sender.

What it enables, once wallets, marketplaces and settlement contracts can rely on one shape:

- **Hand over native assets as one NEAR transaction.** A sealed token holding Bitcoin, ETH and SOL
  changes hands in one `nft_transfer`, whatever it holds, with nothing moving on the other chains.
- **Settle them atomically.** A sealed token can be deposited in NEAR Intents and swapped for a
  fungible token in one `execute_intents`; the receiver checks the seal before paying.
- **Escrow, lending, scheduled hand-over and prizes** built as ordinary NFT-holding contracts, which
  can't open a token they hold and so can't drain it.
- **Show the seal anywhere.** A wallet that reads one view can say "sealed, 0 signatures" for any
  conforming contract, with no integration per project.

NEP-171 alone can't express this: it says who holds a token, not whether a previous holder can still
act on what the token controls.

## Specification

The key words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119.

### Terms

- **Token:** an NEP-171 token. The reference implementation calls it a vault (unrelated to
  [NEP-621](https://github.com/near/NEPs/blob/master/neps/nep-0621.md)'s share vaults).
- **Holder:** the token's `owner_id` under NEP-171.
- **Signer:** the service the contract asks for signatures. On NEAR, the Chain Signatures MPC
  contract (`v1.signer` on mainnet, `v1.signer-prod.testnet` on testnet), method `sign`.
- **Signature request:** a call from the contract to the signer for a payload that moves assets the
  token controls.

### States

```
          mint                  break_seal (holder, 1 yoctoNEAR)
   ──────────────►  Sealed  ──────────────────────────────────────►  Opened { at_ns, by }
                    │    ▲                                                │
     transfers: yes │    │                                                │ transfers: never
     signatures: no └────┘                                                │ signatures: holder only
                                                                          ▼  (terminal)
```

A token is `Sealed` from the moment it is minted. `Opened` is terminal: no call leaves it.

### Rules

A conforming contract MUST keep all of these, on every code path:

1. **One-way seal.** `state` only ever changes from `Sealed` to `Opened`.
2. **Transfers need the seal.** Every change of holder observes `state == Sealed`: `nft_transfer`,
   `nft_transfer_call`, and the return of a token in `nft_resolve_transfer`. If the receiver opened
   the token during `nft_on_transfer`, the token stays with the receiver, even if it asked to send
   it back (see Backwards Compatibility).
3. **Signatures need the holder and an open token.** Every signature request is made by a method
   that observed `state == Opened` and `predecessor == holder`.
4. **The count is honest.** `signatures_requested` is 0 whenever `state == Sealed`, and goes up by
   exactly the number of signature requests the contract makes.
5. **No approvals.** The contract MUST NOT implement NEP-178, and MUST refuse a transfer that carries
   an `approval_id`. An approved account could move the token without the holder.
6. **Paths belong to the contract.** Signing paths are built by the contract from the token ID and a
   fixed chain tag, are unique per token and chain, and never come from caller input.
7. **Payloads belong to the contract.** The contract builds every payload it asks to have signed from
   typed parameters. It MUST NOT ask for a signature over bytes a caller supplies.
8. **No one above the rules.** No owner, admin, pause, upgrade or raw-sign method.

Rule 8 is only worth something if nobody can replace the code. A conforming deployment MUST have no
access keys on the contract account, and SHOULD publish a reproducible build whose code hash matches
the deployed code (NEP-330).

### Interface

**Standards.** NEP-171 (core), NEP-177 (metadata), NEP-181 (enumeration) and NEP-297 (events) MUST be
implemented; NEP-330 (source metadata) SHOULD be.

**Opening.**

```ts
// Opens the token, forever. Caller: the holder. Deposit: exactly 1 yoctoNEAR, so a function-call
// access key can't do it silently. Requests no signature itself.
// Fails: ERR_NOT_OWNER, ERR_ALREADY_OPENED.
function break_seal(token_id: string): void;
```

**Withdrawals** are implementation-specific, as long as they keep rules 3, 4, 6 and 7. The reference
implementation has `withdraw_btc`, `withdraw_evm` and `withdraw_sol`; each fails with
`ERR_VAULT_SEALED` on a sealed token and `ERR_NOT_OWNER` for anyone but the holder. A client SHOULD
send `break_seal` and the first withdrawal as two actions of one transaction to the contract, so
that if the withdrawal is invalid the whole transaction fails and the seal stays intact.

**The view.** One call returns both facts a receiver needs, read from the same block:

```ts
function vault(token_id: string): SealedTokenView | null;

interface SealedTokenView {
  token_id: string;
  owner_id: string;                 // the holder, as nft_token reports it
  state:
    | { kind: "sealed" }
    | { kind: "opened"; at_ns: string; by: string };   // U64 as a string; who opened it
  signatures_requested: number;     // u32; 0 while sealed (rule 4)
  // Implementation-specific fields MAY follow.
}
```

`null` means there is no such token. The method's name is an open question (see Unresolved Issues).

**Metadata hints.** These are for wallets, not for the check:

- NEP-177 `extra` SHOULD be the JSON string `{"state":"sealed"}`, rewritten to `{"state":"opened"}`
  by `break_seal`.
- NEP-177 `media` SHOULD be an image of the current state, so a wallet that shows the token's picture
  shows its seal.

### Events

Every log is an NEP-297 `EVENT_JSON:` line whose `data` is an array of one object.

**Changes of holder** use NEP-171's events (`"standard": "nep171", "version": "1.0.0"`): `nft_mint` at
creation, and `nft_transfer` on every change of holder, including a token returned in
`nft_resolve_transfer`.

**The seal and signatures** use the events below. The reference implementation emits them under
`"standard": "bearer", "version": "3.0.0"` (see Unresolved Issues):

| Event | `data[0]` | When |
|---|---|---|
| `vault_created` | `token_id`, `owner_id` | With `nft_mint`. The token is sealed; sealing *is* minting, so there's no separate seal event |
| `vault_opened` | `token_id`, `by`, `at_ns` | `break_seal` |
| `withdrawal_requested` | `token_id`, `index`, `chain`, and `payload_hash` (one) or `payload_hashes` (Bitcoin: one per input) | Each request; `signatures_requested` went up by the number of hashes |
| `withdrawal_signed` | `token_id`, `index` | The signer answered and every signature was verified against the token's key |
| `withdrawal_failed` | `token_id`, `index`, `error` | The signer failed or answered for the wrong key; the token stays opened and can retry |

For example, from `break_seal` on token 6:

```
EVENT_JSON:{"standard":"bearer","version":"3.0.0","event":"vault_opened","data":[{"token_id":"6","by":"bob.testnet","at_ns":"1796428800000000000"}]}
```

An indexer can follow a token's whole life from these: minted sealed, passed on (`nft_transfer`),
opened once (`vault_opened`), then signed for (`withdrawal_*`). An `nft_transfer` after
`vault_opened` for the same token would break rule 2; on a conforming contract there is none.

### The receiver's check

Before accepting a token, read at one block (`finality: "final"`, or a pinned `block_id`):

1. **The contract can't change.** `view_access_key_list` on the contract account is empty, and its
   `code_hash` (`view_account`) equals the published reproducible build.
2. **The token is a clean seal.** The view returns `state.kind == "sealed"` and
   `signatures_requested == 0`.
3. **It's the token you expect, from whom you expect.** `owner_id` is the sender before, and you
   after, once the transaction that moved it has finished. During an `nft_transfer_call`, the
   receiver shows as `owner_id` for a block or two even if the token is then sent back. So before
   paying on the strength of step 3, confirm the transfer's transaction has executed in full (every
   receipt, `nft_resolve_transfer` included), or ask the sender to use plain `nft_transfer`, which
   has no return path.

If all three hold, no one who held the token before can sign for what it controls.

**What the check doesn't tell you:**

- **What's inside.** Balances live on other chains and are read from their public data; the contract
  doesn't state them. While a token is sealed they can only grow, since nothing can be signed out.
- **Whether you'll be paid.** A seal proves what you receive, not that a counterparty pays for it.
  Escrow and atomic settlement (NEAR Intents) are separate contracts.
- **Who else can act as the holder.** If the holding account's key is shared, for example an implicit
  account whose key travels as a link, whoever has the key can take the token first.
- **The assets' history.** The seal proves no pre-signed withdrawal exists, not that the coins have
  no past.

## Reference Implementation

- **Contract:** [`contracts/bearer`](https://github.com/successaje/bearer/tree/main/contracts/bearer)
  in [successaje/bearer](https://github.com/successaje/bearer), at commit `71f194e`. CI fails if the
  source ever differs from that commit.
- **Deployed and locked, the same bytes on both networks:** `bearer.testnet` and `bearervault.near`,
  each with no access keys, code hash `PEsHBVDKpZ3fdpmfsJekrt52amLARnwRLWNXLQDVq1S`, from cargo-near
  0.22.0's reproducible build. `bearervault.near` was locked before its first token existed.
- **On mainnet:** a token holding ETH on Base was handed from one account to another while sealed,
  then opened and withdrawn through the MPC signer; a second token was sold for USDC through
  `intents.near` in one `execute_intents` and withdrawn by the buyer, still sealed with 0 signatures.
  The amounts were small and every account on both sides was the author's: it proves the mechanism,
  not a market ([mainnet](https://github.com/successaje/bearer/blob/main/docs/features/mainnet.md),
  [Intents](https://github.com/successaje/bearer/blob/main/docs/features/intents.md)).
- **Tests per rule:**
  - rule 1 is fuzzed together with rules 2 to 4: 2,000 random call sequences on every push, and 9 of
    9 deliberately planted bugs caught
    ([FUZZING.md](https://github.com/successaje/bearer/blob/main/docs/FUZZING.md));
  - rules 2 to 8 each have tests named in the
    [threat model](https://github.com/successaje/bearer/blob/main/docs/THREAT_MODEL.md), as sandbox
    tests against the locked wasm and unit tests for path uniqueness and payload building;
  - rule 8 has a test that the wasm exports exactly the expected methods.
- **Clients:** [`@bearervault/sdk`](https://github.com/successaje/bearer/tree/main/packages/sdk) on npm (`checkSeal` runs
  the receiver's check, on testnet or mainnet), an MCP server for agents
  (on npm as [`@bearervault/mcp`](https://github.com/successaje/bearer/tree/main/packages/mcp)), and a public JSON check
  and badge (`https://bearervault.xyz/api/seal/<id>`, testnet).
- **Contracts that hold tokens:** a market's escrow, a lending contract, a scheduled hand-over and a
  dead man's switch in the same repository, and a challenge contract that pays a token as a prize in
  [Bakeoff](https://github.com/successaje/bakeoff), by the same author. Each needs nothing beyond
  NEP-171's receiver interface, and none can open a token it holds, so none can drain it.

## Security & Backwards Compatibility

### Security

The rules leave three things to trust:

- **The signer.** The MPC network, where a threshold of operators must agree, signs only what the
  contract asks for. A signer that signed without being asked would bypass every rule. The
  reference implementation verifies each returned signature against the token's derived key before
  storing it.
- **The contract account.** If it had a key, the code could be replaced. Rule 8's deployment
  requirement and the receiver's first check cover this.
- **The holding account.** A token held by a contract is only as safe as that contract. A check
  SHOULD flag a holding contract that has access keys.

Threats the rules rule out, each tested in the reference implementation: an earlier holder
withdrawing; any path moving an opened token, including a receiver that opens it during
`nft_on_transfer`; a signature kept from a sealed token; a race between opening and transferring;
selling a token while a payout is being signed; and signing arbitrary bytes.

Other considerations:

- **Double spend after a retry.** Two signatures can exist for one payment if a withdrawal is
  requested again after a timeout. Both pay the same holder and spend the same coins or nonce, so at
  most one confirms.
- **Signer liveness.** If the signer is down, transfers still work, since they never touch it, and
  withdrawals wait: a request made meanwhile ends as failed and can be made again. `break_seal`
  still succeeds, so a holder who opens a token during an outage holds an opened token that can
  neither change hands nor withdraw until the signer returns. Clients SHOULD check that the signer
  answers before opening.
- **Public addresses.** A token's addresses on other chains are derived from the signer's public key
  and the token's path, so anyone can compute them. The seal proves that no signature was requested,
  not that the addresses are secret.
- **The `nft_transfer_call` window.** Covered in step 3 of the receiver's check.

### Limits

- No approvals, so marketplaces built on NEP-178 can't list sealed tokens without an escrow contract.
- Every transfer is public on NEAR.
- Withdrawals depend on the signer being available.
- Locked contracts can't be patched: a fix ships as a new contract and a new version.

### Backwards compatibility

The token is an NEP-171 token: wallets and indexers that read NEP-171, NEP-177 and NEP-181 show and
transfer it as they do any other. Two differences:

- **`nft_resolve_transfer` doesn't return an opened token.** NEP-171 says a token MUST be returned to
  its owner when the receiver asks, and the transfer MUST be reverted if the chain fails. Under rule
  2, if the receiver opened the token during `nft_on_transfer`, it keeps it. Returning an opened token
  would be a change of holder for a token that may already have signed, which is exactly what this
  standard prevents. A receiver can only end up keeping a token it chose to open.
- **Transfers carrying an `approval_id` fail** (rule 5).

## Alternatives Considered

- **Two views, `seal_status` and `signatures_requested`.** One view returns both from the same block,
  so a reader can't get one answer from before a `break_seal` and the other from after.
- **A reversible seal.** If an opened token could be sealed again, `signatures_requested` couldn't go
  back to 0 without lying (rule 4), and a receiver couldn't tell a fresh seal from a reused one.
  Moving an opened token's assets into a new token gives the same result honestly.
- **Recording signatures and checking history.** Other designs let a token sign while it's held,
  record each request, and pause signing while it's for sale; the buyer checks that no earlier
  signature is still usable. That allows a token that's used and then sold, but the buyer's check
  depends on the history, the chains and the timing. The seal gives that up for a check that needs
  nothing but the current state.
- **Token-Controlled Accounts (draft NEP, [near/NEPs#669](https://github.com/near/NEPs/pull/669)).** A
  token is the title to a NEAR account: an owner epoch that rises on every change of owner, a
  binding cleared on sale and a fail-closed settlement rule make the account obey only the current
  owner, including across `nft_transfer_call` rollbacks. It governs what an account may do after a
  sale, while the account keeps acting as it's held. This standard addresses a different case:
  assets on other chains, where a signature already made can't be revoked, so no signature may exist
  while the token can change hands.
- **Approvals (NEP-178).** Marketplaces use them to transfer on a seller's behalf. Here an approval
  would be a second key to the token. Sales go through contracts that hold the token, or through
  NEAR Intents.
- **A protocol fee in the token contract.** It would be charged on every transfer by every
  integrator. Fees belong in the contracts built on top, where using them is a choice.
- **Fractional tokens.** Tokens are whole: part of a token's assets can't change hands without
  opening it. Products that need set amounts can mint tokens in set sizes.
- **Token-bound accounts (ERC-6551).** An NFT that owns an account passes on control, and its
  specification leaves fraud prevention to marketplaces. The seal puts it inside the token, and the
  token can control assets on chains other than its own.

### Left for later versions

- **More chains.** Rules 6 and 7 apply per chain: each new chain needs a typed withdrawal method whose
  payload the contract builds.
- **Fungible tokens inside a token.** A token could hold NEP-141 balances as well as other chains'
  assets, under the same rule: none can leave while it's sealed.
- **A link to a live check in every token's metadata.** NEP-177 requires a `reference_hash` with any
  `reference`, so `reference` can't point at a live answer that changes. A later version SHOULD
  point `reference` at a fixed JSON document per token naming the contract, the standard's version
  and where to run the check, built by the contract at mint with its sha256 stored as
  `reference_hash`.
- **Post-quantum holders.** The holder is a NEAR account, which can already use a post-quantum access
  key. The signatures over other chains' assets are only as strong as the signer's scheme.

## Changelog

### 1.0.0 - Initial Version

> Draft, opened 9 December 2026; not yet reviewed. The author's summary so far, for reviewers to
> revise.

#### Benefits

- Any wallet, marketplace or agent can tell whether a token is safe to accept from one view call,
  for any conforming contract.
- Native assets on other chains can change hands, be escrowed and be settled as NEAR transactions.
- Holding contracts (escrow, lending, prizes) need no special trust: they can't open what they hold.

#### Concerns

> Status: New | Ongoing | Resolved

|   # | Concern | Resolution | Status |
| --: | :------ | :--------- | -----: |
|   1 | The view's name: the reference implementation calls it `vault`, which clashes with NEP-621's vocabulary. Require a neutral name (for example `sealed_token`) and accept `vault` from contracts already locked? | | New |
|   2 | The events' `standard` string: locked contracts emit `"bearer"`. Define `"nep671"`, with indexers accepting both? | | New |
|   3 | Should NEP-177 `extra` with the state be required rather than recommended, so wallets that read only metadata can show the seal? | | New |
|   4 | `signatures_requested` is a u32: enough for any realistic token, but a later version could widen it. | | New |

Out of scope: how assets get into a token, how a sale is paid for, and how a client presents the
check.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
