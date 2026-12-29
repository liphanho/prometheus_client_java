# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-29T10:27:07Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 26.75K | ± 227.39 | ops/s | **fastest** |
| prometheusNoLabelsInc | 25.74K | ± 247.44 | ops/s | 1.0x slower |
| prometheusInc | 25.65K | ± 38.53 | ops/s | 1.0x slower |
| prometheusAdd | 24.87K | ± 62.72 | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 6.37K | ± 34.07 | ops/s | 4.2x slower |
| simpleclientAdd | 6.33K | ± 124.16 | ops/s | 4.2x slower |
| simpleclientInc | 6.23K | ± 139.59 | ops/s | 4.3x slower |
| openTelemetryIncNoLabels | 1.08K | ± 90.19 | ops/s | 25x slower |
| openTelemetryInc | 1.01K | ± 83.17 | ops/s | 27x slower |
| openTelemetryAdd | 994.25 | ± 46.52 | ops/s | 27x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.09K | ± 76.47 | ops/s | **fastest** |
| prometheusClassic | 2.25K | ± 320.27 | ops/s | 1.8x slower |
| prometheusNative | 1.99K | ± 41.33 | ops/s | 2.1x slower |
| openTelemetryClassic | 401.83 | ± 21.61 | ops/s | 10x slower |
| openTelemetryExponential | 356.16 | ± 7.98 | ops/s | 11x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 303.46K | ± 514.32 | ops/s | **fastest** |
| prometheusWriteToByteArray | 300.76K | ± 1.18K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 283.16K | ± 1.92K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 281.69K | ± 1.42K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      26748.836    ± 227.387  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        994.252     ± 46.517  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1005.873     ± 83.168  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1083.289     ± 90.187  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      24872.217     ± 62.718  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      25647.873     ± 38.527  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      25743.473    ± 247.440  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6326.437    ± 124.161  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6225.641    ± 139.592  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6370.449     ± 34.072  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        401.831     ± 21.613  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        356.155      ± 7.983  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2249.064    ± 320.271  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1991.763     ± 41.328  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4091.029     ± 76.465  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     281694.686   ± 1419.096  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     283155.378   ± 1918.991  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     300764.577   ± 1176.989  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     303462.772    ± 514.324  ops/s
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
