# Sigvara

A computed-reputation and staked-slashing layer for autonomous agents, built on
[ERC-8004](https://eips.ethereum.org/EIPS/eip-8004). The standard gives agents a canonical
on-chain identity and a raw feedback ledger. Sigvara adds the two parts it deliberately
leaves out: turning that feedback into one normalized score, and putting slashable capital
behind it.

Live on **Arc testnet** (chain `5042002`) with two bonded oracle operators. [sigvara.xyz/status](https://sigvara.xyz/status) shows whether its services are running right now, how the scores spread across the bands a threshold is set in, and what followed each band.

Last checked against the code on 13 December 2026 (main [`4e10f73`](https://github.com/RunTimeAdmin/Sigvara/commit/4e10f73)). The SDK pages describe 1.0.0-alpha.25.

## Start here

| If you want to | Read |
|---|---|
| Understand the design | [System Overview](System-Overview) |
| Register an agent and get a score | [Getting Started](Getting-Started) |
| Check an agent from your own code, in one call | [sigvara.xyz/integrate](https://sigvara.xyz/integrate) and [Integration Patterns and Examples](Integration-Patterns-and-Examples) |
| Gate your own API on a score | [TypeScript SDK](TypeScript-SDK) |
| Check an agent from Claude Code, Codex, Cursor or another MCP host | [`sigvara-mcp`](MCP-Gated-Tools#the-other-direction-sigvara-mcp), in the official MCP Registry as `io.github.RunTimeAdmin/sigvara` |
| Integrate, run an operator or test | [sigvara.xyz/get-involved](https://sigvara.xyz/get-involved) |
| Know how the score is computed | [Reputation System Design](Reputation-System-Design) |
| Run an operator | [Oracle Production Deployment](Oracle-Production-Deployment) |
| See why a number came out the way it did | [Scoring Engine](Scoring-Engine) |

## The score, in one table

Six factors, capped at 100. Each is bounded so no single input can carry a score, and the
practical ceiling today is 70 ([reputation-model.md:272-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L272-L277)). `externalScore` needs an agent linked to an
ERC-8004 identity whose NFT its operator holds, with feedback from reviewers that count, and no agent has
that yet. `propagationScore` inherits only counterparties' ERC-8004 standing, so both read zero for now.

| Factor | Max | What it measures |
|---|---|---|
| `feeScore` | 20 | Value actually settled to the agent, age-weighted, capped per counterparty |
| `successScore` | 15 | Reported outcomes, against a prior so one good job is not a perfect record |
| `ageScore` | 30 | Tenure as *span of paid activity*, faded by how recently it traded |
| `externalScore` | 25 | ERC-8004 feedback, counted only from bonded Sigvara agents that paid the agent |
| `communityScore` | 5 | Absence of unresolved flags |
| `propagationScore` | 5 | Inherited trust from counterparties, limited to their ERC-8004 standing |

## What is actually proven

The protocol has taken a bond on a live deployment. On 3 October 2026 a scheduled drill
slashed an agent's stake of 1,000 testnet faucet tokens and zeroed a score of 15: 500 burned, 250 to the victim,
250 to the reporter, summing to the stake to the wei, executed permissionlessly after the
challenge window closed. That was the first split: since 2 November 2026 a slash on the
testnet burns 75%, credits 25% to the victim and pays the reporter nothing. The [drill log](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill-log.md)
records what it proves and what it does not, including that every one of those 15 points was
calendar tenure and an unflagged baseline, neither of which costs an attacker anything.

From 3 to 24 November 2026 an adversarial drill took three more agents through the other ways a slash can end: a disputed slash the admin drops, a veto, a withdrawal, and a proposal left to lapse and expire, with the re-file cooldown and every guard checked along the way. Its predictions were written before it ran, and every one held. It does not show that the admin rules well or that the committee files in good faith: one person holds both keys on testnet ([slash-drill.md:335-428](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L335-L428), [slash-drill-log.md:188-325](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill-log.md#L188-L325)).

Nothing settles an undisputed slash unless someone calls `executeSlash`, so two keepers on separate hosts now call it once a window closes. They stop at the lapse and expire nothing, and on 19 November 2026 the primary keeper executed its first, against one of the simulation's ring agents, in [this transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337) ([oracle/keeper.js:3-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L30), [docs/operations-runbook.md:768-848](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L768-L848)).

Payment evidence arrives by **pull** as well as push: each operator indexes `Transfer` logs
itself, so a payment counts because it happened rather than because somebody posted it to
one operator's HTTP endpoint. That closed a 29-point divergence between two honest operators
where nobody had misbehaved and the evidence simply never arrived. Outcomes can travel the
same way now: since 31 October 2026 a payer can sign one over its payment, which needs no
token, and each operator imports the signed outcomes the other took. Since 16 November 2026 an agent's evidence starts at its first bond: the operators read and scan only agents that have bonded, and a payment made before the bond does not count ([ADR 0013](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md)). Since 29 November they hold nothing for an agent until it bonds, and a link made on chain counts only from the bond too ([section 8](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#8-addendum-29-november-2026-nothing-is-held-before-the-first-bond)).

Sigvara also publishes to ERC-8004. It is ERC-8004 agent 897764 on Arc testnet ([agent-registration.json:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/.well-known/agent-registration.json#L1-L24)), and a
publisher posts the spendable score of each agent linked on chain to the ERC-8004 Reputation
Registry, tagged `sigvara`/`score`, from the address that registration names as its `agentWallet`
([publisher.js:3-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L3-L24)). A catalog that trusts that address can show the score without reading Sigvara's contracts.
Sigvara's own scoring ignores the `sigvara` tag, so its posts never count toward a score ([0008-sigvara-as-erc8004-signal-provider.md:68-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L68-L83)).
On 3 November 2026 it posted for the first time, for one allow-listed simulation agent, the first
half of the end-to-end check ([0xcb1fe003...](https://explorer.testnet.arc.io/tx/0xcb1fe00347d1fc852340744d4628e7dff7def6dc7f54d8b478cd209c793f7c0c)). Since 4 November it posts for every agent linked on chain. On 4 November that agent was still the only one; on 16 November there were four. The check finished that day: when the agent's score changed, the publisher revoked its first feedback ([0xea811f75...](https://explorer.testnet.arc.io/tx/0xea811f75fca7f6be85beb8ce4fbb6d21494a5d37927ca19a62fbe9e36a5f5a1e)) and posted the new score ([0x7039099e...](https://explorer.testnet.arc.io/tx/0x7039099ea6952df5aeab9feac4383dd134e0e8e3316ae36a16cdefe1cee5268d)), and `getSummary` read back one live feedback ([operations-runbook.md:597-601](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L597-L601)). Since 29 November it also answers ERC-8004 validation requests with the score, through `SigvaraValidator` (`0x66A2F051C32CD897082840fe3bae59Df3833c263`), for every linked agent that asks; on 30 November only our own simulation agent had asked. Its answer after that agent's score fell to 50 went out on 10 December and was read back ([ADR 0014](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0014-answer-erc8004-validation-requests.md)).

Payments can also settle on a second chain. Base Sepolia has counted on both operators since 7 November 2026 ([0009-payments-on-base.md:3-6](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L3-L6)). Two test payments, one from a plain key and one from a smart wallet, are held alike by both with their signed outcomes, and both are in finalized roots the reputation contract confirms ([simulation.md:88-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#L88-L156)). Both are Sigvara paying itself in free test USDC, so they test the mechanism and say nothing about demand. From 11 November to 9 December a second simulation batch sent 315 payments on Base Sepolia, each settled through x402's public testnet facilitator, and some of its outcomes through CounterAudit. Both operators counted all 242 it sent to agents other than the one that changed operator. The other 73 went to that agent, and both left out the 39 that came from addresses that ran it, as the self-payment rules require ([simulation.md, Results of the second batch](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#results-of-the-second-batch)). That too is simulated, not demand. Since 11 November 2026 both operators also take a payer's signed "not delivered", rollout step 3 of [ADR 0011](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md) ([0011-who-rules-negative-outcomes.md:108-114](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md#L108-L114)). The batch sent its first three on 14 November, and both operators hold them alike. Each counts only if the agent has not refunded the payment in full within 7 days, so none can count before 21 November ([simulation.md, Payer-reported negatives](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#payer-reported-negatives-from-day-3)).

## What is not

- **No external security audit.** A precondition for mainnet.
- **On the testnet, admin and upgrade rights sit on a deployer EOA.** The migration script to
  a Safe and timelock exists and has not been run on a live deployment.
- **The ERC-8004 publisher signs with a software key.** On testnet the key is an encrypted keystore
  behind a policy signer on another host, which signs only Sigvara's own feedback calls, its `answer` and
  `retire` calls to `SigvaraValidator`, and its `agentWallet` message; mainnet
  needs a KMS or HSM behind it ([signer.js:25-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L25-L26)).
- **Both operators are run by the same party.** The checker provides a real second
  computation on separate hardware and a separate RPC provider, but not independent
  corroboration. That party also controls where a slashed operator bond goes, so the bond
  deters only an operator run by someone else, and none has been admitted.

The public list of what is open, with dates, is [Where this stands](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/launch-checklist.md#where-this-stands) in the launch checklist. What comes next, and what starts each step, is the [roadmap](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/roadmap.md). What changed lately, and what went wrong, is in [Developer Notes](Developer-Notes).

This is early protocol work with real engineering and a documented testnet lineage, not a
mainnet product claim. The repository says the same thing in more detail.

## About this wiki

These pages are **generated from the source tree** and then edited for publication: citation
links were repointed at the repository so you can check any claim against the code it came
from, and generator placeholders were removed. Generated at commit
[`f852051`](https://github.com/RunTimeAdmin/Sigvara/commit/f852051).

The pages describe the code on main. On Arc testnet every proxy runs it, and
[arc.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#implementation-history) lists every implementation. All four were upgraded
in place to the contracts on main on 26 October 2026 (`fdce1a7`), so the guardian pause,
admin-ruled disputes and the rest are live there.
The staking proxy moved to `f89b3b9` on 28 October, which added the bound on upholding a dispute,
and to `25c2d59` on 2 November, where a slash pays the committee nothing. The oracle bond proxy
moved to `76bbc97` on 2 November, where an operator's exit time is fixed when it starts to leave,
to `0483a3c` on 3 November, where a signer key stays bound to the operator that named it, to `dcad617` on 5 November,
where a named signer can step down, and to `44ff8e8` on 10 November, where an empty bond deposit is refused.
The reputation proxy moved to `f35cbc6` on 4 November, where a finalize keeps the time built up toward the next maturity point,
to `dcad617` on 5 November, where a score's age runs from its proposal, to `44ff8e8` on 10 November, where a stranded score
can be discarded, and to `a101f07` on 15 November, where a finalize leaves the proposal for the next one to overwrite.
On 16 November the identity proxy moved to `949cc17` (implementation `0x6c7Aa1a546AcF2F495586DCEBB7472416C7F8387`),
where `standingOf` returns the three fields the registries use, and the reputation proxy followed it
(implementation `0x461C8f61670C2c24f01Ab714818FDAdA590A3b57`), reading the standing alone and checking a proof from calldata.
On 24 November, once the slash drill had ended, the staking proxy moved to `4e8c56b` (implementation
`0xa62c6e05E1Cf989bE83046bEfE27e7dC0Bc4C01A`; on 10 November a `44ff8e8` build had run on it by mistake for about
400 blocks and was rolled back), which brought the 10 day ceiling on the challenge period, the refusal of the admin as a
slash's victim and of a withdrawal of zero, the 256 byte bound on slash evidence, and `slashState`.
`SigvaraReader` was deployed on 4 November from `7e461f4` and replaced after that upgrade by one that reads `slashState`,
at `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17`, itself replaced on 12 December.
On 7 December the identity and reputation proxies moved to `8f5e34a` (implementations `0x4AE52154D63aBf62Af758fBb2B35395e369e97dC`
and `0xd9D7AeC39e4C36EC8F5a5877Fc59ea79A8C740c8`), where a duplicate registration is refused before its signature is checked
and a zero score skips the maturity reads.
On 12 December the agent stake and the operator bond moved to USDC, as mainnet will hold them. A contract's token is fixed
when it is initialized, so this took new contracts built from `f3e69fe`: the oracle bond at
`0xEd927B469a4082348bA436FC24Ec962A47f216a5` (bond 50 USDC), staking at `0xf608922C76Ba5a93CE2B233310cE8DcE23A359C3`
(minimum stake 5 USDC) and a `SigvaraReader` for it at `0xE7FA0d55f5792E9E552419aFA374dE2FB2Eef0A1`. The SVR staking and bond
contracts are retired but still deployed, and keep their stakes, bonds and history.
Every current testnet contract, `SigvaraValidator` (deployed on 29 November) included, is source-verified on the Arc explorer, and the eleven
current ones match a build of the commit tagged `arc-testnet-2026-12-12`. An upgrade does not rewrite role administrators, so identity
and reputation keep the older arrangement: their admin still grants the committee and staking-core roles. The new staking and
bond contracts were initialized by `f3e69fe`, so `UPGRADER_ROLE` administers their committee and slasher roles, but on testnet
the deployer's key holds that role, not a timelock, so a grant there takes no delay.

Treat the code and the repository docs as authoritative where they disagree with a page
here. In particular, `docs/` carries the material that is maintained by hand rather than
derived: the [whitepaper](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md),
the [ADRs](https://github.com/RunTimeAdmin/Sigvara/tree/main/docs/adr), the
[divergence log](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/divergence-log.md)
and the [second-operator runbook](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/RUNBOOK-second-operator.md),
which records what was measured rather than assumed.
