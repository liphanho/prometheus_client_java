# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-03T01:13:51Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.49K | ± 533.53 | ops/s | **fastest** |
| prometheusNoLabelsInc | 57.16K | ± 81.35 | ops/s | 1.2x slower |
| prometheusAdd | 50.46K | ± 544.25 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 47.81K | ± 819.86 | ops/s | 1.4x slower |
| simpleclientInc | 6.56K | ± 63.14 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 6.39K | ± 185.68 | ops/s | 10x slower |
| simpleclientAdd | 6.00K | ± 12.95 | ops/s | 11x slower |
| openTelemetryAdd | 1.54K | ± 232.90 | ops/s | 43x slower |
| openTelemetryIncNoLabels | 1.30K | ± 149.91 | ops/s | 51x slower |
| openTelemetryInc | 1.27K | ± 4.75 | ops/s | 52x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.33K | ± 151.91 | ops/s | **fastest** |
| simpleclient | 4.35K | ± 76.10 | ops/s | 1.2x slower |
| prometheusNative | 2.99K | ± 169.83 | ops/s | 1.8x slower |
| openTelemetryClassic | 702.31 | ± 17.87 | ops/s | 7.6x slower |
| openTelemetryExponential | 562.48 | ± 17.44 | ops/s | 9.5x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 453.31K | ± 3.83K | ops/s | **fastest** |
| prometheusWriteToByteArray | 448.42K | ± 5.93K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 435.95K | ± 5.15K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 431.65K | ± 8.62K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      47807.892    ± 819.860  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1537.412    ± 232.899  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1268.013      ± 4.751  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1302.063    ± 149.914  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50460.888    ± 544.253  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66489.871    ± 533.533  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      57162.567     ± 81.352  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       5996.695     ± 12.953  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6561.102     ± 63.145  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6392.142    ± 185.675  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        702.306     ± 17.875  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        562.479     ± 17.442  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5332.048    ± 151.913  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2985.543    ± 169.825  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4349.620     ± 76.103  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     431651.619   ± 8617.546  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     435953.152   ± 5146.968  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     448418.965   ± 5927.749  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     453313.306   ± 3831.759  ops/s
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
