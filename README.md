> **Experimental only. Not a product.**
>
> Do not use wallet integrations on this GitHub. STP remains a clown. [DISCLAIMER.md](DISCLAIMER.md)

# Kaspa Pong on Testnet-10

> **Experimental. Not advice. Not a pin. Not a storm result.** tKAS has no value.

Intentions are good. The thought process is questionable.

Fermi, 30 November 2026.

This note does not add a row to [tn-master](https://github.com/STP-KAS/tn-master) or to [kaspa-master-file](https://github.com/STP-KAS/kaspa-master-file). Pong is a game client. A storm row is a different record. Nothing here is a TPS figure. Testnet-10 already carries ordinary traffic inside any network-wide count, and this window was not used as one.

Certainty labels are the tn-master ones. **A** means the sentence was measured here, or it is in the named file. **B** means the same shape was read and not re-checked against the binary byte for byte. **C** means a recommendation.

## Pins

| What | Pin |
| --- | --- |
| tn-master `main` | [`f132448d0c`](https://github.com/STP-KAS/tn-master/commit/f132448d0c) (16 Nov 2026) |
| kaspa-master-file `main` | [`c22dd36f64`](https://github.com/STP-KAS/kaspa-master-file/commit/c22dd36f64) (15 Nov 2026) |
| Kaspa Pong tag `v2.0.0-alpha.2` | [`e838415`](https://github.com/freshair18/kaspa-pong/commit/e83841530f971fb1a2747dc9dc44caf65d16bc7a) |
| Binary that ran | Windows release zip for that tag. Its signed-line schema is not the logger in the tag file. See the fee section. |
| Probe answer | kaspad 2.1.0, UTXO index present, full accepted-chain API |

The tag file and the zip are not treated as the same bytes. Where they differ, the log from the zip is what ran.

## Why Pong is a TN10 test

A paddle move, a ball contact, the start, and settlement are L1 covenant transactions. The client is therefore a live user of two tn-master rules.

Sent is not accepted. A node ack is handoff. A client's own wait is one observer. A phase line, a journal write, and a second node are different facts. Network-unique acceptance is a later chain count. This note does not have that count.

A dapp that must live through congestion can raise its fee and keep a hard cap. That advice is optional. Pong's tag file calls `fee_sompi` a cap. The measured network price was the floor the client already uses, 100 sompi per priority-mass unit. This was not a busy mempool and not a storm.

The result that mattered was narrower. The client can create a queue, take a reservation, record a lobby, and still never submit the start.

## Method

Testnet-10 only. The tag default, if `network` is omitted, is `mainnet`. Every launch passed `testnet-10`. Mainnet was not started.

Play and the submits used one public Testnet-10 Borsh endpoint. The desk's own TN10 kaspad was still receiving the UTXO set. It was probed. It was not used for submits.

Two wallets. Host and guest were never the same key.

The non-interactive menu is line based. A blank line approves. `q` or EOF cancels. The first busy-queue choice waits for a set that is already offered. The second choice creates another set and spends again. A new host process does not resume an open offer. Later sets exist because that second choice was taken, on purpose, after the first offer was left behind.

Harness faults, recorded so they are not client findings:

- The first funding attempt submitted one input of a longer chain and paid nothing. The retry submitted the whole chain in order. Both game wallets then held a balance and could create queues.
- On this host, a redirected standard-input switch needs a file path. A file of answers cannot also supply later move keys. The later driver kept the input pipe open.
- A PowerShell driver that re-read a growing JSON log stopped draining the host pipe. The host's play loop prints one large JSON line per frame when `--json` is set, and that write blocked. A replacement driver reads both pipes continuously and does not load the whole log back on each poll.
- Dropping `--json`, and then repeating the match on a clean journal, did not make the host submit a start. The pipe stall and the lobby stall are different.

## Counts

UTC window: 30 Nov 2026, 22:26Z through 23:00Z.

Thirteen gameplay transactions were signed. Each one was acknowledged by the single broadcast node. None of them was a start, a move, or a resolve. The client logged zero `phase: accepted` lines. In the tag file that line is written for pending records whose purpose is `move` or `resolve`, not for a queue create. A missing accepted-phase line is not, by itself, proof that a create failed.

| Class | Signed | Node ack | Start / move / resolve |
| --- | ---: | ---: | ---: |
| Queue create | 9 | 9 | 0 |
| Wager reservation | 4 | 4 | 0 |
| Start | 0 | 0 | 0 |
| Same-wallet join | 0 | 0 | 0 |

No ack failed. `noack` was 0.

After a create, the client printed an invite. That print is the client's own wait on one node. After a reservation, the host journal stored a lobby session. That is the same client's book. Neither fact is a second observer, and neither is a network-unique count.

## Fees

Every create signature was the same.

| Field | Value |
| --- | --- |
| Fee | 3,599,900 sompi (0.035999 KAS on the quote screen) |
| Priority mass | 35,999 |
| Rate | 100,000 sompi per 1,000 mass |
| Relay minimum | 299,700 sompi |
| Policy | Priority |
| Logged cap | 50,000,000 sompi |
| Cap hit | false |

Check against the tag pricing shape: priority mass times the selected rate, divided by 1,000, rounded up. `ceil(35999 * 100000 / 1000) = 3599900`.

Every reservation signature was the same.

| Field | Value |
| --- | --- |
| Fee | 6,395,100 sompi (0.063951 KAS on the quote screen) |
| Priority mass | 63,951 |
| Rate | 100,000 sompi per 1,000 mass |
| Relay minimum | 5,644,400 sompi |
| Policy | Priority |
| Logged cap | 50,000,000 sompi |
| Cap hit | false |

`ceil(63951 * 100000 / 1000) = 6395100`.

Nine create fees are 32,399,100 sompi. Four reservation fees are 25,580,400 sompi. Together that is 57,979,500 sompi, which is 0.579795 KAS of fees. The create screen that was read says the new set holds 10 KAS: 5 KAS of wager backing and 5 KAS of reserve. All nine creates signed at that screen's fee.

## The lobby does not start

Three launches reached a lobby and submitted no start.

1. JSON frames, pipes drained by a reader that kept up. The host printed the lobby line "Preparing your matching wager and start." Its chain score on that frame stopped moving. Readiness went false. No second signature.
2. No JSON frames, same older journal. The journal gained another lobby session and then stopped being rewritten. The guest journal on the same endpoint kept moving.
3. Clean journals, no JSON frames. One new set on each side. The host journal's DAA field and file time froze once the lobby session existed. About 162 seconds later they were still frozen. The guest journal's DAA kept increasing the whole time. Host signatures stayed at the one create. Start submits: 0. The host error log gained nothing after the invite: no fee-cap error, no "synchronization deferred", no websocket line. The process was still alive when the driver stopped it.

**A** for those measurements.

At the tag, a fresh host offer is saved with `automatic` false. The background start requires an automatic offer, an available set, and an expected guest. These offers do not qualify. The play loop can still start a lobby, and only while its snapshot is fresh. For a lobby, fresh requires the view to be ready. Follow publishes `ready = false` when the book changes. Readiness is meant to return from the output check. In these runs the host follower stopped writing the journal at the lobby, so that later check did not get a turn we could see. **A** for the tag text. **B** for applying that text to the zip, because the zip's signed logger is already not the tag logger.

## Fee cap

Tag `Config::default` sets `fee_sompi` to 25,000,000 and `game_fee_cap` to false. `game_fee_cap` is `serde(skip)`, so a JSON file cannot turn it on. The field comment says `fee_sompi` is a cap. **A** for that file.

The release exe contains the strings `fee_cap_sompi`, `fee_cap_hit`, and `exceeds fee_sompi`. It does not contain the string `game_fee_cap`. The little-endian integers 25,000,000, 50,000,000, and 250,000,000 occur 0 times as standalone constants. The logged cap is computed. **A** for the scan.

Two JSON files were actually passed. One set `fee_sompi` to 250,000,000. One set it to 1,000. Every signed line from both reported `fee_cap_sompi` 50,000,000 and `fee_cap_hit` false. The 1,000 file still displayed 0.035999 KAS. When that quote was approved, the client signed 3,599,900 sompi and the broadcast node acknowledged it. There was no `exceeds fee_sompi` line. **A.** The file value was not the cap in the log, and the tiny file value did not stop the submit.

## Other checks

**Unsynced local node.** The command named the desk's unsynced TN10 kaspad. Candidate 0 failed at `unsynced` in 16 ms. Candidate 1 then succeeded. The summary JSON is the winner: synced, UTXO index, kaspad 2.1.0, full accepted-chain API, about 483 ms for that attempt. The summary is not a report about the node named on the command line. **A.**

**Public endpoint alone.** Synced, UTXO index, 2.1.0, full accepted-chain API, about 179 ms to ready. **A.**

**Same wallet.** Join with the host wallet against the host's own invite exited 1. The error text was `host and guest must use different wallets`. Signed 0. Submit 0. That process also logged one websocket disconnect in the same second, before the rejection. **A.**

**Retained history.** One guest logged that a queue reorg exceeded retained history, then continued, created a set, and reserved. In the tag book, the `reorgs` counter increments once per non-empty removed-hash batch during apply. It is not a count of rolled-back games. **A** for the log line and the counter's meaning in the tag file.

**Open offer.** A restarted host does not take the existing offer back. Waiting does not settle it. Creating another set does, and it spends another 10 KAS set. **A.**

## Local node, 1 December 2026

The desk Testnet-10 node was synced for this pass. The probe named that node and stayed on it: kaspad 2.1.0, UTXO index, full accepted-chain API, sink age under one second. Both fee buckets were 100 sompi. This is still one node. It is not a second observer and not a network-unique count.

A restarted host follower on that node advanced a journal whose score had been frozen since the night before. Checkpoints continued for the whole wait. While this host was only waiting, the earlier freeze did not repeat. **A.**

The guest's invitation was from the night before, so it was older than the tag's one-hour recovery window. The tag's recovery for that case is a cancel by the guest side. The client signed `cancel invitation` for 3,071,000 sompi. That fee equals the relay minimum. Priority mass was 30,710. `ceil(30710 * 100000 / 1000) = 3071000`. Logged cap 50,000,000, cap not hit, one ack. No blank-line approval was on the log before that signature. The busy-menu wait key had been sent in the same second. **A** for the signature, the fee, and the missing approval line. **B** for attributing it to that recovery branch rather than the menu key.

The next signature was a queue restore, 3,216,400 sompi, one ack, cap not hit. The set then read Available, and the session was marked recovered. **A.**

The next match reused those available sets. It did not create another 10 KAS queue. The guest reservation signed 6,435,700 sompi. Priority mass 64,357, relay minimum 5,644,400, same rate and same logged cap, cap not hit. `ceil(64357 * 100000 / 1000) = 6435700`. One ack. **A.**

That guest journal then stopped being rewritten for 120 seconds. Its session stayed at "reservation submitted." The host journal on the same node kept its checkpoints and stored no new lobby. Host signatures stayed 0. Start submits stayed 0. **A.**

A new guest process opened that same journal and signed nothing. About 20 seconds later the set was Reserved and the session was Invitation. The reservation had reached this node's book. The first guest process had stopped before it wrote that down. The waiting host had already been stopped, and a restarted host does not enter an existing lobby, so no start was signed on this pass either. **A** for the replay phases and the zero new signatures. **B** for the inclusion time relative to the host stop: the host's last checkpoint was earlier than the score where the restarted guest first showed Reserved.

During that replay the guest `reorgs` counter rose. In the tag file that counter is one step per non-empty removed-hash batch. It is not a count of rolled-back games. **A** for the tag meaning. The rise itself is **A**. It is not a headline.

## What this does not say

The fee market was quiet. The client paid the priority fee its own mass formula already produces at 100 sompi per mass, under the 50,000,000 sompi figure it logs as a cap. That is not evidence about a congested mempool.

The 30 November lobby stall is a stopped host follower after a reservation the guest had already submitted. The 1 December stall is the guest follower, on the synced local node, after its own reservation had already been acknowledged. Neither one is a fee rejection, and neither one is a missing ack on the create or the reservation. A later replay can still show the reservation in the book after the first process has stopped writing.

One node's ack is not inclusion. This note has no second-node acceptance count and no network-unique count.

Sorry for the time.

---

> **Standard disclaimer.** This GitHub, not the topic above.
>
> Intentions are good; thought process is questionable. STP remains delusional. Si vis pacem, para bellum.
>
> Intern at https://sixpack.wtf/  
> X: https://x.com/StppStp · GitHub: https://github.com/STP-KAS
