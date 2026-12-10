# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-10T17:43:30Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 25.92K | ± 440.67 | ops/s | **fastest** |
| prometheusNoLabelsInc | 25.83K | ± 43.88 | ops/s | 1.0x slower |
| prometheusInc | 25.63K | ± 38.74 | ops/s | 1.0x slower |
| prometheusAdd | 25.01K | ± 87.03 | ops/s | 1.0x slower |
| simpleclientInc | 6.27K | ± 136.63 | ops/s | 4.1x slower |
| simpleclientNoLabelsInc | 6.16K | ± 35.75 | ops/s | 4.2x slower |
| simpleclientAdd | 6.09K | ± 125.29 | ops/s | 4.3x slower |
| openTelemetryAdd | 1.15K | ± 79.93 | ops/s | 23x slower |
| openTelemetryInc | 1.08K | ± 85.79 | ops/s | 24x slower |
| openTelemetryIncNoLabels | 1.04K | ± 89.44 | ops/s | 25x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.09K | ± 55.16 | ops/s | **fastest** |
| prometheusClassic | 2.37K | ± 242.40 | ops/s | 1.7x slower |
| prometheusNative | 1.93K | ± 61.77 | ops/s | 2.1x slower |
| openTelemetryClassic | 427.30 | ± 27.70 | ops/s | 9.6x slower |
| openTelemetryExponential | 341.18 | ± 13.20 | ops/s | 12x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 290.84K | ± 995.76 | ops/s | **fastest** |
| prometheusWriteToByteArray | 289.89K | ± 1.14K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 274.28K | ± 1.53K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 271.51K | ± 709.38 | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      25923.375    ± 440.670  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1149.756     ± 79.930  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1075.518     ± 85.785  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1037.126     ± 89.440  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      25008.070     ± 87.027  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      25634.425     ± 38.741  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      25828.957     ± 43.878  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6092.775    ± 125.294  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6271.864    ± 136.630  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6155.674     ± 35.750  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        427.304     ± 27.701  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        341.178     ± 13.198  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2373.642    ± 242.398  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1925.973     ± 61.769  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4087.940     ± 55.162  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     271506.409    ± 709.382  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     274283.942   ± 1533.722  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     289893.240   ± 1144.044  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     290836.872    ± 995.755  ops/s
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
