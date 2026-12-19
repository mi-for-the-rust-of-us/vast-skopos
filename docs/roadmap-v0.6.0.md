# Roadmap: 0.6.0, a first draft

**Not affiliated with vast.ai.** This page collects candidates for 0.6.0, started on 2026-11-08 before
0.5.0 was released. It is a draft, not a plan yet, and not a promise: what ships is what the
[CHANGELOG](../CHANGELOG.md) says. The earlier roadmaps ([0.2.0](roadmap-v0.2.0.md),
[0.3.0](roadmap-v0.3.0.md), [0.4.0](roadmap-v0.4.0.md), [0.5.0](roadmap-v0.5.0.md)) are kept as they were
written.

## Candidates

### 1. What a box costs now, stopped boxes included

**What a rental showed (2026-11-08, an RTX 3070 Ti with a 200 GB disk, box 59725087).** The box's record
in the API (`GET /instances/{id}/`), saved while it ran and again once it was stopped:

| Field | Running | Stopped |
|---|---|---|
| `actual_status` | `running` | `exited` |
| `dph_base` (the GPU) | 0.186667 | 0.186667 |
| `storage_total_cost` (the disk: 200 GB at $0.20/GB/month over 720 h) | 0.055556 | 0.055556 |
| `dph_total` (the sum) | 0.242222 | 0.242222, unchanged |
| `instance.gpuCostPerHour` | 0.186667 | 0 |
| `instance.totalHour` | 0.242222 | 0.055556, the disk alone |

The console's Price Breakdown said the same before the rent: GPU $0.187/hr + disk $0.056/hr = $0.243/hr,
the internet billed per TB on top. So `dph_total` is the box's rental price, whatever its state, and the
`instance` object is what the box costs now. vast.ai's API reference documents neither the object's
fields nor this difference.

**What it means for `vas` 0.5.0:**

- **The burn leaves out stopped boxes,** which still cost their disk. The money line's runway is too
  long for an account that keeps stopped boxes, and the docs say so without a number.
- **`COST~` is `dph_total` times the box's age,** so it counts the GPU for every hour a box was stopped.

**The candidate:** read `instance.totalHour` (falling back to `dph_total` when it is missing or not a
number, as an undocumented field can be) for the burn, and count each stopped box's disk. The money line
would say how much of the burn is disks (`burn $0.30/h over 1 running + 2 stopped`, say).

**Open questions:**

- **Settled: the credit falls at `instance.totalHour`.** The rental's `--credit-log` curve, one row a
  minute over 1.35 h stopped, fell at $0.0555/h (least squares; $0.0553/h from end to end), the disk's
  $0.055556 within 0.1%, and went flat once the box was destroyed. The credit read before the rent
  ($19.16, to the cent) and the curve's first row ($18.8595) agree with 1.04 h running at `dph_total`.
  vast.ai's pricing page warns that storage is "typically higher for stopped instances"; not here. The
  credit falls in uneven steps (0.0006 to 0.0014 a minute), so a reading over a few minutes is noisy:
  `vas` should compare rates over the curve, not between two rows.
- `COST~`: today's rate times the age stays wrong for a box that changed state. Is there a figure for the
  cost so far (an endpoint of charges per instance), or should `COST~` say it assumes the box always ran?
- What does `instance` hold for a box `loading`, `offline` or being created? The burn's `unsure` boxes
  depend on the answer.
- `--compact`'s `dph` key: keep it as `dph_total`, and add the current rate as a key of its own?

### 2. Prices rounded as the dashboard rounds them, and a flag for the digits

**What a rental showed (2026-11-15, five RTX 5090 boxes on host 406325).** `vas` showed $0.516/h and
$0.556/h where the dashboard showed $0.517/h and $0.557/h. The API's prices are 0.5165 and 0.5565
(`vas --compact`'s `dph`). `vas` prints them with Rust's `{:.3}`, which rounds the stored `f64`, and
0.5165 is stored as 0.51649999…, so it rounds down; the dashboard rounds half up. Both are right to
$0.0005, but two figures for one box make a reader doubt both.

**Where:** every `$/H` cell goes through `{:.3}`: `price_cell` ([render.rs](../src/render.rs)) for `vas`'s
table and `vas offers`'s, `shown` ([market.rs](../src/market.rs)) and the `(was …)` and `->` of
`vas offers --watch`. `COST~` (`{:.2}`) has the same edge, at the cent.

**The candidate:**

- **Round half up on the decimal value,** not on the stored float: round the price to a few more digits
  first (or add a tiny epsilon) so 0.5165 reads 0.517, as on the dashboard. One helper for every price
  cell, the `(was …)` and `->` ones included.
- **`--digits N`, optional** (default 3, from 2 to 6) on `vas` and `vas offers`: the decimals of every
  dollar figure, `$/H`, `COST~` and the money line's alike, all rounded by the same helper. 4 shows the
  API's price exactly for the prices seen so far; below 2 would hide cents, above 6 shows float noise.
  `--compact` already prints the full value and stays as it is.

**Settled (2026-11-15):**

- The rounding fix is the candidate; `--digits` comes with it but is optional, since the fix alone makes
  `vas` and the dashboard agree and `--compact` already gives the API's exact figure.
- One flag for all dollar figures, `COST~` and the money line included.
- The range is 2 to 6; a value outside it is refused (exit code 2), as other refused values are.
- `vas offers` reads `--digits` from its config file, like its other flags, the command line's winning.
  `vas` itself has no config file and does not get one for this flag: there `--digits` is a command-line
  flag only. So `--digits 4` in the offers file shows 4 decimals in `vas offers` and 3 in `vas`; the help
  text of `--digits` says so.
- **To document when it ships:** the range (2 to 6, default 3) and that catch, in the help text,
  [the reference](reference.md) (both commands' flags), [the FAQ](FAQ.md) (why `vas` and the dashboard
  once differed by $0.001, and what `--digits` changes), and [the skill](../skills/vas/SKILL.md), so an
  agent does not expect the offers file's `--digits` to reach `vas`.

### 3. What `vas offers` sees, against the dashboard's search

**What a rental showed (2026-12-19, five RTX 5090 boxes being rented).** The offers on the dashboard were
not the offers `vas offers` listed, which [the 2026-12-05/06 post-mortem](dogfooding/2026-12-06-training-weekend-post-mortem.md#3-the-renting-jungle-as-lived)
had already met ("offers `vas offers` returns do not show on the dashboard at all"). The dashboard's own
search, copied from the browser's network panel, is the same public endpoint `vas` uses,
`GET /api/v0/bundles/?q=<JSON>`, on `cloud.vast.ai` rather than `console.vast.ai`:

```json
{"cpu_arch": {"in": ["amd64", "arm64"]}, "gpu_name": {"in": ["RTX 5090"]},
 "disk_space": {"gte": 50}, "allocated_storage": 50, "duration": {"gte": 604800},
 "rentable": {"eq": true}, "verified": {"eq": true}, "cpu_ram": {"gte": 16384},
 "inet_down": {"gte": 150}, "inet_up": {"gte": 150}, "direct_port_count": {"gte": 8},
 "reliability2": {"gte": 0.98}, "num_gpus": {"in": [1]}, "type": "ask",
 "cuda_max_good": {"gte": "13"}, "image_tag": {"eq": "vastai/pytorch:@vastai-automatic-tag"},
 "order": [["dph_total", "asc"], ["total_flops", "asc"]],
 "sort_option": {"0": ["dph_total", "asc"], "1": ["total_flops", "asc"]},
 "limit": 64, "resource_type": "gpu"}
```

**Finding 1, measured: most of it is a filter `vas` already has.**
`vas offers --gpu "RTX 5090" --num-gpus 1 --disk 50 --min-days 7 --verified --inet-up 150 --inet-down 150
--reliability 0.98 --cuda 13` sends the same constraints, and `--disk 50` sends the same
`allocated_storage`, so the price is the same: the 18 machines both answers held had identical `dph_total`.
What `vas` cannot say yet: `cpu_ram` (16 GB), `direct_port_count` (8), `cpu_arch`, `image_tag` (the
template), and a second sort key (`total_flops` after the price). `vas` also sends `type: "on-demand"` and
`rented: false` where the dashboard sends `type: "ask"`; whether that changes the answer is not known.
The dashboard's filters are strict (7 days, 0.98, 8 ports, 150 Mbit/s each way), so a `vas offers` without
them shows many offers the dashboard hides.

**Finding 2, to confirm: one search does not return the same machines twice.** The dashboard's query, sent
twice two seconds apart, returned about 50 machines each time, **25 of them different**; the cheapest
offer of one answer ($0.494/h) was missing from the next. The market does not turn over half its offers
in two seconds, so each answer looks like a different subset of a larger pool. If it holds, "the dashboard
does not show what `vas offers` shows" is mostly not about filters: both see a sample, and a different one
at each look, which would also explain offers "gone by the time" the dashboard is reached. Further
searches were refused (connection reset) after about ten in a few minutes, so the measure stopped there.

**To confirm, after the rental and at a polite pace** (one search every 25 s, as `vas offers --watch`
already keeps to): the dashboard's query five times, then once with a large `limit`. Recorded: machines
per answer, their union, how many appear in every answer, how often each of the ten cheapest of the union
was seen, and whether one large answer holds the union. The same for `vas offers`' own query.

**The candidates, in order, all read-only:**

- **If finding 2 holds, the pool rather than one look.** `vas offers --watch` already records each look
  ([market.rs](../src/market.rs)); its table could show the union of the recent looks, with how many
  looks saw each machine, so the cheapest offers stop depending on which sample one search drew.
- **`vas offers --from-url '<URL>'`:** replay exactly a search copied from the dashboard (its `q`, whatever
  filters and template were chosen), rather than a fixed `--dashboard` preset that would have to guess
  the dashboard's defaults. `vas` re-checks every field it knows, as it does today, and says which ones
  it sends unchecked (such as `image_tag`).
- **The four missing filters as flags** (`--cpu-ram`, `--ports`, `--cpu-arch`, `--image`), so an offers
  config file can hold the dashboard's search.

This is the ground a later `vas rent` would stand on (the post-mortem's
[section 4](dogfooding/2026-12-06-training-weekend-post-mortem.md#4-towards-automatic-renting)): an
automatic rental is only as good as the offers it can see.

### 4. The candidates 0.5.0 did not take

From [the 0.4.0 roadmap](roadmap-v0.4.0.md#candidates-for-later), unchanged: `LIMIT W` as an early warning;
a history of the boxes seen; a count of the offers a filter hid; and, still open from 0.2.0, a text
interface for the watch and a quiet watch, a measured upload, and a process's share of the GPU. (Its
"storage cost of stopped boxes" is candidate 1 above, now measured.)

### Still open from earlier versions

These are to be seen at a rental when they turn up, as listed in the [0.5.0 plan](roadmap-v0.5.0.md#not-in-050):
`UNREACHABLE` and the direct-route fallback on a real refusing proxy; `100%?` on an idle box; the
`<575`-style mark on a board below its reference; note 4 of the 2026-10-23 report.
