# Post-mortem of a training weekend, 2026-12-05/06 — five RTX 5090s for askesis's Me49

A short note to feed the next releases. Five boxes rented on 2026-12-05 around 16:00 CET, four training runs chained
on each, then an on-box readout and a self-stop; ~22-23 h per box. Facts below were read on the boxes
(`nvidia-smi`, the runs' own logs) and in askesis's rental record; times are the boxes' clocks (UTC).

## 1. The power cap is real, binding, and worth about 7 % between 450 and 550 W

Every box drew exactly its limit (500.00 W cap, 499.9 W drawn) at 99-100 % GPU: the cap, not the workload, set
the clock. Training speed is one ordinary 10-epoch stage (training plus two checks on a 966-row held subset, ~2 min each for O and ~45 s for AR; the full evaluations excluded), two workloads (O: masked
diffusion, AR: causal):

| box | host (machine) | cap / default | SM clock | O stage | AR stage | $/h | $ per O stage |
|---|---|---|---|---|---|---|---|
| E, Idaho | 564477 (139003) | **550** / 575 W | 2460 MHz | **35:01** | **31:29** | 0.556 | 0.325 |
| D, South Korea | 406325 (155260) | 500 / 600 W | 2355 MHz | 36:55 | 32:51 | 0.503 | **0.309** |
| A, South Korea | 406325 (143408) | 500 / 600 W | 2377 MHz | 36:58 | 32:45 | 0.503 | **0.310** |
| B, South Korea | 406325 (155800) | 500 / 600 W | 2332 MHz | 37:15 | 33:07 | 0.543 | 0.337 |
| C, Serbia | 309775 (158375) | **450** / 600 W | 2235 MHz | 37:35 | 34:07 | 0.603 | 0.378 |

- **The clock follows the cap** (2235 / ~2350 / 2460 MHz at 450 / 500 / 550 W). **The gain is sub-linear:** +22 %
  of power (450 → 550 W) buys ~7 % per stage (O 37:35 → 35:01, AR 34:07 → 31:29).
- **Above host noise:** the three 500 W boxes of one host differ by ~1 %; the 450 W and 550 W boxes sit outside that
  band. AR was more sensitive to the cap than O (4.2 % slower at 450 W against 1.7 %).
- **Confounded:** one box per cap at 450 and 550 W, each with its own CPU, driver (610 / 595 against 580) and PCIe
  width (E: ×8). Only the 500 W trio is a clean comparison.
- **The fastest box is not the cheapest work.** Per unit of training, the 500 W boxes at $0.503/h won (A, D:
  $0.31 per O stage); the fastest (E) came third, the slowest and dearest (C) last, 22 % above A/D.
- **The CPU shows in evaluations:** the full-eval phases (decode on the GPU, checking on the CPU) took 51:35 on E
  (16 cores), 54:05 on C (12), 56:24 on A (8). C trains slowest and evaluates faster than A.
- **Two default limits for one card:** four boards report a 600 W default, E the reference 575 W. A cap is to be
  read against the board's own default (`power.default_limit`), not against 575.

Over three runs E finished 50-60 min ahead of the others (it started 2-4 min later), about half from its cap, half from its evaluations.

## 2. A preflight upload measure can be 5-10× below the real push

askesis's preflight failed four boxes on the uplink (4.45 / 4.79 / 2.13 / 3.33 MB/s against a 5 MB/s floor); they
were launched on Éric's call. Every checkpoint push then went fast: A pushed 0.88 GB and verified it in 39 s (~23
MB/s), E in 28 s (~31 MB/s). A single-stream timed upload is not what a multi-stream push to Hugging Face gets.
This revisits 2026-10-16's item 4 (advertised `inet_up` vs measured): the measure itself must match the client.

## 3. The renting jungle, as lived

- Some offers of the shortlist (`vas offers`, 15:00 UTC) were **gone** by the time Éric reached the dashboard; others
  **could not be rented**; some offers `vas offers` returns **do not show on the dashboard at all**.
- Box C flapped between "Open" and "Connecting" on the dashboard for minutes while its job trained normally
  (`remote.sh status`: epoch 1 done at 0h05m). The dashboard's state is not the box's state.

## 4. Towards automatic renting

Scoping alone does not close the loop: the offers worth having are the ones that vanish in the minute a person
spends finding them. Questions before any code, since `vas` is **read-only by design** (a read-only key, no
write endpoint called):

1. **A separate, explicit write path.** A second key with Instances Write only, a command of its own (`vas rent`),
   never reachable from the read-only commands; the read-only key stays the default.
2. **What it rents.** The saved shortlist filters, plus: a price ceiling, a count (`--n 5`), a minimum power cap
   (`gpu_max_power` from the listing, ≥ 550 W for instance), a budget guard against the credit runway, and
   `--dry-run` printing exactly the offers it would take.
3. **Verify after renting, from the card.** The listing's `gpu_max_power` is not known to always be the enforced
   limit (0.4 notes); a rented box is read at once (`vas --ssh`: power limit, default, clock, driver) and reported
   against the request. Destroying a box that misses it stays a person's decision.
4. **Rank by cost per unit of work, not by price or speed.** Section 1's last column: price ÷ measured speed. A
   per-GPU table of measured stage times (from past rentals, `vas` keeping them) would let `vas offers` sort by
   expected $ per run.

## Candidates for the next release

- `vas offers`: show `gpu_max_power` against the board default, and a `$/work` column once a speed table exists.
- `vas --ssh`: a cap line read against the board's own default (`500/600W`), already half there in `POWER`.
- A measured upload that matches a multi-stream push, or a note that single-stream numbers understate it.
- `vas rent` behind its own key, `--dry-run` first, with the post-rent card check (section 4).
