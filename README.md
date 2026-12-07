# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-07T12:19:47Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 65.58K | ± 1.66K | ops/s | **fastest** |
| prometheusNoLabelsInc | 56.50K | ± 525.70 | ops/s | 1.2x slower |
| prometheusAdd | 51.54K | ± 193.26 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 49.41K | ± 1.59K | ops/s | 1.3x slower |
| simpleclientInc | 6.50K | ± 141.32 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 6.48K | ± 19.90 | ops/s | 10x slower |
| simpleclientAdd | 6.06K | ± 159.85 | ops/s | 11x slower |
| openTelemetryInc | 1.53K | ± 42.37 | ops/s | 43x slower |
| openTelemetryAdd | 1.29K | ± 47.24 | ops/s | 51x slower |
| openTelemetryIncNoLabels | 1.19K | ± 66.37 | ops/s | 55x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.38K | ± 75.57 | ops/s | **fastest** |
| simpleclient | 4.36K | ± 27.79 | ops/s | 1.2x slower |
| prometheusNative | 2.89K | ± 189.08 | ops/s | 1.9x slower |
| openTelemetryClassic | 684.79 | ± 20.26 | ops/s | 7.9x slower |
| openTelemetryExponential | 564.20 | ± 42.06 | ops/s | 9.5x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 494.25K | ± 6.04K | ops/s | **fastest** |
| prometheusWriteToNull | 492.41K | ± 8.63K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 475.92K | ± 2.96K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 475.13K | ± 1.05K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      49409.571   ± 1593.888  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1294.406     ± 47.238  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1533.444     ± 42.368  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1188.614     ± 66.365  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51538.342    ± 193.256  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65579.697   ± 1664.218  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56499.172    ± 525.700  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6063.361    ± 159.854  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6504.263    ± 141.324  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6480.963     ± 19.904  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        684.787     ± 20.259  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        564.201     ± 42.061  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5379.186     ± 75.574  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2891.317    ± 189.081  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4363.995     ± 27.786  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     475919.846   ± 2955.858  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     475132.771   ± 1053.182  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     494251.382   ± 6039.039  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     492407.184   ± 8631.955  ops/s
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
