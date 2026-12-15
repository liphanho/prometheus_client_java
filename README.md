# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-15T22:33:07Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.03K | ± 252.60 | ops/s | **fastest** |
| codahaleIncNoLabels | 33.58K | ± 2.36K | ops/s | 1.0x slower |
| prometheusInc | 32.82K | ± 494.54 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.49K | ± 706.02 | ops/s | 1.0x slower |
| simpleclientNoLabelsInc | 7.57K | ± 76.48 | ops/s | 4.5x slower |
| simpleclientInc | 7.53K | ± 26.79 | ops/s | 4.5x slower |
| simpleclientAdd | 7.47K | ± 19.71 | ops/s | 4.6x slower |
| openTelemetryIncNoLabels | 956.96 | ± 58.15 | ops/s | 36x slower |
| openTelemetryInc | 922.88 | ± 30.54 | ops/s | 37x slower |
| openTelemetryAdd | 901.84 | ± 37.63 | ops/s | 38x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.26K | ± 128.12 | ops/s | **fastest** |
| prometheusClassic | 2.66K | ± 184.61 | ops/s | 2.0x slower |
| prometheusNative | 1.98K | ± 121.13 | ops/s | 2.7x slower |
| openTelemetryClassic | 373.21 | ± 15.71 | ops/s | 14x slower |
| openTelemetryExponential | 302.35 | ± 20.65 | ops/s | 17x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 439.39K | ± 7.95K | ops/s | **fastest** |
| prometheusWriteToByteArray | 431.91K | ± 2.75K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 418.36K | ± 6.30K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 409.16K | ± 3.93K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33577.921   ± 2357.228  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        901.839     ± 37.628  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        922.882     ± 30.537  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        956.957     ± 58.151  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34031.188    ± 252.603  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32817.705    ± 494.543  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32490.342    ± 706.018  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7471.115     ± 19.706  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7529.642     ± 26.785  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7566.036     ± 76.477  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        373.213     ± 15.709  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        302.346     ± 20.647  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2658.116    ± 184.608  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1976.530    ± 121.134  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5258.342    ± 128.121  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     409162.764   ± 3928.282  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     418359.801   ± 6304.853  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     431914.056   ± 2751.418  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     439390.189   ± 7952.146  ops/s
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
