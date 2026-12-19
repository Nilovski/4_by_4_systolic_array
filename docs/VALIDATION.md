# Validation and reproducibility

This record covers the 4x4 BF16 output-stationary systolic array
`tt_um_apex_bf16_systolic`. It separates implementation-flow results,
functional checks of the RTL and of the routed gate-level netlist, and the
design history that led to the current architecture. It does not report
fabricated-silicon measurements, and the gate-level simulation is not a
timing (SDF) simulation.

## Fixed hardware and build record

The reference implementation for this document is branch `main`,
commit `726cfa0`, built for the Tiny Tapeout IHP shuttle TTIHP27a
(`ihp-sg13cmos5l`, 6x2 tiles). Later docs-only commits leave `src/`
unchanged.

Source hashes (SHA-256) at that commit:

```text
2a32ae4b93bcf1c19f4afa321b6899711c3117c8a31b1b960cbe980a6f3588de  info.yaml
d2efbea08e528cc4a85091c6fabd4e0dd0b05ef31b25a05c55cb9079171a3dc2  src/config.json
9c0a56a6fa66211ed43bee5896ce7fe8a69dc0831a0d0cedb2c2c759b93bff94  src/pnr.sdc
bd080e472f9c1134a0f13bd3e770ee866242d564bef2e76a80be74d1afc07a4c  src/signoff.sdc
4238ab84d75eaf3b0e7935a150dc11bc7dae552dc5a6d34fd3016dd8ecea53f7  src/compute/bf16_adder.sv   (reference only, not in the build)
9134e9e15a0309a1796f57d234934edc77bb668bf773c2ecdaa14cfa0bf2dc21  src/compute/bf16_mac_seq.sv
622860015de4682bf4235192d567b5cc874e52a75f62761c5afea4e7a0046172  src/compute/bf16_multiplier.sv   (reference only, not in the build)
86f79c8e6712a47821cfbd553c6dd471786b629d2137b0db51e0d2be26f30c02  src/compute/pe_row_engine.sv
2b4717201276e67704bb3b1e815dccab5a849bbe0e38d4cf0abab307bd195ce3  src/compute/systolic_array.sv
e3a0a7199ed0bad31c38776d16e3fe4f9537c7a6b767fe97882dfc243330833f  src/compute/systolic_pe.sv
addc508b627cf289afa0e02b142be847553f5c8a42e558e9ab6dc944b6348f0e  src/control/gemm_controller.sv
23bf9e2beb9021c97c0bcf49a4e5974834c12ed418d185cdd9454907964550ce  src/interface/command_decoder.sv
06dff5e2be0d49046fd5e511f7b33996400b67cd9fa19267f9a67a97e3734213  src/interface/rx_byte_interface.sv
32f23b71e07369b6e38e8a9bed2063cae24c398089af0a6f2943f09fa5876984  src/interface/status_register.sv
9454de7ce174da598012a5c5041aafab5e1c5b53fa3e284be7e995eef9e95584  src/interface/tx_byte_interface.sv
1818cbed3c8d7f1536672701a56bd4fea76ff6c4d6eae114799f4d2e267eac04  src/output/result_mux.sv
3ed0747c58b6b91d2d12cc529da92ce918498935ff9274af041356dfcb82951a  src/prep/data_prep_unit.sv
9221b4288a028dece2d664e780c7472c5f438073b6f055bae5dfa83392ff8602  src/tt_um_apex_bf16_systolic.sv
```

| Check | Recorded result | Evidence |
| --- | --- | --- |
| GDS implementation | Passed | [GDS run 50099548698](https://github.com/Nilovski/8_by_8_systolic_array/actions/runs/50099548698) |
| Tiny Tapeout precheck (DRC and layout checks) | Passed | same run, `precheck` job |
| Gate-level regression (`test.py` + `test_protocol.py` on the routed netlist) | 28 of 28 passed | same run, `gl_test` job |
| RTL full-chip regression (28 tests) and BF16 MAC unit regression | Passed | [Test run 50099548685](https://github.com/Nilovski/8_by_8_systolic_array/actions/runs/50099548685) |

The RTL and gate-level jobs run the same pin-level cocotb suites. The
gate-level job uses functional standard-cell models with unit delays; it
checks the netlist's logic, not its timing. The CI summaries are printed
as run notices by `scripts/ci_summary.py`.

Tools: Icarus Verilog, cocotb 2.1.0, pytest 8.4.2, Python 3.11 in CI;
LibreLane 3.1.0rc1 through `TinyTapeout/tt-gds-action@ttihp27a`, PDK
`ihp-sg13cmos5l`.

### Implementation metrics

Values are taken from the final metrics of the GDS run above. Per-corner
timing and the electrical-violation status are in [SIGNOFF.md](SIGNOFF.md).

| Metric | Recorded value |
| --- | ---: |
| Clock-period constraint | 15 ns (66.7 MHz) |
| Die (6x2 tiles) | 1289.28 x 313.74 um |
| Standard-cell area (excluding fill) | 273,111 um^2 |
| Utilization | 69.5 % |
| Standard cells (excluding fill) | 19,939, of which 1,744 flip-flops, 4,523 timing-repair buffers (2,364 for hold) |
| Worst setup slack | +2.730 ns at `nom_slow_1p08V_125C`; +7.255 ns typical; +9.842 ns fast |
| Worst hold slack | +0.094 ns at `nom_fast_1p32V_m40C`; 0 hold violations at every corner |
| Worst clock skew (setup / hold) | 0.462 ns / -0.503 ns |
| Max slew violations | 4, slow corner only (open, see SIGNOFF.md) |
| Max capacitance violations | 5 at every corner (open, see SIGNOFF.md) |
| Max fanout violations | 0 at every corner |
| Routing DRC errors | 0 at the end (1,362 at the first iteration) |
| Magic DRC, LVS, antenna errors | 0 each |
| Routed wirelength | 969,674 um |
| Reported total power estimate | 10.7 mW |

The slow-corner slack implies about 12.3 ns of internal logic delay (roughly 81 MHz). The
clock is held at 15 ns because the
[Tiny Tapeout GPIO specification](https://tinytapeout.com/specs/gpio/)
rates the pads at 66 MHz input and 33 MHz output. The protocol is fully
handshaked, so the host may run the chip at any clock up to 66.7 MHz.

Earlier builds of the same RTL targeted SKY130 (`ttsky26d`, 6x2 tiles, 10
to 50 MHz) and GF180; their records are in the git history of this file and
of `SIGNOFF.md`.

## Functional verification

### Reference model

`test/bf16_model.py` is an integer-only, bit-exact model of the chip's
arithmetic. Format: 1 sign, 8 exponent (bias 127), 7 mantissa bits.

- Subnormal inputs read as zero; results below the normal range flush to
  signed zero.
- Round to nearest, ties to even, after the multiply and again after the add.
- Any NaN input, inf x 0 and inf - inf give the quiet NaN `0x7FC0`.
- Overflow gives signed infinity; x + (-x) = +0.
- A matrix element is the chain `acc = add(acc, mul(a, b))` over k = 0..K-1,
  starting from +0, in the order the array accumulates.

Every functional check below compares the hardware against this model
bit for bit, not within a tolerance.

### BF16 MAC unit (`test/mac`)

`bf16_mac_seq` is the multi-cycle multiply-accumulate shared by each row of
PEs. It is tested on its own against `mac()` in the model.

| Test | Stimulus | Result |
| --- | --- | --- |
| `test_specials` | 20 special values (+-0, subnormals, +-1, 2, values just above 1 and below 2, +-largest and +-smallest normal, +-inf, quiet and signalling NaN) for acc and a, every third of them for b: 2,800 cases | pass (RTL) |
| `test_random` | 20,000 random (acc, a, b): 10 % special values, 30 % exponents in 120..134 (many ties and near-cancellations), 60 % uniform bit patterns | pass (RTL) |

Measured worst-case latency over all vectors: **27 clock cycles** from
`go` to `done`. This sets the beat length (below).

### Full-chip regression (`test/test.py`)

All tests drive the chip only through its pins, with the same byte
protocol a real host uses (`test/gemm_protocol.py`).

| Test | What it checks | RTL | Gate-level |
| --- | --- | --- | --- |
| `test_id` | ID reply 0xA8 | pass | pass |
| `test_identity` | I x B = B, and STATUS done, A_loaded, B_loaded and result_valid after the run | pass | pass |
| `test_plan_cases` | A x I = A, I x B = B, and all ones gives all 4.0 | pass | pass |
| `test_random` | 20 random 4x4 products, values uniform in +-8 | pass | pass |
| `test_accumulate` | CLEAR_GEMM then GEMM equals one product with K = 8 | pass | pass |
| `test_rerun_without_reload` | A second CLEAR_GEMM without reloading gives the same C; GEMM doubles it | pass | pass |
| `test_read_element` | READ_C_ELEMENT for indices 0, 5, 10, 15 | pass | pass |
| `test_unknown_opcode_sets_error` | An unknown byte sets STATUS error; reading STATUS clears it | pass | pass |
| `test_specials` | inf x 2 = inf, inf x 0 = NaN, NaN input, overflow to inf (3e38 x 2 + 3e38 x 2), subnormal input read as 0 | pass | pass |
| `test_cancellation` | x + (-x) = +0, and sums that cancel to a few low bits (several normalize steps) | pass | pass |
| `test_status_bits_and_busy` | STATUS after reset, after each load, mid-run and after the run; a LOAD during a run is swallowed, sets error and leaves A intact; BUSY and DONE pins | pass | pass |
| `test_ena_low_ignores_input` | No reply while `ena` is low; `uio_oe` = 0b00111010 | pass | pass |
| `test_read_c_slow_host` | READ_C with a host that waits 9 cycles before taking each of the 32 bytes | pass | pass |
| `test_tiled_matmul` | Host-tiled 8x8 x 8x8 and 5x9 x 9x6 products, bit-exact with the model | pass | pass |

### Protocol and reset regression (`test/test_protocol.py`)

14 more pin-level tests, run with `test.py` in the same RTL and gate-level
jobs (14 + 14 = 28).

| Test | What it checks | RTL | Gate-level |
| --- | --- | --- | --- |
| `test_cmd_during_stalled_id_reply` | CLEAR_GEMM (then every other opcode) sent while the ID byte waits on `uo_out` is discarded, sets error, and the byte stays | pass | pass |
| `test_cmd_at_every_reply_offset` | A stray opcode at each cycle offset from the reply request through hand-over and the pending period is discarded and sets error | pass | pass |
| `test_cmd_during_stalled_last_read_byte` | GEMM while the last READ_C / READ_C_ELEMENT byte waits is discarded: C unchanged, no run | pass | pass |
| `test_cmd_mid_reply_slow_host` | A run attempt in the middle of a slow READ_C is discarded, so the 32 bytes are one consistent C | pass | pass |
| `test_read_c_while_busy_across_completion` | READ_C sent while busy returns 32 x `0xFF` even if the run finishes during the reply | pass | pass |
| `test_read_c_while_busy_fast_host` | Same, host collects at full speed | pass | pass |
| `test_read_element_index_after_completion` | READ_C_ELEMENT opcode while busy, index after the run ends: `0xFFFF`, error | pass | pass |
| `test_read_element_index_while_busy` | READ_C_ELEMENT fully while busy: `0xFFFF`, error | pass | pass |
| `test_read_after_completion_no_error` | Reads after DONE return C with no error | pass | pass |
| `test_read_element_out_of_range` | Index >= 16 sets error, the index wraps and the stream stays in sync | pass | pass |
| `test_run_and_load_while_busy` | GEMM/CLEAR_GEMM/LOAD while busy: ignored or swallowed, error set, operands intact | pass | pass |
| `test_reset_power_on_state` | After reset every pin and register is known and cleared (no X on the netlist) | pass | pass |
| `test_reset_mid_run_with_pending_reply` | Reset during a run with a reply pending clears everything | pass | pass |
| `test_reset_mid_load` | Reset in the middle of a LOAD clears everything | pass | pass |

### Beat timing check

The array advances one systolic step per 128-cycle beat. In each beat a
row's MAC visits its 4 PEs: at most 4 x (27 + 2) + 1 = 117 cycles, so the
beat leaves 11 cycles of margin. `gemm_controller` contains a
simulation-only assertion that fails if any row engine is still busy when
the next beat (or the end of the run) arrives. It did not fire in any
RTL run. A 4x4 run is 10 beats, about 1,283 cycles (about 19.2 us at 66.7 MHz).

## Design history

The first BF16 version (branch `bf16-full-plan` of
[Nilovski/4x4_test](https://github.com/Nilovski/4x4_test)) placed a
combinational BF16 multiplier and adder in every PE. It passed its RTL
tests but did not complete implementation:

| Attempt | Tiles | Outcome |
| --- | --- | --- |
| Combinational BF16 PEs | 6x2 | Placement utilization 95 %, did not fit |
| Combinational BF16 PEs, density 70, 50 ns clock | 8x2 | Detailed routing ended at 110,281 violations after about 5 h ([run 40406305890](https://github.com/Nilovski/4x4_test/actions/runs/40406305890)) |
| Shared multi-cycle MAC per row (this design) | 6x2 | Passed GDS, precheck and gate-level tests (SKY130); now 6x2 tiles on IHP |

These attempts were on SKY130. Synthesised with the same SKY130 HD cells (area-only mapping, typical
corner), the combinational version is about 140,000 um^2 and this design
about 83,000 um^2. A multi-cycle MAC in every PE would save little,
because its registers and steering logic cost about as much as the
combinational datapath; sharing one MAC per row is what reduced the area.

## Known limits

- 4x4, not 8x8: an 8x8 BF16 array with 64-entry operand buffers would need
  roughly the full 8x2 area before routing. Larger products are tiled by the
  host (`gemm_protocol.matmul`), and the tiled result is still bit-exact
  with the model because the K-blocks accumulate on chip.
- No subnormal support (flush to zero), one NaN encoding, no exception flags.
- About 19.2 us per 4x4 product at 66.7 MHz.
- No silicon measurement, no SDF-annotated timing simulation, no formal
  proof.

## Reproducing the repository checks

Use a fixed checkout and record `git rev-parse HEAD`. With Python 3.11,
Icarus Verilog and GNU Make:

```sh
python -m pip install -r test/requirements.txt
cd test
make clean && make
python -m cocotb_tools.check_results results.xml
cd mac
make clean && make
python -m cocotb_tools.check_results results.xml
cd ..
make -C prep                                  # data_prep_unit, 10 configurations
python -m pytest -q test_model_xcheck.py      # bf16_model vs float64
```

For implementation results, keep the GDS workflow URL, the commit and the
`GDS_logs` artifact of that run; Actions artifacts expire. Rebuilding the
same RTL does not guarantee identical placement, routing or timing numbers.
