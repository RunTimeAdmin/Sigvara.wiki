# Developer Notes

What we built, what went wrong and what is still missing, newest first. Each note links the pull requests behind it so you can check the claim. New notes go at the top. The full list of open items is [Where this stands](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/launch-checklist.md#where-this-stands) in the launch checklist.

## 13 December: SDK 1.0.0-alpha.25

SDK 1.0.0-alpha.25 is on npm and in the MCP Registry ([#422]). Its trust server's `ARC_TESTNET` preset names the USDC staking contract, `0xf608922C76Ba5a93CE2B233310cE8DcE23A359C3`, so `sigvara-mcp` reads stakes from the contract the protocol counts. 1.0.0-alpha.24 named the retired SVR one, where an agent that never staked in USDC can still show the minimum stake and one that has shows none. The release also carries the README's current reader address and `minBond` in the stake token's units. Its changelog says the `ws` override from [#405] holds only for the SDK's own install: npm applies an override at the root of an install, so a project that installs the SDK gets the `ws` that ethers names unless it sets the same override.

## 12 December: the testnet stake and operator bond move to USDC

Arc testnet now holds the agent stake and the oracle operator bond in USDC, as mainnet will ([ADR 0015](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0015-agent-stake-in-usdc.md), [ADR 0016](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0016-operator-bond-in-usdc.md)). A contract's token is fixed when it is initialized, so the move took new contracts, in the order [section 10 of the operations runbook](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#10-moving-the-stake-and-the-operator-bond-to-usdc) sets. The bond went first: both operators bonded 50 USDC each in a new registry, `0xEd927B469a4082348bA436FC24Ec962A47f216a5`, and were admitted before the reputation contract was pointed at it in block 76,933,907. In the next epoch both proposed, and neither logged `OracleNotBonded`. Then `script/MoveStake.s.sol` deployed a staking contract on USDC, `0xf608922C76Ba5a93CE2B233310cE8DcE23A359C3`, with a minimum stake of 5 USDC, and moved the identity contract's stake view to it in block 76,939,473. A new `SigvaraReader` for it is at `0xE7FA0d55f5792E9E552419aFA374dE2FB2Eef0A1`. All eleven contracts `check-bytecode.mjs` reads (the four proxies and their implementations, the faucet SVR token, the reader and the validator) are source-verified on the explorer and match a build of the commit tagged `arc-testnet-2026-12-12` ([#419]).

The SVR staking and bond contracts are retired, not emptied. They stay deployed and keep what was bonded in them, and the operators will leave the old bond through its usual unbonding. An agent bonded only on the old staking contract no longer counts as bonded, so the oracle skips it until it bonds again in USDC. One has so far: the simulation's agent linked to ERC-8004 agent 897766, which is now the README's demo agent. Its score of 50 rests on 390 payments, all from wallets we control, and the README says so. The fork tests that rehearse the slash drill on the old staking contract now run at block 76,939,445, the last before the move, since the move took the committee's role there, and so does the split-authority rehearsal, which without that block failed two of its twelve tests on the chain as it stands. The event index serves the new contracts' events beside the old ones' ([#420]). A later docs change corrected the record of the move in the runbook, the overview, the Arc notes and the integration guide, including that the two earlier readers can call an agent trusted that has not bonded again in USDC ([#421]).

Two days earlier, on 10 December, the publisher answered agent 897766 through the validator after a score change: the score had fallen to 50, and the answer of 50 was read back with `getSummary`. That completes step 3 of ADR 0014's rollout on testnet ([#418]).

Left open that day: the published SDK, 1.0.0-alpha.24, named the old staking contract in its trust server's `ARC_TESTNET` preset. 1.0.0-alpha.25 fixed that the next day.

## 9 December: the second simulation ends, and what it showed

The second simulation batch ran its 28 days, from 11 November to 9 December. It sent 1,869 of its 1,897 planned payments, 1,554 on Arc and 315 on Base Sepolia, each Base payment settled through x402's public testnet facilitator. The other 28 were Base payments due in hours when that facilitator refused every attempt. Both operators hold the same 1,830 payments for its 22 agents (the 1,869, plus 18 from the reviewers, less 57 that the self-payment rules leave out), with the same evidence root for each, and the checker recorded no divergence. The numbers are in [docs/simulation.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#results-of-the-second-batch) ([#417]). Four things stand out:

- Base payments count, but a few cents a job earn no fee points. All 242 Base payments to agents other than the one that changed operator are in their evidence on both operators, and of the 73 to that agent, the self-payment rules left out the 39 sent from addresses that ran it. At 1 to 10 cents a job, against a fee point on Base for every 100 USDC, the agents paid only on Base earned none, and with two or three customers each they ended at 26 to 28.
- Recorded failures, which the first batch's customers never sent, cost about a point. At two to four customers, agents whose reported failures had counted as failed jobs read a success factor a point below those with none. At seven customers there was no difference.
- 21 Base outcomes were refused, each dated a second before the block that holds its payment. The SDK's `signPaymentOutcome` takes `signedAt` from the signer's clock unless given one, so a payer that signs the moment a Base payment returns can meet the same refusal. Passing a `signedAt` no earlier than the block's timestamp avoids it.
- Five ERC-8004 reviewers funded from one wallet counted as one, worth 4 of the external factor's 25 points, and a sixth, funded by the reviewed agents' own operator, counted for nothing. No score is proposed for an agent until its reviewers' funding has been read, each wallet from Arc's first block at the public RPC's pace. The checker finished that read at 15:15 UTC on 9 December, after the batch had ended, and the primary only in its 19:09 UTC epoch. Once the checker's two-hour grace on testnet had passed, it proposed the three reviewed agents' scores itself at 18:10 UTC, and the primary's own reading gives the same scores.

The handover, the bond that left and came back and the eight registrations in one day went as the batch's plan said they should, and the second ring's money bought six customers' worth, as the first ring's did.

The same day, a bounty paid on Arc mainnet through ArcBounty's escrow adapter, its job 4, became a recorded test fixture that runs through the oracle's own code, with the reporter's agreement on [issue #86](https://github.com/RunTimeAdmin/Sigvara/issues/86) ([#416]). The oracle takes the adapter as the payer, not the customer who posted the bounty, so all the jobs through the adapter together count for one payer's share under the per-payer cap. It refuses the ERC-8183 job as self-paid, since the adapter is its client, provider and evaluator, and it reads the adapter's `bounty_completed` feedback without counting it. Whether to credit the customer instead is undecided. The tests pin today's behaviour and change no score.

## 8 December: credentials confined to their own agents, and flags that record who raised them

An AI-run review found two writes the oracle did not tie to their owner. A scope says what a credential may do, not which agents it may do it to, so any credential holding `attest` could record the outcome on any agent's payment. The first outcome a credential records on a payment is final (only the payer's own signed outcome can replace it), so a second service with `attest` could file ahead of the auditor, and the auditor's own report would then be refused. Since [#412], `ORACLE_AGENTS_<NAME>` lists the didHashes a credential may write about, and a confined credential gets `403` on `/attest`, `/flag`, `/flag/resolve` and `/link` for any other agent ([http-helpers.js:396-435](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L396-L435), [index.js:3728-3732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3728-L3732)). With no variable a credential may write about every agent, as before, and `admin` is never confined. An entry that is not a didHash, or a variable naming a credential that does not exist, stops the process at startup.

The second gap was known and written down. One `flag` scope covers raising and clearing, and flags carried no owner, so any credential that could flag could clear every other's, the operator's included. The code said so, and left the fix for a change to the state file's format. It needed none. The name of the credential that raised each flag now sits beside it in a key of its own, which a build from before it ignores and drops on its next save, losing the names and nothing else ([store.js:40-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L40-L48)). A credential clears only the flags it raised, newest first, so `resolved` can now be less than `count` while flags remain. `admin` clears any flag, and is the only credential that can clear one with no recorded raiser, such as one raised before this change ([store.js:163-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L163-L193), [index.js:4226-4228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4226-L4228)).

An outcome is now logged with the credential that recorded it, as a flag already was: `[oracle] outcome success on 0x… for 0x… by <name>` ([index.js:3993-3997](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3993-L3997)). What this does not cover: an unconfined credential with `attest`, such as the auditor's, can still record an outcome on any agent's payment, so a leaked one does harm until it is revoked, and the new log line is how its outcomes would be found. A confined service with `attest` can still file ahead of the auditor on the agents it lists. A rollback to an older build lifts every confinement without a startup error, since that build does not read `ORACLE_AGENTS_<NAME>`, and lets any credential with `flag` clear any flag again.

Both operators have run `be65ee3` since 15:09 UTC, and the publisher since 15:20. The runbook's table and the oracle test count, now 1700, were brought up to date in [#413].

## 8 December: reviewer funding read in batches, and a throttled read counted as a read

The oracle counts a review only once it knows who funded the reviewer, since reviewers that share a funder count as one cluster. It finds out by reading the reviewer's incoming transfers from block 0 in 10,000-block spans, and keeps what it has read in its state file. At the payment scan's 500 ms pace, Arc testnet's public RPC refused those reads after about 50 an epoch on the primary and about 90 on the checker, so the reviewers funded for the simulation's second batch were never read through, and both operators skipped the agents they reviewed, epoch after epoch. Since [#409] one read asks for up to eight wallets from the same block, and reads go at least 1.1 s apart ([index.js:236-244](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L236-L244), [funder-scan.js:37-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/funder-scan.js#L37-L39), [funder-scan.js:120-127](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/funder-scan.js#L120-L127)). In the first epoch on the new build each operator made about 470 of them, and none gave up.

Apart from its guard reads, which come first, each agent's reads and its proposal run inside one `try`, and its `catch` took any rate-limited error for the proposal's. A read still refused after its retries was logged as `RPC throttled the proposal` and counted in `sigvara_oracle_propose_throttled_total`, though no proposal had been sent. Since [#410] a flag set just before the proposal tells the two apart ([index.js:1922-1924](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1922-L1924), [index.js:2468-2481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2468-L2481)): such a read is logged as `RPC throttled one of its reads; nothing sent, trying again next epoch` and counted in `sigvara_oracle_agents_held_by_throttled_read_total`. The test stub treated only throttled writes as rate-limited, which is why no test saw it; a payer-read test now covers the case.

Both operators moved to `dd73caf`, with [#409], at 01:09 UTC, and to `c4c7ef6`, with [#410], at 04:09 UTC; the publisher followed each within half an hour. In its first epoch on `c4c7ef6` the checker held one agent on a refused read and counted it in the new counter. The runbook's table and the oracle test count, now 1689, were brought up to date in [#411].

## 7 December: the steps that move testnet to USDC

On Arc testnet the agent stake and the oracle operator bond are still held in the faucet SVR token. Mainnet will hold both in USDC ([ADR 0015](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0015-agent-stake-in-usdc.md), [ADR 0016](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0016-operator-bond-in-usdc.md)), and testnet should run what mainnet will. An upgrade cannot make the move, because each contract's token is set once, when it is initialized. It takes a new bond registry, a new staking contract and every agent bonding again, in an order that matters: if the reputation contract is pointed at the new bond registry before both operators have bonded there and been admitted, they can neither propose nor finalize scores until they have. [Section 10 of the operations runbook](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#10-moving-the-stake-and-the-operator-bond-to-usdc) now sets the move down in that order, with the commands, the checks to make before starting and how to undo each part ([#404]).

The stake half is one script, `script/MoveStake.s.sol`. It deploys the new staking contract on USDC, gives it the old one's roles in the identity and reputation contracts, points the identity contract's stake view at it and takes the roles away from the old one, so a slash filed there can no longer change an agent's standing. Each step is sent only when the chain does not already show it, so a run that stops part way is finished by running it again. `test/MoveStakeFork.t.sol` runs the script against a fork of the live testnet deployment, in 19 tests. An agent bonded only on the old contract stops counting as bonded, bonds again in USDC, and can be slashed through the new contract. The script refuses another chain, any token but USDC, a minimum written in whole USDC or in 18 decimals, and registries from different deployments. Two tests show the bond's order: admitted before the switch, the operators keep going, and switched first, they stop. The move has not been run on testnet yet.

The same day the oracle, the simulation and the SDK started holding the `ws` package at 8.23 or later ([#405]). The newest ethers release pins an older `ws`, in which a peer that floods it with pings can exhaust its memory. None of the three opens a WebSocket, so the old release was never reachable. The pin clears the alerts and keeps a later WebSocket from inheriting the flaw. An override reaches only our own installs: a project that installs the published SDK still gets the `ws` that ethers names, and can add the same override itself. The fork tests also left the documented contract count behind, now corrected to 870, of which 839 run without a fork URL ([#406]).

Later that evening the role-holder check, which runs before and after the deployer renounces its upgrade role, started reading each 10,000-block window once for all the contracts, where it had read it once per contract ([#407]). On mainnet that is five times fewer reads. Against a four-contract deployment on testnet, a run over 31 windows went from 187 to 38 seconds and found the same holders. Its default pace still trips the public testnet endpoint's rate limit after about 60 reads, so runs there set `PACE_MS=1100`.

At 21:10 UTC both operators and the publisher moved from `6c37c31` to main at `53c4392`. Before the move, section 10 of the runbook needs both operators on a build with [#391], and this is the first deploy since it merged ([operations-runbook.md, section 10](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#10-moving-the-stake-and-the-operator-bond-to-usdc)). Both operators started from their saved state, with 45 bonded agents each.

## 7 December: two cheaper paths, live on testnet

Two paths in the contracts did work whose result was already known ([#400]). Reading the score of an agent with no earned score, because it has not been scored yet or a slash has zeroed it, went through the maturity bookkeeping and a call to the identity registry before returning zero. It now returns zero at once, which cuts the read from about 25,600 to about 8,200 gas of execution. A duplicate registration was refused only after its signature had been checked, which costs a key recovery or, for a contract agent, a call into it. The identity registry now looks for the duplicate first, so a duplicate gets `AlreadyRegistered` whatever it was signed with. Three regression tests fail on the old code.

The identity and reputation proxies on Arc testnet moved to that build about an hour later ([#401]), after a rehearsal on a fork of the chain had found all 48 registered agents reading the same before and after. Both oracle operators finished their next epoch on the new code with no divergence between them. Every deployed contract now runs that build's code. The staking implementation was not upgraded: its code is the same as the new build's, but its source metadata covers the identity contract's source, so `check-bytecode.mjs` reports it as an expected difference, and a build of its own recorded commit, `4e8c56b`, which it has run since 24 November, still matches it byte for byte. The launch checklist and the overview say where testnet stands after the upgrade ([#402], [#403]).

## 6 December: the rest of batch 2's reviewers

The simulation's second batch borrows six of the first batch's agents as ERC-8004 reviewers ([what should happen](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#what-should-happen)). Five of them, funded by the batch's treasury, had never acted: their funding waited on a step the plan never makes for the treasury, with no error, so on days 21 and 22 only the sixth paid and rated the reviewed agents. Its ratings count for nothing, as they should, because the reviewed agents' own operator funded it. The fix ([#399]) was deployed on day 25, and the five funded, paid and rated within the hour. Their ratings count from the next day's snapshot, and the batch's results on 9 December will show whether they count once between them, as one reviewer.

## 1 December: agents stake USDC on mainnet

Agents will stake USDC on Arc mainnet, not SVR ([ADR 0015](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0015-agent-stake-in-usdc.md), [#390]). Every job the stake does is measured in dollars: it gates who is scored, it is what a slash takes when a payer has lost USDC, and it is the floor a consumer compares with a job. The minimum is 5 USDC, a gate rather than cover for a payer's loss, and a consumer that wants more asks for it with `minBond`, which on mainnet is in USDC's 6 decimals. On mainnet, ADR 0010's single-loss test compares a loss with the stake directly, and a wrongful slash of an agent's stake is repaid in USDC. ADR 0015 left the oracle operator bond in SVR. `Deploy.s.sol` now takes the stake token from `STAKE_TOKEN_ADDRESS`, and on mainnet refuses any token but Arc's USDC and a minimum under 5 USDC or over 1,000,000 USDC, so a figure written in 18 decimals is caught. No contract changed. Arc testnet moves later, after the simulation run that ends on 9 December; until then it stakes the faucet token. The oracle is ready for that move since [#391]: it reads a reviewer's bond through the stake view its snapshot block had, and when the stake view is repointed it reads every agent's bond again in the epoch that sees it, with no restart.

The same day the oracle operator bond followed the stake to USDC ([ADR 0016](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0016-operator-bond-in-usdc.md), [#392]). What a corrupt oracle gains is paid work in USDC, so on mainnet the bond will be 1,000 USDC, which each operator posts itself, and the treasury policy's first use, which let treasury SVR post bonds, is withdrawn. `DeployOracleBond.s.sol` takes the bond token from `BOND_TOKEN_ADDRESS`, and on mainnet refuses any token but Arc's USDC and a bond under 1,000 USDC or over 1,000,000 USDC. No registry holds SVR at launch, and the 5,000,000 SVR held for the two bonds is to be sent to the treasury timelock. No contract changed, and Arc testnet keeps its faucet-token bonds until it moves to USDC with the stake.

Later that day the mainnet deployment was rehearsed on Arc testnet ([record](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/usdc-rehearsal.md), [#397]). From a separate checkout and with throwaway keys, the deploy scripts put staking, the bond registry and a Reader on testnet USDC at the mainnet figures, 5 USDC and 1,000 USDC. All 30 checks of the 6-decimal amounts passed: one unit short of the minimum leaves an agent inactive and an operator unadmittable, a bond figure the operator no longer meets stops its proposals at once, and the Reader compares `minBond` in USDC's 6 decimals. The live testnet deployment was not touched.

## 30 November: the first simulation ends, and what it showed

The first simulation batch ran its 28 days, from 2 to 30 November, and stopped by itself. It recorded 4,378 payments to 20 agents, and two more reached the chain because it sent them twice. Both operators hold every one, with the same evidence root for each agent, and the checker recorded no divergence in the whole run. The numbers are in [docs/simulation.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#results-of-the-first-batch) ([#385], [#387]). Three things stand out:

- The mediocre agents, which delivered about 70% of their jobs, ended at 51, as high as any steady agent, because in the first batch customers sign only delivered jobs. Recorded failures, which the second batch sends, are meant to tell them apart.
- The failing agents were paid far less often and ended at 32 and 36. The late agents lost tenure: their age factors read 12, 11, 10 and 8 for starts on days 7, 10, 14 and 18, against 13.
- The ring's money bought no extra score. Its fee factor sat at the same 20-point maximum as that of agents paid a third as much, and the per-payer cap counted its outcomes as six customers'. Its unslashed agent still scored like a steady agent, so the score alone did not set the ring apart; the two slashes, planned from the start, removed the other two. The simulation page used to say the ring does not buy a high score, and now says what the run showed ([#386], [#387]).

The second batch runs until 9 December. Six of the first batch's agents, at 50 and 51, pay and rate its reviewed agents on 2 and 3 December.

The same evening the publisher began answering every linked agent's ERC-8004 validation request, not just our simulation agent's ([#388]). That agent is still the only one that has asked, so nothing else changed. Its first answer after a score change, the last check in ADR 0014's testnet step, comes when its score next moves.

Later that night an AI agent reviewed the bond economics against the code. The contracts held up, but the docs promised more than the design delivers, and [#389] corrects them. The reason the bonds are in SVR, that a bond grows with the payoff from attacking the protocol, fits the operator bond and not the agent stake, since a payer's loss to a slashed agent is in USDC. Because one party runs both operators and controls where a slashed bond goes, a bond deters only an operator run by someone else, and none has been admitted. The bond review now comes before the mainnet registries are deployed and before such an operator is admitted. We also found a gap the review missed: ADR 0010's single-loss test for non-delivery compared a loss in USDC with a stake in SVR without saying how. It now takes the agent's active stake when the payment settled, valued at SVR's 30-day average as token.md defines it. A separate check of our first draft found eleven problems, all fixed before it merged.

## 29 November: a registry that holds only agents that have bonded

On 29 November an AI agent reviewed main for security again, and we checked its two findings against the code. One needed a change. The 16 November fix stopped the oracle reading agents that never bond, but its registry scan still kept a record of every registration, in memory and in its saved state, and a registration costs only gas. Enough of them could have run the operators out of memory. The scan now keeps nothing for an agent until its first bond, when it reads the agent from the identity registry as of that block, and a link made on chain counts only from the bond, as evidence does ([ADR 0013, section 8](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#8-addendum-29-november-2026-nothing-is-held-before-the-first-bond), [#380], [#381]). The same numbers showed the operators had less memory than we thought: Node's default heap in their 768 MB containers was 432 MB, so they now start it at 640 MB.

Running the whole suite caught one thing the new tests had not. An outcome on a payment chain for an agent the scan does not hold would have been told to try again forever, where it used to be refused once the scan had read past the payment. It goes to the bond check as before. Both operators and the publisher have run the change since 20:34 UTC: the operators hold the same 45 agents as before, and no link or evidence changed. The test counts in the repository were a week old, and are current again ([#382]).

## 25 to 29 November: validation answers, and an outage nothing caught

On 25 November the Arc RPC name the publisher and the backup keeper used, `rpc.testnet.arc.network`, stopped resolving. Both failed for three and a half days before we noticed. No check watched the publisher, and a keeper's failed-run alert was then raised only once. Both now use `rpc.testnet.arc.io`. Then the publisher could not finish catching up, because a run that failed lost what it had read; it now keeps it ([#370]). The publisher now alerts after six failed runs in a row, again each day they go on, and when they end, and the keepers' alert repeats each day too ([#373]).

Sigvara now answers ERC-8004 validation requests ([ADR 0014](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0014-answer-erc8004-validation-requests.md)). `SigvaraValidator` (`0x66A2F051C32CD897082840fe3bae59Df3833c263` on Arc testnet) answers with the linked agent's spendable score, which it checks against the score on chain, and the publisher keeps the answer current ([#367], [#368], [#369], [#371]). It is live for one simulation agent so far, whose first answer, 51, was read back on 29 November. SDK 1.0.0-alpha.24 can open the request and read the answer ([#375], [#376]).

The publisher now runs the operators' registry scan itself, so link logs naming agents it does not hold cost it no reads ([#377]). Its first catch-up took an hour and 40 minutes at the public rate limit and set off the new alert once ([#379]). The handover fork test's slash case had stopped testing anything once the 3 October drill was executed; it now files and settles a slash of its own, and all twelve tests run in full ([#378]). CI now scans the whole git history for leaked keys ([#366]).

## Where things stand, 29 November 2026

- The protocol runs on Arc testnet, and no protocol contract is on mainnet.
- 48 agents have registered, all of them bonded, and 3 have been slashed. One comes from outside the team. The rest are ours, most of them simulated and labelled as such.
- Nobody outside the team checks scores in production yet. CounterAudit, the MCP example and `sigvara-mcp` are all ours, and the one ERC-8004 agent that has asked for a validation answer is our own simulation agent.
- We run both oracle operators, the publisher and both keepers. On testnet one person holds the admin key and the slashing committee key.
- Every slash so far was staged by us. There has been no external audit.
- The best score an agent can reach today is 70. Two of the six factors depend on ERC-8004 feedback that no agent has yet, so they read zero.
- Most of the code and docs are written with AI coding agents, as the commit trailers show, and one maintainer decides what merges.

## 24 November: the slash drill ends, and staking takes its held-back changes

The adversarial slash drill ended on 24 November. Day 21 expired the last agent's lapsed slash with a key that holds no role, the two guards run after it gave the errors predicted, and all three drill agents kept their bonds. Every prediction written before the drill held ([#364]). The day before, the admin upheld a disputed slash against one of the simulation's ring agents once its challenge window had closed.

Ten minutes after that expiry the staking proxy moved to `4e8c56b`, taking the changes held back so the drill would run on the code it started on: a 10 day ceiling on the challenge period, the refusal of the admin as a slash's victim and of a withdrawal of zero, a 256 byte bound on slash evidence, and `slashState`. A new `SigvaraReader` that reads `slashState` followed, at `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17`, and every testnet contract now matches a build of `4e8c56b` (tag `arc-testnet-2026-11-24`). The earlier reader still answers.

## 22 November: one heading face, and docs that fit a phone

Headings across the site now use one typeface, Public Sans ExtraBold, served from the site itself with its license beside it ([#362]). The words that were drawn in a gradient are plain text again, every heading has the same letter spacing, and no stylesheet asks for Inter any more, a font the site never served anyway.

Checking that change on phones turned up an older problem. Four docs pages and the check page were wider than a phone screen, so phones zoomed them out or scrolled them sideways ([#363]). Tables now scroll inside their own box, long addresses wrap, and the CounterAudit page's sealed packet wraps its hashes. Our first check had missed it: a phone browser widens its viewport to fit wide content, so comparing the page with the viewport said nothing was wrong. Both changes are site files only; nothing on chain or in the operators changed.

## 22 November: what the site keeps, and what it could not read

An outside review of sigvara.xyz found no privacy, terms or contact page. All three are now linked from every page's footer ([#357]). Writing the privacy page turned up something to fix first: the primary oracle's proxy had kept its access log, which holds visitors' IP addresses, since September. It now starts a new file each day and deletes files older than 28 days, and the old log was deleted. The same review found that a browser could not post to `/attest` from the site, because the oracle answered the CORS preflight with a 404 ([#358]).

A review of how the site handles state found pages that showed a default where a read had failed or gone stale ([#360]). The testnet app read receipts through the wallet, so one failed read reported a confirmed bond as failed and invited a second one. It now reads receipts from Arc's RPC and keeps each action on the agent and account it started with. The explorer's evidence check verified against the root read when the row loaded, so an agent finalized since then could fail a check it should pass. The check page called an "unavailable" badge live. Failed reads now say so, and each fix has a test that fails on the code before it.

A follow-up handled the smaller cases ([#361]). A lookup no longer leaves the faucet button disabled, and a balance read for an account that is no longer connected is dropped. The agents page keeps its filter and page in the URL. Pages that find nothing still say when some blocks could not be read, and the status page updates only the rows that changed.

## 21 November: a README that shows it working

The README had grown to about 9,200 words, and the token box sat above anything that explained the product. It is now one screen: the problem and the answer, the five-line check, a live agent to try, a screenshot of the check answering for it, and what the check returns for that agent, with three lines on where things stand. The long version moved unchanged to [docs/overview.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md) ([#350]), and the compose files moved from the top folder to `deploy/` ([#352]). Later that day the old token-launch material and the original build document moved under `docs/archive/`, and the README says what the demo agent's 46 means: a short record, on a scale no agent can pass 70 of until agents have ERC-8004 feedback ([#354]).

## 21 November: a four-stage review, fixed the same day

On 21 November an AI agent reviewed main in four stages: a baseline of the code, a check of the roadmap, a security pass and the fixes. We checked each finding against the code, and each fix has a test that fails on the code before it. The one rated high: on a payment chain, one block holding more transfers to an agent than one answer from the node can carry stopped that chain's scan for good, and since an epoch waits for every payment chain, every agent's score stopped with it. Such a block is now passed over for that address and logged, and the scan goes on ([#343]). That reverses a rule we chose on purpose, that a block too big to read fails the scan rather than being skipped. The trade is one agent's payments in one block against every agent's epoch. The same pull request halves a refund read the node refuses for its size, where one refused span could keep an agent unscored, and holds each epoch to the registry chain it read at its start, so a `/health` check failing halfway through cannot drop the links made on chain. Both testnet operators have run it since 15:26 UTC on 21 November, and the checker's first epoch on it found no divergence.

The publisher now skips an agent whose registry refuses it instead of stopping the run: EIP-8004 refuses feedback from an address the agent's owner approved, and any owner can approve ours ([#344]). SDK 1.0.0-alpha.23 refuses an x402 payment header it cannot read, caps an outcome's signature at the oracles' 1,024 bytes, and answers false for a DID with a bad checksum ([#345], [#348]). The handover script refuses a timelock delay over 7 days, and the mainnet checks now read the SVR lock's owner and the order of the staking periods ([#346]). The roadmap drops the dead-watcher candidate, built on 15 November, and adds posting scores to the ERC-8004 registries on Base ([#347]). Two smaller publisher fixes followed the same day: the daily posting limit now holds per Sigvara agent too, so re-linking to fresh 8004 agents cannot buy extra posts, and the link scan checks one log per 8004 agent and block ([#351]). The review was run and checked by AI agents, which is no substitute for an independent audit.

## 19 November: the keepers' first slash

At 22:56 UTC on 19 November the primary keeper executed the slash the committee filed on 12 November against one of the simulation's ring agents, 2 minutes after its challenge window closed. 750 SVR of the agent's 1,000 SVR bond were burned and 250 SVR went to the victim ([transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337)). It is the first slash on the live contracts that nobody executed by hand. The simulation was set to execute it too, at its next hourly check; the keeper got there first, and the backup keeper, which waits an hour to give the primary the first chance, had nothing to do ([#341]).

## 18 and 19 November: SDK 1.0.0-alpha.22, and an example that had drifted

SDK 1.0.0-alpha.22 is on npm and in the MCP Registry. It carries one change: when `sigvaraX402Fetch` refuses a 402, it now cancels the response body, so a seller that keeps sending cannot hold the connection open ([#339]). That fix sat on main for four days after alpha.21 because nobody cut a release. On 18 November we rehearsed next week's staking upgrade on a local fork of Arc testnet, and every check passed.

The example Caddyfile in the repo had drifted from the one running in front of `oracle.sigvara.xyz`. It lacked the guard that refuses a target with `//` in it, and it served the badge from a block whose headers Caddy adds to the oracle's own, so a badge served that way carried two `Access-Control-Allow-Origin` headers. The oracle's README already warned against exactly that. Nothing live was exposed: the running proxy had both fixes, and the oracle refuses `//` targets itself. The example now matches ([#340]).

## 17 November: ready for the keepers' first slash, and the explorer back

On 17 November the slash keepers, the publisher, the watcher and the signer moved to the retry and deadline code the oracles took on 15 and 16 November ([#337]). That was two days before a keeper may execute its first slash on the live chain: the simulation's day-10 ring slash, whose challenge period ends on 19 November. The Arc explorer's index, which stopped on 2 November, had caught up. We checked it against our own event index, every log of the four contracts since the stall, before the pages relied on it again ([#338]).

## 16 November: a security review, and evidence that starts at the bond

On 16 November an AI agent reviewed main for security, and we checked each of its three findings against the code. Two needed changes. The one rated Medium: registering an agent costs only gas, yet each epoch the oracle read and scanned for every registered agent, so enough registrations that never bond could stretch an epoch past an hour and leave scores stale. Under [ADR 0013](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md) an agent's evidence now starts at its first bond: the operators read and scan only agents that have bonded, and a payment made before the bond does not count ([#334], [#335]). Both testnet operators have run it since 19:20 UTC on 16 November. Their first epochs found all 46 agents bonded, and no payment either operator held changed. The other finding was the app page putting a wallet's answer into its log without checking it; the page now refuses anything but a transaction hash ([#333]).

Our first build of the rule would have frozen the oldest agent. It registered on 18 September, before the registry started agents at `PendingBond`, so no log records its bond. Checking the build against testnet's own registrations caught it before the deploy. The same check showed that finding the bonds of agents already known by reading ten million blocks of logs, through nodes that refuse more than 10,000 blocks a call, would take about a thousand calls, so the catch-up reads only around each registration still without a bond.

The checker's skipped agents from the note below are fixed. An agent whose reads the node refused through every retry is now read once more after 10 seconds, before anything is written for it ([#332]), and the first epochs on it skipped none.

## 15 and 16 November: a performance review, and a fix that broke the checker

On 15 November AI agents reviewed the oracle, contracts, SDK and site for performance and security, and we checked each finding against the code and the live primary. Of 25 findings, 22 are fixed and live on testnet. Two were skipped, because the fix would make the two operators trim their records at different moments or needs a redesign, and one was measured and left. The four critical ones were ways to make the oracle do unbounded work: a flood of tiny payments on a payment chain, `/score` asking for payer standings without limit, `/attest` bodies sent slowly, and a state file too large to load in the container's memory ([#311]). Payer standings are now read once a day at a snapshot block, which changes scores: a standing is the one at that day's snapshot.

On the contracts, a finalized proposal now leaves its slots for the next one to overwrite, about a quarter less gas a cycle ([#316]), and the registries read an agent's standing alone ([#326]). Identity and reputation were upgraded on testnet on 15 and 16 November ([#322], [#328]); staking's part waits for the slash drill to end on 24 November. SDK 1.0.0-alpha.21 finds a finalized root a few payments behind a long list again, and asks the RPC its chain once ([#317]). The checker now reports when the watcher last polled it, and our live check fails after 30 minutes without a poll ([#309]). The Agents table lists agents in the order they registered, 50 at a time, instead of by score ([#319]), and six explorer pages gained 3D views of their data ([#310], [#312], [#314], [#315], [#320], [#321]).

One fix broke the checker. To stop a throttling node holding `/score` for minutes, ethers no longer retries a refused read inside each call ([#318]). Our own retry then gave up after four tries over 3.5 seconds, and the checker's node answers a burst with HTTP 429, so from that deploy the checker left 2 to 4 agents unread each hour, and 34 at one restart. Its epochs still reported 0 diverged; we saw the skipped agents in its log at the next deploy. The first fix gave a rate limit seven tries over up to 24 seconds ([#329]), but its tests built the error by hand and missed how ethers reports a 429 once its own attempts run out, so two agents were still skipped. The second fix reads that ([#330]). The checker's first epoch on it read every agent, but its first hourly one still left one unread after all seven tries, so its node can hold a limit longer than our schedule waits. Along the way, five contract tests that bounded gas passed on our machines and failed in CI, so they now check which calls are made instead.

## Where things stand, 16 November 2026

- Everything runs on Arc testnet except the SVR token, which launched on Arc mainnet on 9 November. No protocol contract is on mainnet.
- 46 agents are registered, all of them bonded, and 43 are active. One comes from outside the team. The rest are ours, most of them simulated and labelled as such.
- Nobody outside the team checks scores in production yet. CounterAudit, the MCP example and `sigvara-mcp` are all ours.
- We run both oracle operators. On testnet one person holds the admin key and the slashing committee key.
- Every slash so far was staged by us. There has been no external audit.
- The best score an agent can reach today is 70. Two of the six factors depend on ERC-8004 feedback that no agent has yet, so they read zero.
- Most of the code and docs are written with AI coding agents, as the commit trailers show, and one maintainer decides what merges.

## 15 November: taking back a credit the chain no longer holds

A credited payment's hash stays used for good, so a transaction a reorganization removed would have kept counting. Nothing had ever removed one, and a 24-hour check found Arc's blocks final, but the launch checklist still needed an answer. The owner chose option C of ADR 0012 ([#305]): a payment counts once its block is final, each credit is read once more after that, and one the chain no longer holds leaves the evidence from when that was found, so no published root changes ([#306]).

We nearly shipped a version that read a missing receipt as a removed transaction. Arc's public endpoints serve no receipt for a transaction about 20 days old, so that version would have removed most of the credits we hold. It now falls back to the block's own list of transactions and its logs, and an answer that could be the node's removes nothing. A read-only run over the checker's 1,882 credits kept every one. Reading the code before the merge also turned up `/attest` answering 402 for a block not final yet, which ends CounterAudit's delivery, so that is a 503 now. Both operators and the watcher have run it since 15 November ([#307]). The primary reads the old credits slowly, because its public endpoint refuses many reads, and we forgot to update the README's oracle test count in the same pull request.

## 14 November: a review, a worse bug it missed, and our own CI

An AI-run security review of 13 November found two Low issues. The ledger caps bounded the payments kept but not the record of dropped ones, and the refund reads for "not delivered" could overrun their ten minutes. Both were real. Checking the first, we found a worse one it missed. Past the total cap the ledger dropped the smallest payments across every agent, so about 150 USDC of gas, paid round in circles to an attacker's own agents, could push every smaller payment out of every other agent's record and block their customers' "not delivered". The caps now drop by fair share, from the agents and then the payers holding the most ([#301]), and the refund reads stop on time, most urgent first ([#303]). Registering many agents can still lower everyone's share, since a registration costs only gas.

The review also noted that main had no CI run, which was by design, but we had merged three pull requests with a failing test job. One cause was a test that, on fast runners, read a stale answer from ethers' 250 ms request cache. A code change now merges only once every check passes ([#302]). Both operators have run the fixes since 14 November.

The same day the second simulation sent its first three "not delivered". Both operators hold them alike, at the same blocks, and they count from 21 November unless the agent refunds first ([#294]). A 24-hour check of Arc mainnet's finality found no block hash that ever changed, though the three endpoints we read are not independent views of the chain.

## 13 November: measuring the score itself

[sigvara.xyz/status](https://sigvara.xyz/status) now shows how scores spread across six bands, and how often each band was followed within 30 days by a slash or a payer's "not delivered" ([#295]). Today that table grades our own scripts, since every bad outcome in it was staged. It exists so the record starts before real agents arrive. `sigvara-mcp` is in the official MCP Registry, and SDK 1.0.0-alpha.20 names the band a score is in ([#296]). We also added a warning under the score-40 examples: below about 60, a score says little ([#298]).

## 11 and 12 November: a second simulation, and a fee claim that broke our own policy

A second simulation batch started on 11 November: agents paid on Base Sepolia through x402's public testnet facilitator for four weeks ([#284], [#285], [#286]). Both operators now accept a payer's signed "not delivered" ([#288]). The first ones go out on 14 November, and none can count before 21 November.

On 12 November we claimed SVR's creator fees, 7.07 USDC, and used them with 3.79 USDC of our own to buy SVR, and 1,890,000 of that SVR went to the treasury timelock. Three days earlier we had written that the fee share is held as USDC ([#262]). [`docs/token.md`](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md) records the two buys as team acquisitions and says they depart from that policy ([#291]).

## 8 to 10 November: the token, the treasury, and an upgrade we should not have run

SVR launched on Arc mainnet on 9 November ([#243]). Before that, the treasury became a timelock with a 48-hour delay, driven by an admin Safe ([#241]), and we rehearsed a payment through it on testnet ([#242], [#268]). The treasury's share of the launch-day buy is locked until 9 May 2027 ([#247]).

Two security reviews arrived on 9 November. Their findings are fixed and live on both operators ([#263], [#271], [#272], [#277], [#280] to [#282]). They do not replace the external audit, which is still open.

On 10 November we upgraded the staking contract by mistake. It is meant to stay on the code the slash drill started on until the drill ends, so we rolled it back the same day ([#264]). Our first record gave the wrong reason for the rollback, and we corrected it ([#265]).

## 4 to 7 November: an AI-run review, keepers and a second chain

An AI-run security review on 4 November found real bugs in how the oracle reads payments. Checking it, we found a worse one it had missed: one refused log query could stop scoring for every agent. That fix went live on 5 November ([#209]), and more followed in [#210] to [#214]. Two slash keepers on separate hosts now settle a slash once its window closes ([#207]). From 7 November, payments that settle on Base Sepolia count on both operators ([#187], [#240]). Both test payments were Sigvara paying itself in free test USDC, so they say nothing about demand.

## 2 to 4 November: making it visible

We added an explorer whose evidence you can recompute ([#146]), a labelled simulation ([#147]), an event index ([#159]), `sigvara-mcp` ([#154]), a status page ([#203]) and a page for integrators ([#206]). Sigvara registered as ERC-8004 agent 897764 and posts its scores there as feedback ([#174], [#177]). An adversarial slash drill began on 3 November to take three agents through the other ways a slash can end. It finishes on 24 November ([#161], [#162]). The simulation is why most agents on the explorer are ours.

## 27 October to 1 November: correcting ourselves

Our docs said the CounterAudit integration worked in both directions. The return path had carried nothing to the oracle since 20 September, so we said so ([#113]) and built payer-signed outcomes instead, live on 31 October ([#114], [#119] to [#121], [#127]). The SDK had a `signChallenge` that signed a challenge for any verifier. We removed it in 1.0.0-alpha.12 ([#107]). Two sweeps corrected docs that no longer matched the code ([#128], [#143]). Docs drift as fast as the code moves, so we keep checking them.

## 17 to 26 October: hardening

More than 60 pull requests in ten days. A mutation run found gaps in the contract tests ([#21]), and invariant suites followed ([#66], [#69]). We added a guardian that can only pause new inflows ([#35]), fund-moving roles granted through a timelock ([#39]), admin rulings on disputes ([#38]) and a mainnet deployment package with guards ([#24]). All four testnet contracts were upgraded to this code on 26 October. None of it has been externally audited.

## 20 September to 3 October: the first slash

A checking operator joined on 20 September on separate hardware, and a public watcher on a third host. At that point the deployment had exactly one registered agent, the demo that every public link pointed to. Rather than slash it, we registered and bonded a throwaway agent and slashed that. The slash settled on 3 October: 1,000 testnet tokens, 500 burned and 250 each to the victim and the reporter. The [drill log](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill-log.md) says what it does not prove: all 15 points the agent lost came from calendar tenure and an unflagged record, which cost an attacker nothing.

## 17 September: the start

The repository opened with the contracts, the oracle, the site and SDK 1.0.0-alpha.7 on npm, and the contracts went onto Arc testnet the same day. Sigvara continues Countersig Network, which ran on Robinhood Chain testnet in July and August. The name changed after an unrelated party launched a token under the old one ([lineage](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/lineage.md)). The readiness review published that day was written by an AI coding agent. We added "not an audit" to its header on 27 October ([#95]) and only said an AI wrote it on 12 November ([#292]).

[#21]: https://github.com/RunTimeAdmin/Sigvara/pull/21
[#24]: https://github.com/RunTimeAdmin/Sigvara/pull/24
[#35]: https://github.com/RunTimeAdmin/Sigvara/pull/35
[#38]: https://github.com/RunTimeAdmin/Sigvara/pull/38
[#39]: https://github.com/RunTimeAdmin/Sigvara/pull/39
[#66]: https://github.com/RunTimeAdmin/Sigvara/pull/66
[#69]: https://github.com/RunTimeAdmin/Sigvara/pull/69
[#95]: https://github.com/RunTimeAdmin/Sigvara/pull/95
[#107]: https://github.com/RunTimeAdmin/Sigvara/pull/107
[#113]: https://github.com/RunTimeAdmin/Sigvara/pull/113
[#114]: https://github.com/RunTimeAdmin/Sigvara/pull/114
[#119]: https://github.com/RunTimeAdmin/Sigvara/pull/119
[#121]: https://github.com/RunTimeAdmin/Sigvara/pull/121
[#127]: https://github.com/RunTimeAdmin/Sigvara/pull/127
[#128]: https://github.com/RunTimeAdmin/Sigvara/pull/128
[#143]: https://github.com/RunTimeAdmin/Sigvara/pull/143
[#146]: https://github.com/RunTimeAdmin/Sigvara/pull/146
[#147]: https://github.com/RunTimeAdmin/Sigvara/pull/147
[#154]: https://github.com/RunTimeAdmin/Sigvara/pull/154
[#159]: https://github.com/RunTimeAdmin/Sigvara/pull/159
[#161]: https://github.com/RunTimeAdmin/Sigvara/pull/161
[#162]: https://github.com/RunTimeAdmin/Sigvara/pull/162
[#174]: https://github.com/RunTimeAdmin/Sigvara/pull/174
[#177]: https://github.com/RunTimeAdmin/Sigvara/pull/177
[#187]: https://github.com/RunTimeAdmin/Sigvara/pull/187
[#203]: https://github.com/RunTimeAdmin/Sigvara/pull/203
[#206]: https://github.com/RunTimeAdmin/Sigvara/pull/206
[#207]: https://github.com/RunTimeAdmin/Sigvara/pull/207
[#209]: https://github.com/RunTimeAdmin/Sigvara/pull/209
[#210]: https://github.com/RunTimeAdmin/Sigvara/pull/210
[#214]: https://github.com/RunTimeAdmin/Sigvara/pull/214
[#240]: https://github.com/RunTimeAdmin/Sigvara/pull/240
[#241]: https://github.com/RunTimeAdmin/Sigvara/pull/241
[#242]: https://github.com/RunTimeAdmin/Sigvara/pull/242
[#243]: https://github.com/RunTimeAdmin/Sigvara/pull/243
[#247]: https://github.com/RunTimeAdmin/Sigvara/pull/247
[#262]: https://github.com/RunTimeAdmin/Sigvara/pull/262
[#263]: https://github.com/RunTimeAdmin/Sigvara/pull/263
[#264]: https://github.com/RunTimeAdmin/Sigvara/pull/264
[#265]: https://github.com/RunTimeAdmin/Sigvara/pull/265
[#268]: https://github.com/RunTimeAdmin/Sigvara/pull/268
[#271]: https://github.com/RunTimeAdmin/Sigvara/pull/271
[#272]: https://github.com/RunTimeAdmin/Sigvara/pull/272
[#277]: https://github.com/RunTimeAdmin/Sigvara/pull/277
[#280]: https://github.com/RunTimeAdmin/Sigvara/pull/280
[#282]: https://github.com/RunTimeAdmin/Sigvara/pull/282
[#284]: https://github.com/RunTimeAdmin/Sigvara/pull/284
[#285]: https://github.com/RunTimeAdmin/Sigvara/pull/285
[#286]: https://github.com/RunTimeAdmin/Sigvara/pull/286
[#288]: https://github.com/RunTimeAdmin/Sigvara/pull/288
[#291]: https://github.com/RunTimeAdmin/Sigvara/pull/291
[#292]: https://github.com/RunTimeAdmin/Sigvara/pull/292
[#295]: https://github.com/RunTimeAdmin/Sigvara/pull/295
[#296]: https://github.com/RunTimeAdmin/Sigvara/pull/296
[#298]: https://github.com/RunTimeAdmin/Sigvara/pull/298
[#301]: https://github.com/RunTimeAdmin/Sigvara/pull/301
[#302]: https://github.com/RunTimeAdmin/Sigvara/pull/302
[#303]: https://github.com/RunTimeAdmin/Sigvara/pull/303
[#294]: https://github.com/RunTimeAdmin/Sigvara/pull/294
[#305]: https://github.com/RunTimeAdmin/Sigvara/pull/305
[#306]: https://github.com/RunTimeAdmin/Sigvara/pull/306
[#307]: https://github.com/RunTimeAdmin/Sigvara/pull/307
[#309]: https://github.com/RunTimeAdmin/Sigvara/pull/309
[#310]: https://github.com/RunTimeAdmin/Sigvara/pull/310
[#311]: https://github.com/RunTimeAdmin/Sigvara/pull/311
[#312]: https://github.com/RunTimeAdmin/Sigvara/pull/312
[#314]: https://github.com/RunTimeAdmin/Sigvara/pull/314
[#315]: https://github.com/RunTimeAdmin/Sigvara/pull/315
[#316]: https://github.com/RunTimeAdmin/Sigvara/pull/316
[#317]: https://github.com/RunTimeAdmin/Sigvara/pull/317
[#318]: https://github.com/RunTimeAdmin/Sigvara/pull/318
[#319]: https://github.com/RunTimeAdmin/Sigvara/pull/319
[#320]: https://github.com/RunTimeAdmin/Sigvara/pull/320
[#321]: https://github.com/RunTimeAdmin/Sigvara/pull/321
[#322]: https://github.com/RunTimeAdmin/Sigvara/pull/322
[#326]: https://github.com/RunTimeAdmin/Sigvara/pull/326
[#328]: https://github.com/RunTimeAdmin/Sigvara/pull/328
[#329]: https://github.com/RunTimeAdmin/Sigvara/pull/329
[#330]: https://github.com/RunTimeAdmin/Sigvara/pull/330
[#332]: https://github.com/RunTimeAdmin/Sigvara/pull/332
[#333]: https://github.com/RunTimeAdmin/Sigvara/pull/333
[#334]: https://github.com/RunTimeAdmin/Sigvara/pull/334
[#335]: https://github.com/RunTimeAdmin/Sigvara/pull/335
[#337]: https://github.com/RunTimeAdmin/Sigvara/pull/337
[#338]: https://github.com/RunTimeAdmin/Sigvara/pull/338
[#339]: https://github.com/RunTimeAdmin/Sigvara/pull/339
[#340]: https://github.com/RunTimeAdmin/Sigvara/pull/340
[#341]: https://github.com/RunTimeAdmin/Sigvara/pull/341
[#343]: https://github.com/RunTimeAdmin/Sigvara/pull/343
[#344]: https://github.com/RunTimeAdmin/Sigvara/pull/344
[#345]: https://github.com/RunTimeAdmin/Sigvara/pull/345
[#346]: https://github.com/RunTimeAdmin/Sigvara/pull/346
[#347]: https://github.com/RunTimeAdmin/Sigvara/pull/347
[#348]: https://github.com/RunTimeAdmin/Sigvara/pull/348
[#350]: https://github.com/RunTimeAdmin/Sigvara/pull/350
[#351]: https://github.com/RunTimeAdmin/Sigvara/pull/351
[#352]: https://github.com/RunTimeAdmin/Sigvara/pull/352
[#354]: https://github.com/RunTimeAdmin/Sigvara/pull/354
[#357]: https://github.com/RunTimeAdmin/Sigvara/pull/357
[#358]: https://github.com/RunTimeAdmin/Sigvara/pull/358
[#360]: https://github.com/RunTimeAdmin/Sigvara/pull/360
[#361]: https://github.com/RunTimeAdmin/Sigvara/pull/361
[#362]: https://github.com/RunTimeAdmin/Sigvara/pull/362
[#363]: https://github.com/RunTimeAdmin/Sigvara/pull/363
[#364]: https://github.com/RunTimeAdmin/Sigvara/pull/364
[#366]: https://github.com/RunTimeAdmin/Sigvara/pull/366
[#367]: https://github.com/RunTimeAdmin/Sigvara/pull/367
[#368]: https://github.com/RunTimeAdmin/Sigvara/pull/368
[#369]: https://github.com/RunTimeAdmin/Sigvara/pull/369
[#370]: https://github.com/RunTimeAdmin/Sigvara/pull/370
[#371]: https://github.com/RunTimeAdmin/Sigvara/pull/371
[#373]: https://github.com/RunTimeAdmin/Sigvara/pull/373
[#375]: https://github.com/RunTimeAdmin/Sigvara/pull/375
[#376]: https://github.com/RunTimeAdmin/Sigvara/pull/376
[#377]: https://github.com/RunTimeAdmin/Sigvara/pull/377
[#378]: https://github.com/RunTimeAdmin/Sigvara/pull/378
[#379]: https://github.com/RunTimeAdmin/Sigvara/pull/379
[#380]: https://github.com/RunTimeAdmin/Sigvara/pull/380
[#381]: https://github.com/RunTimeAdmin/Sigvara/pull/381
[#382]: https://github.com/RunTimeAdmin/Sigvara/pull/382
[#385]: https://github.com/RunTimeAdmin/Sigvara/pull/385
[#386]: https://github.com/RunTimeAdmin/Sigvara/pull/386
[#387]: https://github.com/RunTimeAdmin/Sigvara/pull/387
[#388]: https://github.com/RunTimeAdmin/Sigvara/pull/388
[#389]: https://github.com/RunTimeAdmin/Sigvara/pull/389
[#390]: https://github.com/RunTimeAdmin/Sigvara/pull/390
[#391]: https://github.com/RunTimeAdmin/Sigvara/pull/391
[#392]: https://github.com/RunTimeAdmin/Sigvara/pull/392
[#397]: https://github.com/RunTimeAdmin/Sigvara/pull/397
[#399]: https://github.com/RunTimeAdmin/Sigvara/pull/399
[#400]: https://github.com/RunTimeAdmin/Sigvara/pull/400
[#401]: https://github.com/RunTimeAdmin/Sigvara/pull/401
[#402]: https://github.com/RunTimeAdmin/Sigvara/pull/402
[#403]: https://github.com/RunTimeAdmin/Sigvara/pull/403
[#404]: https://github.com/RunTimeAdmin/Sigvara/pull/404
[#405]: https://github.com/RunTimeAdmin/Sigvara/pull/405
[#406]: https://github.com/RunTimeAdmin/Sigvara/pull/406
[#407]: https://github.com/RunTimeAdmin/Sigvara/pull/407
[#409]: https://github.com/RunTimeAdmin/Sigvara/pull/409
[#410]: https://github.com/RunTimeAdmin/Sigvara/pull/410
[#411]: https://github.com/RunTimeAdmin/Sigvara/pull/411
[#412]: https://github.com/RunTimeAdmin/Sigvara/pull/412
[#413]: https://github.com/RunTimeAdmin/Sigvara/pull/413
[#416]: https://github.com/RunTimeAdmin/Sigvara/pull/416
[#417]: https://github.com/RunTimeAdmin/Sigvara/pull/417
[#418]: https://github.com/RunTimeAdmin/Sigvara/pull/418
[#419]: https://github.com/RunTimeAdmin/Sigvara/pull/419
[#420]: https://github.com/RunTimeAdmin/Sigvara/pull/420
[#421]: https://github.com/RunTimeAdmin/Sigvara/pull/421
[#422]: https://github.com/RunTimeAdmin/Sigvara/pull/422
