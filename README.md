# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-08T14:09:36Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 65.61K | ± 1.52K | ops/s | **fastest** |
| prometheusNoLabelsInc | 56.71K | ± 385.79 | ops/s | 1.2x slower |
| prometheusAdd | 51.44K | ± 127.81 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 48.20K | ± 1.60K | ops/s | 1.4x slower |
| simpleclientInc | 6.59K | ± 18.15 | ops/s | 10.0x slower |
| simpleclientNoLabelsInc | 6.49K | ± 22.72 | ops/s | 10x slower |
| simpleclientAdd | 6.00K | ± 32.51 | ops/s | 11x slower |
| openTelemetryAdd | 1.55K | ± 187.29 | ops/s | 42x slower |
| openTelemetryInc | 1.39K | ± 77.49 | ops/s | 47x slower |
| openTelemetryIncNoLabels | 1.24K | ± 45.29 | ops/s | 53x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.24K | ± 408.68 | ops/s | **fastest** |
| simpleclient | 4.39K | ± 88.24 | ops/s | 1.2x slower |
| prometheusNative | 3.09K | ± 58.37 | ops/s | 1.7x slower |
| openTelemetryClassic | 703.99 | ± 61.15 | ops/s | 7.4x slower |
| openTelemetryExponential | 556.24 | ± 19.39 | ops/s | 9.4x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 482.88K | ± 3.95K | ops/s | **fastest** |
| prometheusWriteToByteArray | 480.31K | ± 7.72K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 464.04K | ± 2.50K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 463.91K | ± 10.72K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48198.689   ± 1598.111  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1545.491    ± 187.291  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1385.397     ± 77.485  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1237.301     ± 45.294  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51442.948    ± 127.814  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65611.170   ± 1519.000  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56707.452    ± 385.791  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6003.952     ± 32.508  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6589.281     ± 18.152  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6485.005     ± 22.717  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        703.990     ± 61.146  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        556.236     ± 19.385  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5235.491    ± 408.685  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3093.246     ± 58.369  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4389.449     ± 88.239  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     463913.646  ± 10721.723  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     464041.340   ± 2499.873  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     480309.540   ± 7715.445  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     482883.062   ± 3952.695  ops/s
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
