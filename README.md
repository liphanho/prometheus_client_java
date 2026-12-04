# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-04T04:10:50Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.14K | ± 188.47 | ops/s | **fastest** |
| prometheusInc | 33.28K | ± 238.72 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.09K | ± 158.16 | ops/s | 1.1x slower |
| codahaleIncNoLabels | 31.86K | ± 119.89 | ops/s | 1.1x slower |
| simpleclientAdd | 7.58K | ± 86.01 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.57K | ± 92.57 | ops/s | 4.5x slower |
| simpleclientInc | 7.55K | ± 43.71 | ops/s | 4.5x slower |
| openTelemetryIncNoLabels | 978.42 | ± 12.23 | ops/s | 35x slower |
| openTelemetryInc | 914.05 | ± 34.54 | ops/s | 37x slower |
| openTelemetryAdd | 878.30 | ± 11.44 | ops/s | 39x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.34K | ± 29.88 | ops/s | **fastest** |
| prometheusClassic | 2.77K | ± 60.03 | ops/s | 1.9x slower |
| prometheusNative | 1.94K | ± 89.62 | ops/s | 2.8x slower |
| openTelemetryClassic | 351.83 | ± 11.70 | ops/s | 15x slower |
| openTelemetryExponential | 282.57 | ± 4.68 | ops/s | 19x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 487.36K | ± 3.45K | ops/s | **fastest** |
| prometheusWriteToByteArray | 477.85K | ± 11.29K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 432.40K | ± 8.96K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 425.71K | ± 3.22K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      31864.522    ± 119.892  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        878.296     ± 11.436  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        914.050     ± 34.540  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        978.423     ± 12.229  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34138.565    ± 188.468  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33277.770    ± 238.717  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32093.035    ± 158.160  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7576.475     ± 86.011  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7549.944     ± 43.706  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7565.827     ± 92.570  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        351.830     ± 11.700  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        282.566      ± 4.676  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2772.346     ± 60.034  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1939.519     ± 89.622  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5338.321     ± 29.878  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     425710.087   ± 3223.013  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     432403.730   ± 8957.116  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     477852.557  ± 11287.230  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     487358.787   ± 3453.588  ops/s
```

## Notes

- **Score** = Throughput in operations per second (higher is better)
- **Error** = 99.9% confidence interval

## Benchmark Descriptions

| Benchmark | Description |
|:----------|:------------|
| **CounterBenchmark** | Counter increment performance: Prometheus, OpenTelemetry, simpleclient, Codahale |
| **HistogramBenchmark** | Histogram observation performance (classic vs native/exponential) |
| **TextFormatUtilBenchmark** | Metric exposition format writing speed |
