# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-30T12:27:00Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 35.24K | ± 2.06K | ops/s | **fastest** |
| prometheusAdd | 34.10K | ± 244.06 | ops/s | 1.0x slower |
| prometheusInc | 33.50K | ± 423.50 | ops/s | 1.1x slower |
| prometheusNoLabelsInc | 32.87K | ± 1.48K | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 7.62K | ± 69.65 | ops/s | 4.6x slower |
| simpleclientInc | 7.52K | ± 169.49 | ops/s | 4.7x slower |
| simpleclientAdd | 7.52K | ± 56.58 | ops/s | 4.7x slower |
| openTelemetryIncNoLabels | 941.60 | ± 79.74 | ops/s | 37x slower |
| openTelemetryInc | 904.04 | ± 48.12 | ops/s | 39x slower |
| openTelemetryAdd | 888.02 | ± 44.43 | ops/s | 40x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.26K | ± 87.71 | ops/s | **fastest** |
| prometheusClassic | 2.99K | ± 92.61 | ops/s | 1.8x slower |
| prometheusNative | 1.87K | ± 129.92 | ops/s | 2.8x slower |
| openTelemetryClassic | 335.86 | ± 7.80 | ops/s | 16x slower |
| openTelemetryExponential | 270.50 | ± 17.64 | ops/s | 19x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 425.72K | ± 5.55K | ops/s | **fastest** |
| prometheusWriteToNull | 424.12K | ± 1.51K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 406.66K | ± 6.95K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 400.29K | ± 1.90K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      35244.231   ± 2055.336  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        888.021     ± 44.426  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        904.045     ± 48.123  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        941.599     ± 79.739  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34100.077    ± 244.062  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33498.206    ± 423.498  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32867.355   ± 1482.225  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7519.225     ± 56.584  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7523.717    ± 169.485  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7616.878     ± 69.653  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        335.856      ± 7.801  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        270.497     ± 17.643  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2987.990     ± 92.607  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1871.989    ± 129.921  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5255.121     ± 87.706  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     400294.424   ± 1898.300  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     406663.253   ± 6953.201  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     425723.157   ± 5550.656  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     424120.479   ± 1510.938  ops/s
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
