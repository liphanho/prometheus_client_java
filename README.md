# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-23T09:40:37Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.13K | ± 355.06 | ops/s | **fastest** |
| prometheusNoLabelsInc | 57.02K | ± 449.66 | ops/s | 1.2x slower |
| prometheusAdd | 50.85K | ± 841.44 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 49.14K | ± 1.71K | ops/s | 1.3x slower |
| simpleclientInc | 6.60K | ± 28.22 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 6.43K | ± 129.13 | ops/s | 10x slower |
| simpleclientAdd | 6.35K | ± 53.70 | ops/s | 10x slower |
| openTelemetryInc | 1.30K | ± 32.45 | ops/s | 51x slower |
| openTelemetryAdd | 1.28K | ± 45.78 | ops/s | 52x slower |
| openTelemetryIncNoLabels | 1.19K | ± 68.29 | ops/s | 55x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.30K | ± 34.66 | ops/s | **fastest** |
| simpleclient | 4.42K | ± 43.30 | ops/s | 1.2x slower |
| prometheusNative | 2.94K | ± 164.73 | ops/s | 1.8x slower |
| openTelemetryClassic | 684.58 | ± 20.93 | ops/s | 7.7x slower |
| openTelemetryExponential | 567.83 | ± 10.45 | ops/s | 9.3x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 495.25K | ± 3.95K | ops/s | **fastest** |
| prometheusWriteToByteArray | 481.44K | ± 5.00K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 476.36K | ± 7.57K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 473.04K | ± 1.15K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      49142.075   ± 1711.251  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1275.556     ± 45.779  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1297.762     ± 32.450  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1191.999     ± 68.295  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50846.180    ± 841.442  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66127.359    ± 355.064  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      57022.750    ± 449.663  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6351.173     ± 53.705  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6595.030     ± 28.221  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6428.568    ± 129.134  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        684.582     ± 20.935  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        567.832     ± 10.450  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5302.266     ± 34.664  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2943.795    ± 164.734  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4424.558     ± 43.295  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     473037.131   ± 1147.538  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     476357.528   ± 7568.413  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     481441.751   ± 4995.559  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     495251.597   ± 3947.103  ops/s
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
