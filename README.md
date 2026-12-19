# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-19T08:47:11Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 76.92K | ± 1.57K | ops/s | **fastest** |
| prometheusNoLabelsInc | 65.95K | ± 754.08 | ops/s | 1.2x slower |
| prometheusAdd | 62.20K | ± 321.31 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 55.95K | ± 1.28K | ops/s | 1.4x slower |
| simpleclientInc | 7.92K | ± 91.17 | ops/s | 9.7x slower |
| simpleclientNoLabelsInc | 7.72K | ± 281.35 | ops/s | 10.0x slower |
| simpleclientAdd | 7.34K | ± 381.49 | ops/s | 10x slower |
| openTelemetryInc | 1.74K | ± 24.89 | ops/s | 44x slower |
| openTelemetryAdd | 1.65K | ± 155.56 | ops/s | 47x slower |
| openTelemetryIncNoLabels | 1.58K | ± 50.73 | ops/s | 49x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.73K | ± 183.02 | ops/s | **fastest** |
| prometheusClassic | 5.15K | ± 408.73 | ops/s | 1.1x slower |
| prometheusNative | 3.89K | ± 136.87 | ops/s | 1.5x slower |
| openTelemetryClassic | 748.81 | ± 19.05 | ops/s | 7.7x slower |
| openTelemetryExponential | 655.39 | ± 2.68 | ops/s | 8.7x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 758.35K | ± 20.11K | ops/s | **fastest** |
| prometheusWriteToByteArray | 748.55K | ± 7.66K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 687.18K | ± 10.90K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 672.85K | ± 12.94K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      55952.098   ± 1282.197  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1653.971    ± 155.559  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1742.306     ± 24.892  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1582.137     ± 50.727  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62201.632    ± 321.308  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76919.114   ± 1566.988  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      65945.999    ± 754.083  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7342.513    ± 381.487  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7915.513     ± 91.171  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7719.787    ± 281.350  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        748.807     ± 19.047  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        655.390      ± 2.680  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5148.344    ± 408.731  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3893.371    ± 136.869  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5729.308    ± 183.018  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     672852.325  ± 12939.486  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     687184.702  ± 10904.653  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     748549.428   ± 7657.464  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     758349.743  ± 20109.222  ops/s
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
