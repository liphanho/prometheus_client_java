# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-14T18:13:05Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 76.47K | ± 650.99 | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.70K | ± 998.73 | ops/s | 1.1x slower |
| prometheusAdd | 62.41K | ± 290.96 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 56.80K | ± 560.26 | ops/s | 1.3x slower |
| simpleclientInc | 7.89K | ± 161.05 | ops/s | 9.7x slower |
| simpleclientNoLabelsInc | 7.77K | ± 203.30 | ops/s | 9.8x slower |
| simpleclientAdd | 7.63K | ± 289.51 | ops/s | 10x slower |
| openTelemetryAdd | 1.74K | ± 106.07 | ops/s | 44x slower |
| openTelemetryInc | 1.69K | ± 11.32 | ops/s | 45x slower |
| openTelemetryIncNoLabels | 1.66K | ± 13.42 | ops/s | 46x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.79K | ± 153.12 | ops/s | **fastest** |
| prometheusClassic | 4.90K | ± 13.21 | ops/s | 1.2x slower |
| prometheusNative | 3.95K | ± 27.60 | ops/s | 1.5x slower |
| openTelemetryClassic | 769.65 | ± 40.01 | ops/s | 7.5x slower |
| openTelemetryExponential | 652.10 | ± 18.68 | ops/s | 8.9x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 760.73K | ± 18.70K | ops/s | **fastest** |
| prometheusWriteToByteArray | 740.69K | ± 5.60K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 693.52K | ± 7.16K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 667.87K | ± 8.50K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56796.043    ± 560.255  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1744.036    ± 106.069  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1687.073     ± 11.322  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1663.620     ± 13.424  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62412.390    ± 290.959  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76467.923    ± 650.992  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66702.874    ± 998.727  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7628.859    ± 289.510  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7893.664    ± 161.047  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7768.128    ± 203.305  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        769.646     ± 40.008  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        652.096     ± 18.685  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       4899.522     ± 13.214  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3952.433     ± 27.602  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5789.838    ± 153.124  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     667872.212   ± 8502.980  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     693518.575   ± 7160.868  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     740689.078   ± 5597.772  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     760727.668  ± 18701.384  ops/s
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
