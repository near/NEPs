# NEAR Enhancement Proposals (NEPs)

[![project chat](https://img.shields.io/badge/zulip-join_chat-brightgreen.svg)](https://near.zulipchat.com/#narrow/stream/353304-NEPs)

This repository hosts specifications and standards for the NEAR ecosystem: core protocol changes, public RPC schemas, smart contract standards, and wallet/signing standards.

- **Browse merged NEPs:** [`neps/`](https://github.com/near/NEPs/tree/master/neps)
- **Browse proposals in review:** [Open Pull Requests](https://github.com/near/NEPs/pulls)
- **Early ideation:** [GitHub Discussions](https://github.com/near/NEPs/discussions) or [Zulip `#NEPs`](https://near.zulipchat.com/#narrow/stream/353304-NEPs)
- **Process rules:** [NEP-1](neps/nep-0001.md)

## Follow proposals

[Zulip #NEPs](https://near.zulipchat.com/#narrow/stream/353304-NEPs) carries public review and Last Call announcements. For email updates on pull requests, choose **Watch → Custom → Pull requests** on this repository and enable email for watched repositories in your [GitHub notification settings](https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications).

## How to Submit a NEP (4 Rules)

1. **Open a PR:** Copy [nep-0000-template.md](nep-0000-template.md) to `neps/nep-0000.md`, open a PR, and rename the file to your PR number (`neps/nep-XXXX.md`). Check the **Client Impact** boxes (tag `@near/devex` if any apply) and mark Ready for Review.
2. **Get 1 expert approval:** All technical discussion happens in the PR. Get approval from one independent domain expert (no working groups, no voting calls). Changes to NEP-1 itself require the additional approvals in [Rule 2](neps/nep-0001.md#2-get-1-expert-approval).
3. **Add `last-call` (3 business days):** Once approved and CI is green, apply the `last-call` label. The window starts when the Last Call announcement appears in Zulip `#NEPs`.
4. **Merge by default:** After 3 business days with no blocking objection, a DevEx maintainer other than the expert checks the process and merges the PR as `Final`. Errata, typos, and post-disclosure security updates merge immediately after 1 approval.
