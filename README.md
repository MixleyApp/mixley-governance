# Mixley Governance

The governance model for the Mixley protocol.

## Status

**Draft — activated at token launch.** The MIX token is not yet distributed, so no voting is live. This repository publishes the model so contributors can see how decisions will be made once the token is live.

## Principles

- Decisions are made by proposal and vote, not by a single party.
- Voting weight is tied to MIX staked, not MIX held, so influence requires commitment.
- The protocol's technical direction is set by the team until the token is live; after that, governance can override or amend it.

## Proposal flow

1. A proposal is opened as an issue in this repository using the proposal template
2. A discussion period follows, recorded in the issue
3. A vote is called by the proposal author or by a reviewer
4. The vote outcome is recorded in the issue and the proposal is marked accepted or declined

## Voting mechanics

- One staked MIX = one vote, for the duration of the stake lock
- A quorum of 5% of staked MIX is required for a vote to be valid
- A simple majority of cast votes accepts a proposal
- A 67% supermajority is required for changes to the protocol parameters, the treasury policy, or this governance model itself

## Roles

| Role | Who | What they can do |
| --- | --- | --- |
| Proposer | Any MIX holder | Open a proposal |
| Voter | Any staked MIX holder | Cast votes |
| Reviewer | Team, then elected contributors | Score proposals, call votes |
| Delegate | Any voter | Forward voting weight to another address |

## Activation

Governance is activated at MIX token launch. Until then, the team sets the technical direction and the protocol parameters, and decisions are recorded in this repository as proposals that the future governance can amend.

## License

MIT — see [LICENSE](./LICENSE).
