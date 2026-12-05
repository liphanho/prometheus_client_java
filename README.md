# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-05T11:34:11Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 34.33K | ± 1.53K | ops/s | **fastest** |
| prometheusAdd | 34.06K | ± 119.32 | ops/s | 1.0x slower |
| prometheusInc | 32.95K | ± 192.74 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 31.93K | ± 113.21 | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 7.55K | ± 34.62 | ops/s | 4.5x slower |
| simpleclientInc | 7.48K | ± 19.79 | ops/s | 4.6x slower |
| simpleclientAdd | 7.48K | ± 126.08 | ops/s | 4.6x slower |
| openTelemetryInc | 992.56 | ± 36.25 | ops/s | 35x slower |
| openTelemetryIncNoLabels | 976.29 | ± 33.54 | ops/s | 35x slower |
| openTelemetryAdd | 960.94 | ± 45.19 | ops/s | 36x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.21K | ± 57.86 | ops/s | **fastest** |
| prometheusClassic | 2.93K | ± 157.66 | ops/s | 1.8x slower |
| prometheusNative | 2.00K | ± 122.70 | ops/s | 2.6x slower |
| openTelemetryClassic | 359.13 | ± 8.25 | ops/s | 15x slower |
| openTelemetryExponential | 306.56 | ± 10.62 | ops/s | 17x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 429.12K | ± 4.88K | ops/s | **fastest** |
| prometheusWriteToNull | 428.93K | ± 856.92 | ops/s | 1.0x slower |
| openMetricsWriteToNull | 406.29K | ± 5.22K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 401.73K | ± 2.18K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34328.778   ± 1525.454  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        960.936     ± 45.193  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        992.557     ± 36.252  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        976.285     ± 33.536  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34061.288    ± 119.320  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32953.211    ± 192.737  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      31926.455    ± 113.209  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7475.433    ± 126.084  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7480.938     ± 19.794  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7552.993     ± 34.615  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        359.135      ± 8.249  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        306.559     ± 10.617  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2929.078    ± 157.660  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2003.193    ± 122.699  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5214.229     ± 57.859  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     401734.690   ± 2179.148  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     406294.630   ± 5224.669  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     429119.311   ± 4877.434  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     428928.049    ± 856.924  ops/s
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
