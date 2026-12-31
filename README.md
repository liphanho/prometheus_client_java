# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-31T10:16:18Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.30K | ± 862.08 | ops/s | **fastest** |
| prometheusNoLabelsInc | 57.00K | ± 363.02 | ops/s | 1.2x slower |
| prometheusAdd | 51.02K | ± 783.31 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 41.61K | ± 11.03K | ops/s | 1.6x slower |
| simpleclientInc | 6.60K | ± 11.31 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 6.16K | ± 75.05 | ops/s | 11x slower |
| simpleclientAdd | 6.11K | ± 324.73 | ops/s | 11x slower |
| openTelemetryAdd | 1.36K | ± 246.38 | ops/s | 49x slower |
| openTelemetryInc | 1.27K | ± 33.43 | ops/s | 52x slower |
| openTelemetryIncNoLabels | 1.20K | ± 46.91 | ops/s | 55x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.17K | ± 242.56 | ops/s | **fastest** |
| simpleclient | 4.37K | ± 78.95 | ops/s | 1.2x slower |
| prometheusNative | 2.85K | ± 53.61 | ops/s | 1.8x slower |
| openTelemetryClassic | 682.78 | ± 51.66 | ops/s | 7.6x slower |
| openTelemetryExponential | 548.26 | ± 4.44 | ops/s | 9.4x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 485.75K | ± 4.51K | ops/s | **fastest** |
| prometheusWriteToByteArray | 480.29K | ± 4.71K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 472.10K | ± 5.53K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 465.39K | ± 8.40K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      41613.048  ± 11030.326  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1364.731    ± 246.375  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1266.409     ± 33.431  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1199.228     ± 46.909  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51016.935    ± 783.309  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66301.301    ± 862.078  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      57004.886    ± 363.022  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6109.896    ± 324.732  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6597.057     ± 11.306  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6164.243     ± 75.050  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        682.779     ± 51.656  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        548.262      ± 4.437  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5166.124    ± 242.557  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2851.000     ± 53.612  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4369.603     ± 78.954  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     465385.979   ± 8400.293  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     472102.732   ± 5531.269  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     480285.740   ± 4711.743  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     485753.033   ± 4507.838  ops/s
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
