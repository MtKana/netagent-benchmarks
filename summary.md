# NetAgent Benchmark Results

Generated: 2026-03-28 10:50:52
Total runtime: 10.2s

## Anomaly Detection

| Metric | Value |
|--------|-------|
| Precision | **60.0%** |
| Recall | **100.0%** |
| F1 Score | **75.0%** |
| Avg Detection Time | 48.73 ms |
| Metrics Processed | 449,000 |

## MFU Improvement by Scenario

| Scenario | GPUs | GPU Model | Baseline MFU | Optimized MFU | Improvement | +GPU Equiv | ROI |
|----------|------|-----------|-------------|---------------|-------------|-----------|-----|
| kddi_osaka | 1024 | GB200 (NVL72) | 24.9% | 27.2% | +2.3pp | +93 | 145x |
| softbank_tomakomai | 4000 | B200 | 5.5% | 6.3% | +0.8pp | +589 | 736x |
| sakura_ishikari | 1096 | B200 | 9.4% | 10.6% | +1.3pp | +148 | 186x |
| generic_h100_256 | 256 | H100 SXM 80GB | 39.2% | 41.3% | +2.1pp | +14 | 10x |
| generic_a100_legacy | 256 | A100 SXM 80GB | 45.1% | 46.8% | +1.7pp | +10 | 4x |

## Key Selling Points

1. **H100 256-GPU cluster**: Network optimization recovers +14 GPU equivalents (MFU 39.2% → 41.3%)
2. **KDDI Osaka (1,024 GB200)**: +93 GPU equivalents, ROI 145x
3. **SoftBank (4,000 B200)**: +589 GPU equivalents, ROI 736x

## Methodology

- MFU baseline calibrated against Meta's published Llama 3 training results (38-43% on 16K H100s)
- Network issues modeled: ECMP imbalance (15% BW loss on 30% of links), PFC backpressure (10% BW loss + 20us latency on 10% of links), degraded links (25% BW loss on 5% of links), suboptimal NCCL parameters (8% BW loss)
- Optimization steps: NCCL tuning, ECMP rebalancing, PFC mitigation, degraded link avoidance
- GPU profiles use published NVIDIA specifications
- All-reduce time computed using ring algorithm formula: 2*(n-1)/n * gradient_size / bandwidth

---
*NetAgent by Algentio Inc. — AI-powered network monitoring for AI data centers.*