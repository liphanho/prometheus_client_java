# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-24T09:39:02Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.16K | ± 176.13 | ops/s | **fastest** |
| prometheusInc | 33.26K | ± 207.99 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 32.68K | ± 899.99 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 31.89K | ± 23.71 | ops/s | 1.1x slower |
| simpleclientInc | 7.53K | ± 98.73 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.49K | ± 110.28 | ops/s | 4.6x slower |
| simpleclientAdd | 7.47K | ± 53.93 | ops/s | 4.6x slower |
| openTelemetryInc | 971.77 | ± 83.21 | ops/s | 35x slower |
| openTelemetryIncNoLabels | 969.53 | ± 36.08 | ops/s | 35x slower |
| openTelemetryAdd | 895.04 | ± 67.39 | ops/s | 38x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.27K | ± 90.73 | ops/s | **fastest** |
| prometheusClassic | 2.87K | ± 139.46 | ops/s | 1.8x slower |
| prometheusNative | 1.94K | ± 170.35 | ops/s | 2.7x slower |
| openTelemetryClassic | 372.75 | ± 14.39 | ops/s | 14x slower |
| openTelemetryExponential | 294.30 | ± 18.36 | ops/s | 18x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 428.83K | ± 1.89K | ops/s | **fastest** |
| prometheusWriteToNull | 428.77K | ± 2.95K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 418.31K | ± 8.36K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 409.09K | ± 7.35K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32682.904    ± 899.989  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        895.042     ± 67.385  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        971.766     ± 83.212  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        969.531     ± 36.076  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34161.979    ± 176.133  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33260.270    ± 207.990  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      31888.263     ± 23.709  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7467.381     ± 53.929  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7533.840     ± 98.729  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7492.221    ± 110.279  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        372.748     ± 14.392  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        294.299     ± 18.356  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2874.777    ± 139.456  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1943.124    ± 170.346  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5265.025     ± 90.728  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     418313.822   ± 8359.549  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     409090.753   ± 7350.046  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     428827.049   ± 1890.730  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     428770.540   ± 2954.944  ops/s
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
