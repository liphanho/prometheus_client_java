# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-18T09:05:58Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6973P-C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 34.99K | ± 1.53K | ops/s | **fastest** |
| prometheusAdd | 34.46K | ± 490.91 | ops/s | 1.0x slower |
| prometheusInc | 33.95K | ± 380.96 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 33.45K | ± 1.53K | ops/s | 1.0x slower |
| simpleclientInc | 8.80K | ± 77.27 | ops/s | 4.0x slower |
| simpleclientAdd | 8.56K | ± 86.16 | ops/s | 4.1x slower |
| simpleclientNoLabelsInc | 8.46K | ± 92.24 | ops/s | 4.1x slower |
| openTelemetryIncNoLabels | 917.61 | ± 25.79 | ops/s | 38x slower |
| openTelemetryInc | 874.85 | ± 9.81 | ops/s | 40x slower |
| openTelemetryAdd | 871.60 | ± 31.16 | ops/s | 40x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.83K | ± 49.82 | ops/s | **fastest** |
| prometheusClassic | 2.84K | ± 119.32 | ops/s | 2.1x slower |
| prometheusNative | 2.04K | ± 181.47 | ops/s | 2.9x slower |
| openTelemetryClassic | 433.78 | ± 26.62 | ops/s | 13x slower |
| openTelemetryExponential | 374.78 | ± 14.08 | ops/s | 16x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 341.39K | ± 4.10K | ops/s | **fastest** |
| prometheusWriteToNull | 338.68K | ± 2.49K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 324.09K | ± 2.01K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 323.25K | ± 2.72K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34989.693   ± 1531.872  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        871.598     ± 31.160  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        874.850      ± 9.805  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        917.605     ± 25.788  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34463.229    ± 490.906  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33952.729    ± 380.958  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      33446.515   ± 1528.277  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       8563.791     ± 86.160  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       8799.432     ± 77.267  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       8461.753     ± 92.240  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        433.783     ± 26.625  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        374.780     ± 14.081  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2840.164    ± 119.317  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2038.975    ± 181.465  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5831.729     ± 49.817  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     323252.585   ± 2718.306  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     324090.265   ± 2012.050  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     341389.589   ± 4095.957  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     338679.326   ± 2491.927  ops/s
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
