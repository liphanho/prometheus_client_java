# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-22T09:48:50Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusNoLabelsInc | 29.87K | ± 1.81K | ops/s | **fastest** |
| prometheusInc | 29.53K | ± 1.67K | ops/s | 1.0x slower |
| codahaleIncNoLabels | 28.72K | ± 535.63 | ops/s | 1.0x slower |
| prometheusAdd | 27.26K | ± 1.41K | ops/s | 1.1x slower |
| simpleclientInc | 6.39K | ± 243.10 | ops/s | 4.7x slower |
| simpleclientNoLabelsInc | 6.35K | ± 149.91 | ops/s | 4.7x slower |
| simpleclientAdd | 6.08K | ± 78.86 | ops/s | 4.9x slower |
| openTelemetryInc | 1.31K | ± 71.58 | ops/s | 23x slower |
| openTelemetryIncNoLabels | 1.29K | ± 28.69 | ops/s | 23x slower |
| openTelemetryAdd | 1.29K | ± 55.94 | ops/s | 23x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.15K | ± 195.79 | ops/s | **fastest** |
| prometheusClassic | 3.17K | ± 142.90 | ops/s | 1.3x slower |
| prometheusNative | 2.11K | ± 211.73 | ops/s | 2.0x slower |
| openTelemetryClassic | 511.68 | ± 34.74 | ops/s | 8.1x slower |
| openTelemetryExponential | 419.58 | ± 4.45 | ops/s | 9.9x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 317.21K | ± 1.56K | ops/s | **fastest** |
| prometheusWriteToByteArray | 312.27K | ± 3.31K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 291.37K | ± 2.11K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 291.08K | ± 1.70K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      28717.093    ± 535.629  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1287.034     ± 55.940  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1311.253     ± 71.577  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1290.935     ± 28.691  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      27255.714   ± 1413.496  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      29525.823   ± 1668.397  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      29867.590   ± 1810.574  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6082.824     ± 78.860  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6388.238    ± 243.103  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6346.386    ± 149.911  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        511.676     ± 34.737  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        419.580      ± 4.450  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3172.492    ± 142.899  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2110.226    ± 211.726  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4145.152    ± 195.788  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     291082.205   ± 1703.723  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     291366.870   ± 2112.144  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     312272.619   ± 3306.244  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     317206.581   ± 1557.124  ops/s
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
