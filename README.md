# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-29T11:11:26Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.68K | ± 666.80 | ops/s | **fastest** |
| prometheusInc | 33.20K | ± 406.41 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 32.67K | ± 919.59 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.41K | ± 909.52 | ops/s | 1.0x slower |
| simpleclientAdd | 7.60K | ± 139.24 | ops/s | 4.4x slower |
| simpleclientNoLabelsInc | 7.51K | ± 58.91 | ops/s | 4.5x slower |
| simpleclientInc | 7.49K | ± 59.52 | ops/s | 4.5x slower |
| openTelemetryIncNoLabels | 959.79 | ± 67.78 | ops/s | 35x slower |
| openTelemetryInc | 933.59 | ± 82.64 | ops/s | 36x slower |
| openTelemetryAdd | 923.60 | ± 73.86 | ops/s | 36x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.27K | ± 41.85 | ops/s | **fastest** |
| prometheusClassic | 2.31K | ± 208.67 | ops/s | 2.3x slower |
| prometheusNative | 1.99K | ± 167.30 | ops/s | 2.6x slower |
| openTelemetryClassic | 367.46 | ± 29.10 | ops/s | 14x slower |
| openTelemetryExponential | 295.78 | ± 12.37 | ops/s | 18x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 431.61K | ± 2.96K | ops/s | **fastest** |
| prometheusWriteToNull | 428.20K | ± 2.04K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 403.61K | ± 2.79K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 400.93K | ± 3.40K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32674.537    ± 919.591  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        923.601     ± 73.862  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        933.588     ± 82.645  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        959.787     ± 67.782  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33683.989    ± 666.800  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33199.182    ± 406.413  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32407.012    ± 909.519  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7599.019    ± 139.236  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7491.864     ± 59.518  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7506.465     ± 58.908  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        367.462     ± 29.096  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        295.777     ± 12.371  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2311.842    ± 208.673  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1992.340    ± 167.303  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5269.393     ± 41.848  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     400933.871   ± 3399.691  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     403605.950   ± 2794.824  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     431611.872   ± 2964.586  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     428204.976   ± 2044.887  ops/s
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
