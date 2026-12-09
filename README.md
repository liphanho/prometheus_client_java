# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-09T15:38:35Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.22K | ± 132.63 | ops/s | **fastest** |
| prometheusInc | 33.04K | ± 91.25 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.83K | ± 917.54 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 31.98K | ± 157.58 | ops/s | 1.1x slower |
| simpleclientInc | 7.50K | ± 55.94 | ops/s | 4.6x slower |
| simpleclientNoLabelsInc | 7.48K | ± 88.41 | ops/s | 4.6x slower |
| simpleclientAdd | 7.43K | ± 35.77 | ops/s | 4.6x slower |
| openTelemetryInc | 987.38 | ± 38.66 | ops/s | 35x slower |
| openTelemetryIncNoLabels | 965.91 | ± 60.41 | ops/s | 35x slower |
| openTelemetryAdd | 920.05 | ± 28.09 | ops/s | 37x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.33K | ± 43.99 | ops/s | **fastest** |
| prometheusClassic | 2.97K | ± 304.60 | ops/s | 1.8x slower |
| prometheusNative | 2.04K | ± 111.70 | ops/s | 2.6x slower |
| openTelemetryClassic | 377.95 | ± 14.71 | ops/s | 14x slower |
| openTelemetryExponential | 288.98 | ± 12.41 | ops/s | 18x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 428.94K | ± 3.84K | ops/s | **fastest** |
| prometheusWriteToNull | 425.71K | ± 2.41K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 425.32K | ± 12.33K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 414.04K | ± 6.43K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      31984.512    ± 157.576  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        920.046     ± 28.095  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        987.380     ± 38.656  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        965.911     ± 60.414  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34217.592    ± 132.625  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33040.922     ± 91.251  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32834.599    ± 917.536  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7431.562     ± 35.767  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7498.072     ± 55.939  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7478.058     ± 88.411  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        377.945     ± 14.713  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        288.980     ± 12.413  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2968.088    ± 304.599  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2037.404    ± 111.702  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5330.472     ± 43.994  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     425319.984  ± 12330.294  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     414035.310   ± 6431.962  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     428937.668   ± 3836.238  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     425710.068   ± 2412.552  ops/s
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
