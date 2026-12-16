# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-16T14:30:31Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.98K | ± 132.05 | ops/s | **fastest** |
| codahaleIncNoLabels | 33.78K | ± 497.56 | ops/s | 1.0x slower |
| prometheusInc | 33.55K | ± 668.44 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.85K | ± 915.40 | ops/s | 1.0x slower |
| simpleclientAdd | 7.62K | ± 65.41 | ops/s | 4.5x slower |
| simpleclientInc | 7.50K | ± 53.06 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.49K | ± 71.21 | ops/s | 4.5x slower |
| openTelemetryIncNoLabels | 952.43 | ± 54.96 | ops/s | 36x slower |
| openTelemetryInc | 900.82 | ± 27.15 | ops/s | 38x slower |
| openTelemetryAdd | 895.35 | ± 42.82 | ops/s | 38x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.28K | ± 43.78 | ops/s | **fastest** |
| prometheusClassic | 2.49K | ± 154.75 | ops/s | 2.1x slower |
| prometheusNative | 1.90K | ± 101.83 | ops/s | 2.8x slower |
| openTelemetryClassic | 343.57 | ± 38.31 | ops/s | 15x slower |
| openTelemetryExponential | 271.56 | ± 18.51 | ops/s | 19x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 427.76K | ± 2.77K | ops/s | **fastest** |
| prometheusWriteToByteArray | 425.73K | ± 1.66K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 401.31K | ± 3.93K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 399.15K | ± 2.01K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33775.104    ± 497.558  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        895.353     ± 42.820  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        900.818     ± 27.150  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        952.428     ± 54.956  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33976.154    ± 132.053  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33548.894    ± 668.442  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32852.033    ± 915.401  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7623.984     ± 65.415  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7504.552     ± 53.064  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7493.796     ± 71.207  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        343.569     ± 38.311  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        271.560     ± 18.507  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2494.263    ± 154.748  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1896.932    ± 101.827  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5276.908     ± 43.785  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     399150.673   ± 2012.401  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     401307.655   ± 3928.098  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     425732.329   ± 1663.985  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     427755.377   ± 2767.301  ops/s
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
