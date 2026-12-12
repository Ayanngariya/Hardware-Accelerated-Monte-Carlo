# FPGA-Accelerated Monte Carlo Option Pricing

A hardware/software implementation of European call option pricing that compares a single-threaded Python CPU baseline with a custom FPGA kernel on the PYNQ-Z2. The project explores how parallel hardware can accelerate computational finance while maintaining numerical agreement with the CPU implementation.

**Python · NumPy · C++ · Vitis HLS · Vivado · PYNQ-Z2 · AXI**

## Results

![Original performance comparison](performance_comparison.png)

The original benchmark table reports the following results:

| Simulations | CPU (ms) | FPGA (ms) | Reported speedup | Reported error (%) |
|---:|---:|---:|---:|---:|
| 1,000 | 66.7 | 0.6 | 119x | 0.000 |
| 5,000 | 331.0 | 0.9 | 374x | 0.000 |
| 10,000 | 657.2 | 1.3 | 509x | 0.000 |
| 50,000 | 3241.4 | 5.0 | 644x | 0.000 |

![Original benchmark summary](summary_table.png)

These are historical results from the supplied project assets, not newly measured benchmarks. Speedups are reproduced as reported; rounded times do not necessarily reproduce the exact ratios. The FPGA timer in the supplied host script measures launch and completion polling, excluding overlay loading, buffer setup and data transfer. The CPU baseline uses a Python loop, not optimized vectorized NumPy or a desktop CPU benchmark. The displayed zero error is rounded and does not establish exact equality.

## Architecture

```mermaid
flowchart LR
    A[Python host: generate normal samples] --> B[CPU payoff loop]
    A --> C[DDR input buffer]
    C --> D[FPGA: eight parallel lanes]
    D --> E[Payoff sum in DDR]
    B --> F[Discount and compare]
    E --> F
```

The ARM processing system generates a shared set of random samples, computes the CPU baseline and configures the programmable logic. The FPGA reads samples through AXI4-Master, computes terminal prices and call payoffs, and writes the accumulated payoff back to DDR. AXI4-Lite registers carry scalar parameters and control signals. Python applies discounting and reports the prices and timings.

The C++ kernel uses eight lanes, independent partial accumulators, complete array partitioning, loop unrolling and a requested pipeline initiation interval of one. Actual achieved initiation interval and resource utilization are not included in the supplied files.

## Pricing model

For each standard normal draw $Z_i$, the terminal stock price is modeled as:

$$S_T^{(i)} = S_0 \exp((r-\sigma^2/2)T+\sigma\sqrt{T}Z_i)$$

The European call price is estimated by discounting the mean payoff:

$$C = e^{-rT}\frac{1}{N}\sum_{i=1}^{N}\max(S_T^{(i)}-K,0)$$

| Parameter | Default in host script |
|---|---:|
| Number of paths (N) | 1,000 |
| Initial stock price | 100 |
| Strike price | 105 |
| Maturity | 1 year |
| Risk-free rate | 5% |
| Annual volatility | 20% |
| NumPy random seed | 20 |

Both implementations receive the same float32 random draws to make the numerical comparison meaningful.

## Getting started

### Hardware requirements

- PYNQ-Z2 with a compatible PYNQ image and Python environment.
- NumPy and PYNQ on the board.
- Vivado and Vitis HLS if rebuilding the hardware kernel. The complete original Vivado project and synthesis reports are not included.

### Run on the FPGA

Clone or download this repository onto the board. Keep `design_1.bit` and `design_1.hwh` alongside `python_code.py`. From that directory run:

```bash
python3 python_code.py
```

The script loads the overlay, accesses `monte_carlo_kernel_0`, allocates buffers, writes the control registers, starts the kernel and prints CPU and FPGA payoff sums, option prices and execution times. Change the parameters at the top of the script to explore other scenarios. Use a board/image compatible with the supplied overlay.

### Reviewing without hardware

The original host script imports PYNQ and requires the physical FPGA to complete. It is not a standalone desktop or GitHub Pages application. You can inspect the source, architecture and original benchmark images directly on GitHub without hardware. No browser frontend is included in the original archive.

## Repository structure

```text
.
├── README.md
├── python_code.py             # CPU baseline and PYNQ host
├── monte_carlo.cpp            # Vitis HLS hardware kernel
├── design_1.bit               # FPGA bitstream
├── design_1.hwh               # Hardware metadata
├── performance_comparison.png
├── summary_table.png
├── docs/
│   ├── architecture.md
│   └── hls-kernel.md
└── img/                       # Original pricing equation images
```

## Technical documentation

- [Architecture and data flow](docs/architecture.md)
- [HLS kernel implementation](docs/hls-kernel.md)
- [Python host source](python_code.py)
- [C++ kernel source](monte_carlo.cpp)

## Scope and limitations

The implementation prices European call options under a constant-volatility geometric Brownian motion model. Random number generation and final discounting remain on the CPU. The included script defaults to one simulation count; the original multi-count benchmark driver is not included. Results depend on the hardware, baseline, parameters and timing methodology. This is an educational computational finance project, not a trading recommendation or production pricing system.

## Interactive Options Mispricing Scanner

Open `index.html` with VS Code Live Server, or deploy this repository root using GitHub Pages. The recreated interface follows the original project screenshot. No dependencies or API keys are required.

- Live Scanner tab: six supported sample tickers, 25 European call contracts per scan.
- Manual Pricing: configurable spot, strike, volatility, expiry, rate and path count.
- Monte Carlo: risk-neutral geometric Brownian motion terminal sampling, discounted call payoff; comparison with Black–Scholes (no dividends).
- CPU timing measures browser calculations, not FPGA execution. Quotes are synthetic, not live market data; signals are educational only.
- Assistant uses local predefined explanations, not Gemini.
- Original FPGA files and historical benchmark figures remain unchanged. Browser implementation is separate from the original hardware experiment.
