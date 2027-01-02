# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2027-01-02T10:07:00Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 26.63K | ± 127.49 | ops/s | **fastest** |
| prometheusNoLabelsInc | 25.81K | ± 48.51 | ops/s | 1.0x slower |
| prometheusInc | 25.53K | ± 247.31 | ops/s | 1.0x slower |
| prometheusAdd | 24.72K | ± 435.69 | ops/s | 1.1x slower |
| simpleclientInc | 6.32K | ± 76.61 | ops/s | 4.2x slower |
| simpleclientNoLabelsInc | 6.32K | ± 30.70 | ops/s | 4.2x slower |
| simpleclientAdd | 5.97K | ± 47.57 | ops/s | 4.5x slower |
| openTelemetryIncNoLabels | 1.03K | ± 99.86 | ops/s | 26x slower |
| openTelemetryAdd | 1.00K | ± 59.71 | ops/s | 27x slower |
| openTelemetryInc | 995.93 | ± 72.69 | ops/s | 27x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 3.98K | ± 60.92 | ops/s | **fastest** |
| prometheusClassic | 2.50K | ± 274.76 | ops/s | 1.6x slower |
| prometheusNative | 1.84K | ± 42.13 | ops/s | 2.2x slower |
| openTelemetryClassic | 398.26 | ± 15.93 | ops/s | 10.0x slower |
| openTelemetryExponential | 343.18 | ± 29.56 | ops/s | 12x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 286.98K | ± 2.17K | ops/s | **fastest** |
| prometheusWriteToByteArray | 284.76K | ± 3.73K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 273.76K | ± 703.54 | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 270.99K | ± 1.42K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      26634.632    ± 127.489  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1004.146     ± 59.708  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        995.933     ± 72.695  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1026.048     ± 99.856  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      24716.134    ± 435.693  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      25529.000    ± 247.307  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      25813.130     ± 48.509  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       5965.376     ± 47.571  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6324.105     ± 76.611  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6320.285     ± 30.701  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        398.257     ± 15.935  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        343.180     ± 29.561  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2496.448    ± 274.755  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1843.072     ± 42.131  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       3978.953     ± 60.922  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     270989.835   ± 1415.873  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     273757.409    ± 703.535  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     284758.670   ± 3725.947  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     286979.189   ± 2170.190  ops/s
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
