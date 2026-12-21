# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-21T09:45:59Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 76.57K | ± 1.02K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.27K | ± 1.16K | ops/s | 1.2x slower |
| prometheusAdd | 63.04K | ± 603.32 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 57.05K | ± 283.01 | ops/s | 1.3x slower |
| simpleclientInc | 7.84K | ± 230.96 | ops/s | 9.8x slower |
| simpleclientNoLabelsInc | 7.63K | ± 222.65 | ops/s | 10x slower |
| simpleclientAdd | 7.48K | ± 193.91 | ops/s | 10x slower |
| openTelemetryIncNoLabels | 1.97K | ± 256.54 | ops/s | 39x slower |
| openTelemetryAdd | 1.75K | ± 109.96 | ops/s | 44x slower |
| openTelemetryInc | 1.72K | ± 180.08 | ops/s | 44x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.32K | ± 566.24 | ops/s | **fastest** |
| simpleclient | 5.83K | ± 140.39 | ops/s | 1.1x slower |
| prometheusNative | 3.99K | ± 16.65 | ops/s | 1.6x slower |
| openTelemetryClassic | 767.59 | ± 27.41 | ops/s | 8.2x slower |
| openTelemetryExponential | 616.03 | ± 13.46 | ops/s | 10x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 745.04K | ± 7.55K | ops/s | **fastest** |
| prometheusWriteToByteArray | 733.00K | ± 9.65K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 686.66K | ± 4.61K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 666.12K | ± 20.85K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      57047.118    ± 283.012  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1754.602    ± 109.963  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1721.391    ± 180.082  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1965.117    ± 256.540  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      63044.325    ± 603.317  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76572.653   ± 1019.367  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66271.500   ± 1156.034  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7479.174    ± 193.911  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7843.622    ± 230.955  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7632.331    ± 222.653  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        767.594     ± 27.412  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        616.032     ± 13.457  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6319.507    ± 566.241  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3991.890     ± 16.652  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5832.643    ± 140.392  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     666121.144  ± 20847.530  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     686661.280   ± 4614.563  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     733001.112   ± 9651.355  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     745040.515   ± 7547.731  ops/s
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
