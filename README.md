# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-12T17:52:07Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 65.05K | ± 814.27 | ops/s | **fastest** |
| prometheusNoLabelsInc | 57.13K | ± 392.00 | ops/s | 1.1x slower |
| prometheusAdd | 51.48K | ± 104.97 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 50.10K | ± 1.35K | ops/s | 1.3x slower |
| simpleclientNoLabelsInc | 6.44K | ± 109.66 | ops/s | 10x slower |
| simpleclientInc | 6.44K | ± 233.84 | ops/s | 10x slower |
| simpleclientAdd | 6.13K | ± 225.54 | ops/s | 11x slower |
| openTelemetryInc | 1.29K | ± 44.53 | ops/s | 51x slower |
| openTelemetryAdd | 1.26K | ± 81.99 | ops/s | 51x slower |
| openTelemetryIncNoLabels | 1.24K | ± 58.75 | ops/s | 53x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.43K | ± 312.82 | ops/s | **fastest** |
| simpleclient | 4.40K | ± 47.56 | ops/s | 1.2x slower |
| prometheusNative | 2.97K | ± 131.87 | ops/s | 1.8x slower |
| openTelemetryClassic | 685.63 | ± 17.90 | ops/s | 7.9x slower |
| openTelemetryExponential | 559.60 | ± 3.43 | ops/s | 9.7x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 486.11K | ± 8.54K | ops/s | **fastest** |
| prometheusWriteToNull | 483.72K | ± 8.66K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 471.91K | ± 4.41K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 456.17K | ± 2.88K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      50096.810   ± 1349.584  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1264.404     ± 81.986  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1285.558     ± 44.531  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1236.871     ± 58.752  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51477.314    ± 104.967  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65051.852    ± 814.269  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      57131.429    ± 391.996  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6130.928    ± 225.538  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6444.082    ± 233.842  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6444.167    ± 109.663  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        685.630     ± 17.903  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        559.597      ± 3.428  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5429.530    ± 312.819  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2971.104    ± 131.871  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4399.498     ± 47.557  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     456168.508   ± 2877.931  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     471913.263   ± 4411.078  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     486111.124   ± 8535.386  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     483721.400   ± 8660.417  ops/s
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
