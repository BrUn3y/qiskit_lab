# Built-in Experiment Validation

These checks cover the built-in local workflows, not arbitrary QASM circuits or
IBM Quantum hardware. Dependency installation may require network access; after
that, the commands below run locally without IBM credentials. Do not add
`--hardware`, `--backend`, or `doctor --online`.

## Reproduce Offline

From the repository root, record the checkout revision and the output of
`doctor` alongside the exact commands and original receipts:

```sh
git rev-parse HEAD
uv sync --locked
uv run --locked qiskit-lab doctor
out=artifacts/dam/validation
uv run --locked qiskit-lab execute --example bell --shots 4096 --output-dir "$out"
uv run --locked qiskit-lab execute --example ghz --qubits 5 --shots 4096 --output-dir "$out"
uv run --locked qiskit-lab execute --example grover --shots 4096 --output-dir "$out"
uv run --locked qiskit-lab execute --example deutsch-jozsa --qubits 3 --shots 4096 --output-dir "$out"
uv run --locked qiskit-lab qaoa --request 'QAOA Max-Cut on a 5-node graph' --shots 4096 --output-dir "$out"
uv run --locked qiskit-lab chsh --shots 8192 --seed 42 --output-dir "$out"
```

Each run prints JSON. Use its `artifacts` directory to find `receipt.json`
(`experiment.json` for QAOA) and open `report_path` when rendering succeeds.
All three commands accept 1–100,000 shots (default 1024); for CHSH this is per
configuration. Match the observed shot totals to the commands. All examples use the
[Qiskit bit-string convention](https://quantum.cloud.ibm.com/docs/en/guides/bit-ordering):
the rightmost bit is classical bit 0. These circuits measure `q[i]` into `c[i]`;
Deutsch–Jozsa does not measure its ancilla.

## Circuit Examples

| Experiment | Implemented circuit and ideal result | Compare with sampled counts |
| --- | --- | --- |
| Bell | Two qubits. Apply `H(0)` and `CX(0,1)` to prepare Phi+ = (`\|00⟩` + `\|11⟩`)/√2. | Only `00` and `11`, each with probability 1/2. |
| GHZ | `--qubits n` (2–20, default 3). Apply `H(0)` and CNOTs from qubit 0 to every other qubit to prepare (`\|0…0⟩` + `\|1…1⟩`)/√2. | Only the all-zero and all-one strings of length `n`, each with probability 1/2. |
| Grover | Fixed two-qubit search. Prepare the uniform superposition, phase-mark `11` with `CZ`, and apply one diffusion step. For one marked item out of four, one iteration is exact. | Every ideal shot gives `11`. This example does not expose other marked items, oracles, or search sizes. |
| Deutsch–Jozsa | `--qubits n` (2–20, default 3) includes an ancilla at `q[n-1]`. Prepare the ancilla in minus and the inputs in plus, apply the fixed balanced oracle `f(x)=x_0` by CNOT from `q[0]` to the ancilla, then apply Hadamards to the inputs. Phase kickback leaves input `q[0]` as 1 and the others as 0 after the final Hadamards. | All shots are `01` for the command above: `n-2` zeros followed by `1`, without the ancilla bit. A nonzero input result is the balanced outcome for this oracle; no constant or arbitrary oracle is selectable. |

`--qubits` does not resize Bell or Grover. For Bell and GHZ the ideal count of
either outcome is binomial with mean `shots/2` and standard deviation
`sqrt(shots)/2`; a finite run need not split exactly 50/50. These Z-basis counts
check correlated outcomes, not coherence or entanglement. The incoherent mixture
of the same two strings has the same histogram, as does the coherent minus
state. The statevector test checks the simulator's relative phase and amplitudes
up to global phase; it is not a measurement of a prepared device state.
Entanglement claims about a device need additional measurements (for example,
complementary bases in a suitable witness or tomography) and their own assumptions.

## QAOA Max-Cut

The experimental engine supports unweighted, undirected graphs of 2–8 nodes.
The request can specify a node count and pairs such as `(0,1) (1,2)`; endpoints
are zero-based, reversed/duplicate edges collapse, and self-loops are ignored.
Without usable edge pairs it uses a ring (one edge for two nodes); the command
above uses a 5-cycle. Start in the uniform superposition, apply one cost layer
(`RZZ(-gamma)` per edge) and one mixer layer (`RX(2*beta)` per node), then
measure. The p=1 grid evaluates 17 `gamma` values in `[0, pi]` and 13 `beta`
values in `[0, pi/2]`, evenly spaced and including endpoints. It optimizes the
ideal statevector expectation, then samples the selected distribution with
NumPy's multinomial sampler. It is not a continuous or general-purpose optimizer.

Score a bitstring by counting edges whose endpoints differ; node 0 is the
rightmost bit. For the example, check that:

- `exact_cut` is **4**. The classical reference scores all `2^node_count`
  assignments; an odd cycle cannot cut all five edges, and `00101` cuts four.
- `expected_cut` is **3.75** to floating-point precision. The [p=1 Max-Cut
  expectation for triangle-free graphs](https://arxiv.org/abs/1706.02998) gives
  `5/2 + (5/2) sin(4 beta) sin(gamma) cos(gamma)` on this 2-regular cycle. It
  reaches 3.75 on the implemented grid at `gamma=pi/4`, `beta=pi/8`, among
  equivalent maximizers. No particular tied grid point is required.
- `approximation_ratio` is **0.9375**, i.e. `expected_cut / exact_cut`, not the
  best sampled cut divided by the optimum or the fraction of optimal samples.
- `best_cut` scores `best_bitstring`, the best **observed** partition, ranked
  by cut, then frequency, then smallest bitstring. It cannot exceed 4 and can
  be lower if the sample misses all optima. A count-weighted mean cut is a
  finite-shot estimate, distinct from `expected_cut`. Neither a sampled optimum
  nor this exact classical comparison demonstrates a quantum speedup.

## CHSH

The local workflow prepares Phi+ and uses `RY(-2 theta)` then Z to measure
`cos(2 theta) Z + sin(2 theta) X`. Alice is qubit 0 and Bob is qubit 1, so the
bits are Bob–Alice; 0 maps to +1 and 1 to −1. `--alice-a`, `--alice-a-prime`,
`--bob-b`, and `--bob-b-prime` take finite basis angles in radians. The defaults
are `0`, `pi/4`, `pi/8`, `3*pi/8`, respectively. The ideal correlator is
`E(theta_A, theta_B) = cos(2*(theta_A-theta_B))`; the recorded signs give
`S = E(ab) - E(ab') + E(a'b) + E(a'b')` and default `chsh_ideal = 2*sqrt(2)`.

- `--shots` is per configuration, so the recipe yields four histograms of 8192
  shots each. In label order `ab`, `ab'`, `a'b`, `a'b'`, recompute each observed
  correlator as `(n00 + n11 - n01 - n10)/n`, then apply the recorded signs to
  recover `chsh_value`. It should be near, not equal to, the ideal value.
- The nonnegative root `--seed` defaults to 42. One `SeedSequence.spawn` call
  derives a separate pseudorandom stream for each configuration; the ordered
  `sampling.configuration_seeds` and each row's `configuration_seed` record
  that provenance. Counts alone cannot verify independence.
- The two-sided 95% Hoeffding interval for S uses radius
  `sqrt(2*ln(40)*sum_i(1/n_i))` around the estimate, clipped to `[-4,4]`.
  `observed_violation` means `abs(chsh_value) > 2`;
  `statistically_supported_violation` requires the whole interval above 2 or
  below −2. The separately reported standard errors describe shot noise only.
  The intervals assume independent shots within and across configurations,
  fixed distributions and settings with no optional stopping or post-selection,
  and repeated labels representing the same observable for CHSH interpretation.
  They do not cover drift, readout bias or other systematic errors.

## Evidence and Provenance

- All recipes use `backend: local_statevector_simulator` and `hardware: false`.
  `execute` uses Qiskit's `StatevectorSampler` with seed 42; QAOA uses a fixed
  CLI seed of 42 for sampling, not for its grid. CHSH uses `StatevectorSampler`
  with the spawned seeds and records `noise_model.type: ideal_statevector`.
  Re-run in the same locked environment to compare counts and science, not
  run IDs, paths or timestamps. Cross-version random results are not guaranteed.
- Keep `schema_version`, `receipt_type`, `run_id`, `status`, timing fields,
  `shots`, `seed`, `versions`, and the original circuit exports. The receipts
  record Qiskit and IBM Runtime SDK versions; CHSH also records NumPy. `doctor`
  captures Python and NumPy for all runs. Read `comparison_metadata` (per row
  for CHSH) for the circuit identity and measurement mapping. Keep QAOA graph,
  parameters and trace, and CHSH settings, signs, per-row counts and seeds.
  Where requested and observed shots differ, use observed counts for statistics.
- Ideal theory is a prediction; local counts are simulated observations without
  calibrated noise. An offline `report --input` is labelled
  `report_source: imported_receipt_not_verified_online`. Its claims and any
  missing provenance remain unverified. Actual hardware observations require
  separate IBM evidence (e.g. job ID, backend, terminal status and returned
  counts). Neither these simulations nor imported receipts establish a noisy
  hardware result or a loophole-free Bell test. See the [receipt contract](receipts.md).

## Regression Checks and Independent Review

```sh
uv run --locked pytest -q tests/test_quantum.py tests/test_experiment_engine.py \
  tests/test_chsh.py tests/test_chsh_reporting.py tests/test_sampling.py
```

- [`test_quantum.py`](../tests/test_quantum.py) checks built-in counts,
  circuit/report artifacts, the Bell/GHZ statevectors, and the analytic 5-cycle
  QAOA reference. [`test_experiment_engine.py`](../tests/test_experiment_engine.py)
  checks the classical comparison and sampled ranking, including missed optima.
- [`test_chsh.py`](../tests/test_chsh.py) checks ideal parity against analytic
  expectations and exercises seeded execution. [`test_sampling.py`](../tests/test_sampling.py)
  checks stream provenance and repeatability; [`test_chsh_reporting.py`](../tests/test_chsh_reporting.py)
  checks count-derived statistics and confidence coverage by exact enumeration.

**Independent technical review: pending.** A Qiskit-familiar reviewer other than
the author should rerun the recipes, check the circuit conventions and analytic
references, and audit the claims against the receipts and statistical assumptions.
Record the reviewer, reviewed commit SHA, commands/environment, scope, and each
actionable finding with its disposition (fixed with a reference, deferred with
an issue, or rejected with rationale). No independently reviewed revision or
findings have been recorded yet.
