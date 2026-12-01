# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-01T20:01:08Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.44K | ± 542.04 | ops/s | **fastest** |
| prometheusNoLabelsInc | 64.96K | ± 518.74 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 62.04K | ± 2.72K | ops/s | 1.1x slower |
| prometheusAdd | 58.87K | ± 2.90K | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 10.46K | ± 201.94 | ops/s | 6.4x slower |
| simpleclientInc | 10.39K | ± 121.44 | ops/s | 6.4x slower |
| simpleclientAdd | 10.35K | ± 235.49 | ops/s | 6.4x slower |
| openTelemetryIncNoLabels | 2.17K | ± 391.39 | ops/s | 31x slower |
| openTelemetryAdd | 2.16K | ± 240.45 | ops/s | 31x slower |
| openTelemetryInc | 2.03K | ± 214.71 | ops/s | 33x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 7.50K | ± 26.65 | ops/s | **fastest** |
| simpleclient | 6.72K | ± 103.44 | ops/s | 1.1x slower |
| prometheusNative | 5.41K | ± 191.08 | ops/s | 1.4x slower |
| openTelemetryClassic | 882.37 | ± 20.22 | ops/s | 8.5x slower |
| openTelemetryExponential | 705.58 | ± 10.04 | ops/s | 11x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 787.43K | ± 33.78K | ops/s | **fastest** |
| prometheusWriteToNull | 779.45K | ± 48.96K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 692.23K | ± 11.88K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 676.20K | ± 17.83K | ops/s | 1.2x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      62044.898   ± 2721.704  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2155.212    ± 240.447  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2026.303    ± 214.708  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2168.221    ± 391.389  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      58865.189   ± 2898.787  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66436.216    ± 542.044  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      64963.861    ± 518.736  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10353.735    ± 235.494  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      10393.323    ± 121.436  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10458.001    ± 201.943  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        882.369     ± 20.219  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        705.579     ± 10.044  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7499.625     ± 26.651  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       5408.690    ± 191.081  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6719.144    ± 103.438  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     692231.456  ± 11878.694  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     676197.777  ± 17828.151  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     787432.579  ± 33775.887  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     779447.291  ± 48958.709  ops/s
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
