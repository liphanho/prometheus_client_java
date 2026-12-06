# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-06T11:14:47Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.29K | ± 303.13 | ops/s | **fastest** |
| prometheusNoLabelsInc | 56.31K | ± 1.47K | ops/s | 1.2x slower |
| prometheusAdd | 51.00K | ± 619.87 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 50.13K | ± 914.62 | ops/s | 1.3x slower |
| simpleclientInc | 6.45K | ± 176.29 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 6.30K | ± 155.83 | ops/s | 11x slower |
| simpleclientAdd | 6.15K | ± 184.76 | ops/s | 11x slower |
| openTelemetryAdd | 1.53K | ± 223.45 | ops/s | 43x slower |
| openTelemetryIncNoLabels | 1.41K | ± 133.96 | ops/s | 47x slower |
| openTelemetryInc | 1.29K | ± 23.99 | ops/s | 51x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.22K | ± 33.56 | ops/s | **fastest** |
| simpleclient | 4.32K | ± 128.22 | ops/s | 1.2x slower |
| prometheusNative | 2.94K | ± 156.93 | ops/s | 1.8x slower |
| openTelemetryClassic | 685.42 | ± 43.19 | ops/s | 7.6x slower |
| openTelemetryExponential | 578.11 | ± 43.71 | ops/s | 9.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 489.00K | ± 5.31K | ops/s | **fastest** |
| prometheusWriteToByteArray | 488.74K | ± 10.99K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 473.75K | ± 6.50K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 467.91K | ± 2.55K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      50127.409    ± 914.615  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1534.146    ± 223.454  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1289.406     ± 23.986  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1411.393    ± 133.962  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51001.825    ± 619.873  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66285.891    ± 303.126  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56310.878   ± 1471.815  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6148.264    ± 184.763  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6454.167    ± 176.287  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6297.671    ± 155.834  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        685.420     ± 43.188  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        578.111     ± 43.705  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5215.177     ± 33.559  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2943.775    ± 156.929  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4316.444    ± 128.217  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     467907.089   ± 2545.837  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     473751.714   ± 6504.847  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     488735.519  ± 10989.140  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     489001.452   ± 5308.740  ops/s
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
