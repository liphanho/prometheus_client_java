# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-25T09:56:17Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 76.75K | ± 590.34 | ops/s | **fastest** |
| prometheusNoLabelsInc | 65.65K | ± 66.98 | ops/s | 1.2x slower |
| prometheusAdd | 62.14K | ± 409.90 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 56.87K | ± 258.51 | ops/s | 1.3x slower |
| simpleclientInc | 7.94K | ± 131.70 | ops/s | 9.7x slower |
| simpleclientNoLabelsInc | 7.44K | ± 97.50 | ops/s | 10x slower |
| simpleclientAdd | 7.36K | ± 386.33 | ops/s | 10x slower |
| openTelemetryIncNoLabels | 1.82K | ± 107.96 | ops/s | 42x slower |
| openTelemetryInc | 1.80K | ± 166.30 | ops/s | 43x slower |
| openTelemetryAdd | 1.76K | ± 43.95 | ops/s | 44x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.73K | ± 297.22 | ops/s | **fastest** |
| simpleclient | 5.76K | ± 94.85 | ops/s | 1.2x slower |
| prometheusNative | 4.04K | ± 120.94 | ops/s | 1.7x slower |
| openTelemetryClassic | 788.27 | ± 40.35 | ops/s | 8.5x slower |
| openTelemetryExponential | 636.33 | ± 13.74 | ops/s | 11x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 753.77K | ± 9.23K | ops/s | **fastest** |
| prometheusWriteToByteArray | 731.97K | ± 18.20K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 685.18K | ± 23.06K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 666.78K | ± 11.56K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56871.427    ± 258.509  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1758.083     ± 43.951  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1796.153    ± 166.295  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1824.075    ± 107.962  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62144.365    ± 409.900  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76754.016    ± 590.337  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      65652.425     ± 66.982  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7358.570    ± 386.326  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7935.983    ± 131.697  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7439.401     ± 97.501  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        788.273     ± 40.354  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        636.331     ± 13.743  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6726.963    ± 297.219  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4041.190    ± 120.936  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5762.945     ± 94.846  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     666783.383  ± 11557.929  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     685182.201  ± 23055.015  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     731969.631  ± 18200.641  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     753773.385   ± 9229.095  ops/s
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
