# 8-bit Thresholded Leaky ReLU (TLReLU) Circuit Design

A transistor-level implementation of a configurable, fixed-point activation function for machine learning hardware, designed in **TSMC 16 nm FinFET technology** using **Cadence Virtuoso**.

The design explores a latency-oriented datapath by replacing cascaded arithmetic with parallel, narrow-bit-width arithmetic, reusing a subtractor as a magnitude comparator, and implementing a custom hybrid-logic full adder.

**Zhiyao Zhang (Collin Zhang)** · University of Minnesota · EE 5323, Fall 2025

## Performance at a glance

| Metric | Reported result |
| :--- | ---: |
| Technology | TSMC 16 nm |
| Supply voltage | 0.8 V |
| Total transistor count | **638** |
| Combinational critical-path delay | **42.068 ps** |
| Comparator propagation delay | 35.856 ps |
| Estimated clock period with setup and safety margin | ~60 ps |
| Aggressive testbench clock period | 40 ps |
| Functional verification at 40 ps | **51 / 53 (96.23%)** |

All timing values are from the project report's schematic-level simulation or timing estimate, not measured silicon or post-layout extracted results. The 40 ps clock period was tested but was not fully passing; 60 ps is a timing-budget estimate, not a separately verified minimum passing period.

## 1. Design specification

Thresholded Leaky ReLU extends a conventional Rectified Linear Unit (ReLU) by introducing a programmable threshold and a nonzero slope below that threshold. The implemented function is:

$$
f(x,\theta)=\begin{cases}
x, & x>\theta,\\
\frac{1}{8}(x-\theta)+\theta, & x\leq\theta.
\end{cases}
$$

| Parameter | Specification |
| :--- | :--- |
| Input `x[7:0]` | Unsigned 8-bit integer, 0–255 |
| Threshold `theta[3:0]` | Unsigned 4-bit integer, 0–15 |
| Leakage slope `alpha` | Fixed at 1/8 |
| Output `f[10:0]` | Unsigned Q8.3 fixed-point word (8 integer bits, 3 fractional bits) |
| Input/output registration | D flip-flops |
| Input and clock rise/fall times | 20 ps (project specification) |
| Final combinational output load | 16-fin inverter, before output flip-flop (project specification) |

### Fixed-point arithmetic

Let $F$ be the integer represented by the 11-bit output word. The decoded value is $f=F/8$. Consequently,

$$
F=\begin{cases}
8x, & x>\theta,\\
x+7\theta, & x\leq\theta.
\end{cases}
$$

Because the slope is a power of two, the arithmetic does not require a general-purpose multiplier or divider. The bypass branch is implemented by wiring the input into the upper eight output bits and setting the three fractional bits to zero.

For example:

| Input x | Threshold θ | Decoded output f | Q8.3 output code F |
| ---: | ---: | ---: | ---: |
| 20 | 8 | 20.000 | 160 |
| 8 | 8 | 8.000 | 64 |
| 7 | 8 | 7.875 | 63 |
| 0 | 15 | 13.125 | 105 |

## 2. Datapath architecture

The proposed architecture exploits the 8-bit / 4-bit input asymmetry and parallelizes the candidate calculations to reduce the number of arithmetic stages on the critical path.

```mermaid
flowchart TD
    X["8-bit x"] --> RX["Input registers"]
    T["4-bit threshold"] --> RT["Input registers"]
    RX --> H["OR reduction of upper 4 bits"]
    RX --> S["4-bit subtractor: x low - theta"]
    RT --> S
    RT --> A["4-bit theta - 1"]
    RT --> B["4-bit theta - 2"]
    H --> C["Comparator control"]
    S --> C
    S --> M["Candidate selection"]
    A --> M
    B --> M
    M --> L["Leaky branch: Q8.3 encoding"]
    RX --> Y["Bypass branch: x shifted by 3"]
    C --> U["Output multiplexer"]
    L --> U
    Y --> U
    U --> R["11-bit output registers"]
    R --> F["Q8.3 output"]
```

*Conceptual block diagram reconstructed from the documented Virtuoso architecture; the three arithmetic chains operate concurrently.*

### 2.1 Asymmetric magnitude comparison

Write the input as an upper nibble `x[7:4]` and a lower nibble `x[3:0]`.

- If any bit in the upper nibble is high, then x is at least 16 and necessarily exceeds the 4-bit threshold.
- Otherwise, only the lower four bits need to be compared with the threshold.
- The four-bit subtractor computes `x[3:0] + ~theta + 1`. For unsigned subtraction, its carry-out indicates that the lower nibble is greater than or equal to the threshold.

The comparison control is therefore the logical OR of the upper-nibble reduction and the subtractor carry-out. Equality may select the bypass path because both mathematical branches produce exactly the same output at x = θ.

This structure avoids a full eight-bit, zero-extended comparison and shares arithmetic hardware between the comparison and leaky-output paths.

### 2.2 Parallel candidate generation

A straightforward implementation would calculate the difference and subsequently combine it with the scaled threshold, introducing serial arithmetic stages. Instead, the final design adopts a carry-select-inspired strategy:

1. Compute the four-bit difference between the low input nibble and the threshold.
2. Generate the two candidates, `theta - 1` and `theta - 2`, in parallel.
3. Use the subtractor result to select the candidate for the integer portion of the leaky output.
4. Combine it with the lower three difference bits, then select the leaky or bypass branch.

The arithmetic rationale is that, when x is strictly below θ, the difference d = x − θ lies between −15 and −1. Hence, $F=8\theta+d$ can be represented as

$$
F=8\left(\theta+\left\lfloor\frac{d}{8}\right\rfloor\right)+(d\bmod 8).
$$

| Difference d | Integer portion | Fractional bits |
| :--- | :--- | :--- |
| −15 to −9 | θ − 2 | d mod 8 |
| −8 to −1 | θ − 1 | d mod 8 |
| 0 or positive | Bypass | 000 |

The most significant bit of the four-bit *modular* subtraction result distinguishes the two negative intervals when the leaky branch is active. Candidate generation is performed before that selection becomes available, trading extra arithmetic hardware for reduced serial delay.

## 3. Transistor-level design

### 3.1 Custom hybrid-logic full adder

The four-bit ripple-carry arithmetic chains use a custom exclusive-OR / exclusive-NOR (XOR/XNOR) full adder, combining:

- Pass-transistor logic for compact internal logic networks.
- Transmission gates for signal selection and propagation.
- Complementary metal-oxide-semiconductor (CMOS) logic at selected nodes.
- Low-threshold-voltage (low-Vt) core devices on critical paths, prioritizing speed over leakage within the project's optimization objectives.

The 1-bit full adder implements:

$$
S=A\oplus B\oplus C_{in},\qquad
C_{out}=AB+C_{in}(A\oplus B).
$$

| Simulated full-adder timing arc | Propagation delay |
| :--- | ---: |
| Carry-in → Sum | 11.704 ps |
| Input A → Carry-out | 14.523 ps |

### 3.2 Registers and pipelining

The synchronized architecture registers the 8-bit input, 4-bit threshold, and 11-bit output. The circuit study considered conventional static flip-flops versus dynamic alternatives, including clocked CMOS (C²MOS) and true single-phase clocking (TSPC).

The report favors dynamic flip-flop implementations for their reduced transistor cost and delay potential. The specific final flip-flop topology and its standalone setup/hold characterization are not separately established in the report.

### 3.3 Architecture trade-offs

| Design decision | Intended benefit | Trade-off |
| :--- | :--- | :--- |
| Parallel candidate arithmetic | Shorter serial datapath | Additional arithmetic hardware |
| Four-bit subtractor reuse | Comparison and difference generation in the same block | Dependency on carry propagation |
| Hybrid full adder | Compact, fast XOR/XNOR and carry logic | Signal integrity and sizing sensitivity |
| Low-Vt devices | Faster switching | Increased leakage |
| Dynamic register strategy | Potentially lower delay and transistor count | Clocking and charge-retention constraints |

## 4. Timing characterization and functional verification

The design was evaluated through transistor-level schematic simulation in Cadence Virtuoso and the provided Python-based testbench.

### Critical-path analysis

The reported combinational critical path runs from **`x[0]` to `f[9]`**, with a measured propagation delay of **42.068 ps**. The comparator's reported delay of 35.856 ps illustrates why carry propagation and output selection are important optimization targets.

The project report estimated a clock period of approximately 60 ps after accounting for setup time and a safety margin. The project guideline defines overall synchronized latency as the number of clock cycles multiplied by the minimum passing period; the report does not independently establish a fully passing minimum period or end-to-end latency.

### Functional testbench results (40 ps)

| Test category | Passed | Failed | Total |
| :--- | ---: | ---: | ---: |
| Individual test vectors | 19 | 1 | 20 |
| Sweep test vectors | 32 | 1 | 33 |
| **Overall** | **51** | **2** | **53** |

The aggressive 40 ps test point achieves a 96.23% observed pass rate. Full functional closure at this period remains unverified.

### Reference model

The following standalone Python function expresses the intended fixed-point behavior. It is a reference for the mathematical specification, not the original transistor-level verification script.

```python
def tlrelu_q8_3(x: int, theta: int) -> int:
    """Return the unsigned 11-bit Q8.3 encoding of TLReLU."""
    if not 0 <= x <= 255 or not 0 <= theta <= 15:
        raise ValueError("Expected an 8-bit input and a 4-bit threshold.")

    return (x << 3) if x > theta else x + 7 * theta
```

## 5. Circuit debugging and optimization

During schematic development, two notable issues were investigated:

- **Missing sum and carry signals:** traced to an unintended short between the complemented carry-in net and the sum net, highlighting the importance of connectivity checks before evaluating timing.
- **Distorted output waveforms:** a sizing experiment comparing one-fin and four-fin devices demonstrated the importance of transistor drive strength and proper device sizing for waveform quality.

These experiments informed the design's balance between transistor count, propagation delay, and electrical correctness.

## 6. Tools and implementation scope

- **Cadence Virtuoso:** custom transistor-level schematic capture and simulation.
- **TSMC 16 nm process design kit (PDK):** FinFET core devices and transistor sizing.
- **Python-based testbench:** individual-vector and sweep-based functional verification.
- **Design objectives:** minimizing synchronized latency and transistor count, with timing weighted more heavily than device count in the course evaluation.

This repository documents the architecture and reported schematic-level results. The original design files, full testbench, and proprietary PDK are not included here; a complete simulation cannot be reproduced from the README alone. Layout, parasitic extraction, process-voltage-temperature corner closure, and fully passing timing characterization are outside the demonstrated results.

## 7. Potential next steps

- Resolve the two failing test cases and identify the minimum fully passing clock period.
- Characterize register clock-to-Q, setup, and hold timing under the specified loading conditions.
- Evaluate critical arcs across process, voltage, and temperature (PVT) corners.
- Compare the ripple-carry implementation against a compact carry-lookahead or alternative full-adder topology.
- Perform physical layout, design rule checking (DRC), layout versus schematic (LVS) verification, and post-layout simulation.

## Project documentation

Based on the EE 5323 Project 3 guideline (Fall 2025) and Zhiyao Zhang's final project report. Reported simulation values are reproduced from the project report; the equations, block diagram, reference model, and trade-off summaries clarify its design methodology.
