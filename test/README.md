# Testbench

cocotb tests for `tt_um_apex_bf16_systolic`. `tb.v` wraps the design,
`test.py` holds the full-chip tests, `test_protocol.py` the pin-level
protocol edge-case and reset tests (both run by `make`, 28 tests in all),
`gemm_protocol.py` is the host protocol and tiling library shared with the
demo-board runner in `../host`, and `bf16_model.py` is the bit-exact BF16
reference every result is checked against.

- `mac/`: standalone test of the BF16 MAC unit (`bf16_mac_seq`)
- `prep/`: standalone self-checking test of `data_prep_unit`
- `test_model_xcheck.py`: `bf16_model.py` against an independent float64 reference
- `report/`: traced runs that regenerate `../docs/TEST_REPORT.md`

## Running

RTL simulation (full chip, `test.py` + `test_protocol.py`):

```sh
make -B
```

MAC unit (22,800 vectors, including NaN, inf and subnormals):

```sh
cd mac && make -B
```

Data prep unit and model cross-check:

```sh
make -C prep
python -m pytest -q test_model_xcheck.py
```

Gate-level simulation (CI does this in the `gl_test` job; the cell models
come from `$PDK_ROOT/ihp-sg13cmos5l`): harden the project, copy the netlist from
`../runs/wokwi/final/pnl/tt_um_apex_bf16_systolic.pnl.v` to
`gate_level_netlist.v`, then run:

```sh
make -B GATES=yes
```

## Viewing waveforms

```sh
gtkwave tb.fst tb.gtkw
```
