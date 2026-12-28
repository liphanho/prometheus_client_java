# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-28T10:41:59Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.07K | ± 1.08K | ops/s | **fastest** |
| codahaleIncNoLabels | 34.01K | ± 1.60K | ops/s | 1.0x slower |
| prometheusInc | 33.15K | ± 89.69 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.75K | ± 585.89 | ops/s | 1.0x slower |
| simpleclientNoLabelsInc | 7.60K | ± 123.01 | ops/s | 4.5x slower |
| simpleclientInc | 7.56K | ± 38.91 | ops/s | 4.5x slower |
| simpleclientAdd | 7.50K | ± 32.16 | ops/s | 4.5x slower |
| openTelemetryInc | 969.53 | ± 52.27 | ops/s | 35x slower |
| openTelemetryAdd | 966.50 | ± 62.35 | ops/s | 35x slower |
| openTelemetryIncNoLabels | 942.10 | ± 46.55 | ops/s | 36x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.28K | ± 69.70 | ops/s | **fastest** |
| prometheusClassic | 2.69K | ± 281.79 | ops/s | 2.0x slower |
| prometheusNative | 1.92K | ± 120.23 | ops/s | 2.7x slower |
| openTelemetryClassic | 359.05 | ± 12.41 | ops/s | 15x slower |
| openTelemetryExponential | 308.00 | ± 15.38 | ops/s | 17x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 427.46K | ± 5.80K | ops/s | **fastest** |
| prometheusWriteToByteArray | 422.33K | ± 2.85K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 408.14K | ± 4.47K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 407.35K | ± 1.47K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34013.190   ± 1600.529  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        966.502     ± 62.346  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        969.529     ± 52.271  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        942.098     ± 46.549  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34072.274   ± 1079.550  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33149.583     ± 89.690  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32752.818    ± 585.894  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7504.093     ± 32.157  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7558.220     ± 38.915  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7604.405    ± 123.015  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        359.055     ± 12.414  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        307.997     ± 15.378  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2691.444    ± 281.785  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1924.527    ± 120.233  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5275.594     ± 69.703  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     408139.239   ± 4469.087  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     407353.592   ± 1469.630  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     422330.966   ± 2845.442  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     427455.293   ± 5797.767  ops/s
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
