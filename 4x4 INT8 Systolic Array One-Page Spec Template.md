# 4x4 INT8 Systolic Array: Spec Template

*Fill in every bracketed field before writing the golden model or RTL. Defaults are suggestions; change them, but record the change here first. Version: \[0.1\] | Date: \[2026-12-13\] | Author: \[Matthew Ofina\]*

## 1. Purpose and scope

Computes C = A × B for two 4×4 signed INT8 matrices. **In scope:** one matrix multiply per operation, saturating accumulation, start/done handshake. **Out of scope:** \[e.g. matrices larger than 4×4, unsigned mode, bias or activation functions, multi-operation accumulation\].

## 2. Parameters

| Name | Default | Notes |
| --- | --- | --- |
| N | 4 | Array dimension |
| DATA\_W | 8 | Signed input width |
| ACC\_W | 16 | Signed, saturating. Max product sum is 4 × 16384 = 65536, so overflow is reachable and testable |
| LATENCY | \[decide\] | Cycles from start to done. An output-stationary array with input skew is roughly 10 cycles; fix the exact number once designed and never let it vary |

## 3. Interface

Single clock `clk`, synchronous active-low reset `rst_n`. All signals sampled on the rising edge.

| Signal | Dir | Width | Description |
| --- | --- | --- | --- |
| `start` | in | 1 | One-cycle pulse; operands must be stable on this cycle |
| `a_in` | in | N×N×DATA\_W | Matrix A, row-major, element \[0\]\[0\] in the least significant bits |
| `b_in` | in | N×N×DATA\_W | Matrix B, same packing |
| `busy` | out | 1 | High from the cycle after `start` until `done` |
| `done` | out | 1 | One-cycle pulse when `c_out` is valid |
| `c_out` | out | N×N×ACC\_W | Matrix C, row-major, held stable until the next `start` or reset |

*Interface choice: \[parallel ports as above / AXI-Stream / registers\]. Reason: \[one line\].*

## 4. Functional behaviour

- **Arithmetic:** C\[i\]\[j\] = sat( Σ over k of A\[i\]\[k\] × B\[k\]\[j\] ), all values two's complement signed.
- **Saturation:** results clamp to \[-32768, 32767\] (for ACC\_W = 16). Clamp \[after the full sum / at every accumulation step\]: decide once, because the two give different answers on some inputs.
- **Dataflow:** \[output-stationary / weight-stationary\]. Inputs are skewed by \[row/column index\] cycles.
- **Back-to-back operations:** a new `start` is \[accepted on the cycle `done` is high / only after `done`\]. Throughput target: \[one operation every X cycles\].

## 5. Reset and illegal usage

| Condition | Required behaviour |
| --- | --- |
| Reset asserted at any time | Abort in progress, clear all state, `busy` and `done` low within \[1\] cycle, `c_out` = \[0 / unchanged\] |
| `start` while `busy` | \[Ignored with no corruption / queued / error flag\]. Choose one |
| Inputs change while `busy` | Ignored; operands are captured on `start` |
| `start` in the cycle after reset release | \[Accepted / ignored\] |

## 6. Timing summary

- `done` asserts exactly LATENCY cycles after `start`.
- `busy` is high continuously from start+1 through `done`.
- `done` is never high when idle, and is never high for more than one cycle.
- `c_out` is stable from `done` until the next `start` or reset.

*These four lines become your SVA checks, so write them precisely.*

## 7. Hand-computed examples

Compute these yourself before trusting the model.

| # | A | B | Expected C |
| --- | --- | --- | --- |
| 1 | Identity matrix | B\[i\]\[j\] = 4i + j + 1 (1 to 16, row-major) | Equals B |
| 2 | All ones | All ones | Every element 4 |
| 3 | All -128 | All -128 | Every sum is 65536, so every element saturates to 32767 |
| 4 | \{\{1 2 0 -1\}, \{0 1 -2 3\}, \{2 -1 1 0\}, \{-3 0 1 1\}\} | \{\{1 0 3 -1\}, \{3 1 0 2\}, \{-1 2 1 0\}, \{0 -2 1 1\}\} | \{\{7 4 1 -2\}, \{5 -9 1 5\}, \{-2 1 5 -4\}, \{-4 0 -4 4\}\} |
| 5 | \{\{127 0 -128 1\}, \{0 127 0 -1\}, \{1 1 1 1\}, \{-128 127 0 0\}\} | \{\{1 0 127 0\}, \{0 1 -1 127\}, \{1 0 0 -1\}, \{0 127 2 0\}\} | \{\{-1 127 16131 128\}, \{0 0 -129 16129\}, \{2 128 128 126\}, \{-128 128 -16383 16129\}\} |

## 8. Requirement IDs

Give each requirement a tag so tests, coverage, and the bug table can refer to it.

| ID | Requirement | Verified by |
| --- | --- | --- |
| R1 | Correct product for all signed INT8 inputs | Scoreboard |
| R2 | Saturation per section 4 | Scoreboard, directed test |
| R3 | Latency fixed at LATENCY | SVA |
| R4 | Back-to-back operations correct | Scoreboard, SVA |
| R5 | Reset clears state mid-operation | Directed test, SVA |
| R6 | Illegal `start` handled per section 5 | Directed test, SVA |
| R7 | \[add your own\] | \[ \] |

## 9. Open questions and revision log

| Date | Question or change | Decision |
| --- | --- | --- |
| \[ \] | \[e.g. is `c_out` cleared on reset?\] | \[ \] |

*Rule: if the spec changes, update the golden model, RTL, tests, and this page in the same commit.*
