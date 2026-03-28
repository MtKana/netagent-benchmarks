# Benchmark Methodology

## MFU Computation Model

### Formula

MFU (Model FLOPS Utilization) is computed as:

```
MFU = actual_flops / theoretical_peak_flops
```

Where:
- `actual_flops = 6 * model_parameters * tokens_per_batch / iteration_time`
- `theoretical_peak_flops = gpu_bf16_tflops * 1e12 * gpu_count`

### Iteration Time Decomposition

```
iteration_time = compute_time + communication_time + pipeline_overhead
```

- **Compute time**: `total_flops / (peak_flops * compute_efficiency)` where compute_efficiency = 0.65 (accounts for memory-bound operations and pipeline bubbles)
- **Communication time**: All-reduce time using Ring algorithm: `2 * (n-1)/n * gradient_size / effective_bandwidth`
- **Pipeline overhead**: 7% of compute time (pipeline bubble)

### Gradient Size

```
gradient_size_bytes = model_parameters * 2  (BF16 = 2 bytes per parameter)
```

For Llama-3-70B: gradient_size = 70B * 2 = 140 GB per all-reduce step.

### Effective Bandwidth

```
effective_bandwidth = fabric_speed * product(1 - penalty_i * fraction_i)
```

Where each network issue contributes a weighted bandwidth penalty.

## Network Issues Modeled

| Issue | Bandwidth Penalty | Latency Penalty | Affected Links |
|-------|------------------|----------------|----------------|
| ECMP hash polarization | 15% | 0 | 30% |
| PFC backpressure | 10% | +20μs | 10% |
| Degraded links (CRC) | 25% | +5μs | 5% |
| Suboptimal NCCL | 8% | 0 | 100% |

These values are based on published measurements in Meta's Llama 3 paper, Alibaba HPN (SIGCOMM 2024), and NVIDIA NCCL best practices documentation.

## Optimization Impact Model

Each optimization step removes a specific network issue:

1. **NCCL Parameter Tuning** (+5-12% bandwidth): Applies optimal NCCL_ALGO, NCCL_PROTO, NCCL_MIN_NCHANNELS for the cluster topology
2. **ECMP Rebalancing** (+3-8% bandwidth): Fixes hash polarization with 5-tuple hashing
3. **PFC Storm Mitigation** (+1-3% bandwidth): Configures PFC watchdog and ECN marking
4. **Degraded Link Avoidance** (+1-3% bandwidth): Routes around links with CRC errors

## Calibration

The model is calibrated against Meta's published results:
- Llama 3 on 16,384 H100s: 38-43% MFU (source: Meta technical report)
- Our model produces 39.2% MFU for 256 H100 with typical network issues — consistent with published data

## GPU Specifications Used

| GPU | BF16 TFLOPS | HBM BW (GB/s) | NVLink BW (GB/s) | TDP (W) |
|-----|------------|---------------|-------------------|---------|
| A100 SXM 80GB | 312 | 2,039 | 600 | 400 |
| H100 SXM 80GB | 989 | 3,350 | 900 | 700 |
| B200 | 2,250 | 8,000 | 1,800 | 700 |
| GB200 NVL72 | 2,700 | 8,000 | 1,800 | 1,200 |

Source: NVIDIA published datasheets.

## Anomaly Detection Methodology

- 200 collection cycles with 40-cycle warmup for statistical baselines
- MockCollector generates realistic telemetry for 64-GPU cluster (8 nodes, 4 leaf + 4 spine switches)
- Anomalies injected every 60 ticks: elevated PFC, CRC errors, queue saturation on random switch/port
- Detection via 8 algorithms: Z-score, EWMA, static threshold, adaptive threshold, PFC storm pattern, ECMP imbalance pattern, CRC spike pattern, NCCL degradation pattern
- True positive: detection during active anomaly injection cycle
- False positive: detection during normal cycle

## Limitations

1. Simulation uses analytical models, not discrete-event simulation
2. Pipeline parallelism overhead is approximated (7% flat)
3. Network contention between multiple training jobs not modeled
4. Straggler effects (slow GPUs) not modeled
5. Memory bandwidth bottleneck for specific model architectures not modeled

Despite these limitations, the baseline MFU closely matches published industry benchmarks, providing confidence in the relative improvement numbers.
