# Signoff record: TTIHP27a layout at 15 ns (66.7 MHz)

This record covers protocol behaviour, pin-level regression, post-route
timing and electrical violations for one layout:

| | |
| --- | --- |
| Branch / commit | `main` at `726cfa0` (PR #6; later docs-only commits leave `src/` unchanged) |
| CI runs | `gds` run 50099548698 (gds, gl_test, precheck pass); `test` run 50099548685 |
| Flow | LibreLane 3.1.0rc1 via `TinyTapeout/tt-gds-action@ttihp27a`, IHP `ihp-sg13cmos5l`, 6x2 tiles |
| Die | 1289.28 x 313.74 um |
| Reports kept | `sta-reports` artifact of that run (90 days) |

Any other layout must be signed off again.

## 1. Protocol behaviour

Two decoder behaviours did not match the documentation. Both were fixed in
`src/interface/command_decoder.sv`, not documented around. The behaviour is
described in `docs/info.md`.

| Case | Before | Now |
| --- | --- | --- |
| Command sent while the final reply byte waits (e.g. CLEAR_GEMM with `TX_READY=0` on the ID reply) | Executed, ERROR=0 | Discarded, ERROR=1, pending byte kept on `uo_out` |
| READ_C sent while busy, host stalls past run completion | Mix of old and new C, ERROR=1 | 32 x `0xFF` (each element `0xFFFF`, BF16 NaN), ERROR=1 |
| READ_C_ELEMENT opcode while busy, index after completion | Real element, ERROR=0 | `0xFFFF`, ERROR=1 |

A reply lasts until the host has accepted its last byte (state `S_TX`, the
hand-over cycle, or a byte pending in `tx_byte_interface`). Reads are
judged when the opcode arrives. The cost is one extra flop (`rd_busy`).

## 2. Pin-level regression

`test/test.py` and `test/test_protocol.py` drive only the TT pins, so they
run unchanged on RTL and on the routed netlist.

| Run | Result |
| --- | --- |
| RTL, CI `test` job (run 50099548685) | 28/28 |
| Routed netlist of this layout, CI `gl_test` | 28/28 |

The gate-level job uses functional cell models with unit delay. It shows
that the netlist matches the RTL, not that it meets timing; timing is in
section 3.

## 3. Post-route timing at 15 ns

- `CLOCK_PERIOD` = 15 ns (66.7 MHz), matching `clock_hz: 66666667` in
  `info.yaml`. The Tiny Tapeout GPIO pads, not the logic, set this limit.
- Place and route use `src/pnr.sdc`: the default TT constraints with
  tighter repair targets (`set_max_fanout 6`, `set_max_transition 2.0`,
  `set_max_capacitance 0.25`). Signoff STA uses `src/signoff.sdc`, an
  unmodified copy of the default constraints (slow-corner limits 2.507 ns
  slew, 0.300 pF cap).

| Corner | Setup WS (ns) | Hold WS (ns) | Setup / hold violations | Max slew | Max cap | Max fanout |
| --- | ---: | ---: | :---: | ---: | ---: | ---: |
| `nom_slow_1p08V_125C` | +2.730 | +0.649 | 0 / 0 | 4 | 5 | 0 |
| `nom_typ_1p20V_25C` | +7.255 | +0.309 | 0 / 0 | 0 | 5 | 0 |
| `nom_fast_1p32V_m40C` | +9.842 | +0.094 | 0 / 0 | 0 | 5 | 0 |

Setup and hold close at all three corners with zero total negative slack.
The slow-corner slack implies about 12.3 ns of internal logic delay
(roughly 81 MHz), so the 15 ns target leaves margin. Setup at 15 ns is
stricter than at any slower clock, and hold does not depend on the period,
so a host may run the chip at any clock up to 66.7 MHz. Worst clock skew is
0.46 ns (setup) and -0.50 ns (hold).

Routing DRC (1,362 at the first iteration, 0 at the end), Magic DRC, LVS and
antenna (nets and pins) are all 0, and TT precheck passes.

## 4. Electrical violations

**Open on this layout.** Fanout is 0 at every corner. Moving from 4x4 to
6x2 tiles (utilization 45.7 % -> 69.5 %) brought back two classes that were
0 on the 4x4 layout:

| Class | Corner | Pin / net | Limit | Actual | Over by |
| --- | --- | --- | ---: | ---: | ---: |
| Max slew | slow | `_20927_/A` | 2.507 ns | 3.604 ns | 44 % |
| Max slew | slow | `_20916_/Y` | 2.507 ns | 3.588 ns | 43 % |
| Max slew | slow | `_25260_/D` | 2.507 ns | 3.393 ns | 35 % |
| Max slew | slow | `_16042_/Y` | 2.507 ns | 3.366 ns | 34 % |
| Max cap | all | `fanout1477/X` | 0.300 pF | 0.322 pF | 7.2 % |
| Max cap | all | `_21623_/X` | 0.300 pF | 0.305 pF | 1.8 % |
| Max cap | all | `_19831_/X` | 0.300 pF | 0.305 pF | 1.8 % |
| Max cap | all | `fanout1677/X` | 0.300 pF | 0.303 pF | 1.0 % |
| Max cap | all | `fanout718/X` | 0.300 pF | 0.302 pF | 0.8 % |

Values are slow-corner. The slew pins sit on two driver nets (`_20916_` and
`_16042_`).

What has been tried:

| Change | Run | Result |
| --- | --- | --- |
| 6x2, density 70, default PnR slew/cap (PR #5, `6be25db`) | `gds` 49654200242 | 4 slew / 5 cap, numbers as above |
| + tighter PnR limits (2.0 ns, 0.25 pF in `src/pnr.sdc`) and 30 % design-repair margins (PR #6, `726cfa0`, this layout) | `gds` 50099548698 | Identical: 4 slew / 5 cap, same pins, same slack |
| + placement density 65 (branch `pnr-slew-cap-d65`) | `gds` 49855782390 | Worse: 6 slew / 7 cap |

The violations are still open. This record is updated once a run is clean.

The one persistent failure during closure was max fanout. Antenna repair
added diodes to nets that design repair had already left at the fanout
limit, which pushed them over at signoff. Three changes in
`src/config.json` fixed it:

1. `PNR_SDC_FILE` = `src/pnr.sdc`, which repairs fanout to 6 during place
   and route, leaving headroom for antenna diodes.
2. `RUN_POST_GRT_DESIGN_REPAIR` = true.
3. `meta.substituting_steps` runs `OpenROAD.RepairDesignPostGRT` again
   right after `OpenROAD.RepairAntennas`.

`GRT_ANTENNA_REPAIR_MARGIN` and `CTS_SINK_CLUSTERING_*` were tried and had
no effect on the count.

## Implementation summary

| Metric | Value |
| --- | ---: |
| Standard-cell area (excluding fill) | 273,111 um^2 |
| Utilization | 69.5 % |
| Standard cells (excluding fill) | 19,939, of which 1,744 flip-flops, 4,523 timing-repair buffers (2,364 for hold), 393 clock buffers |
| Routed wirelength | 969,674 um |
| Reported total power estimate | 10.7 mW |

## Reproducing

```sh
pip install -r test/requirements.txt
make -C test                 # RTL: test.py + test_protocol.py
```

Gate-level results, STA and per-corner slew/cap/fanout come from the `gds`
workflow. Its annotations list the numbers above.
