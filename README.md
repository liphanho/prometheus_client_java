# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-30T10:17:36Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.16K | ± 1.04K | ops/s | **fastest** |
| codahaleIncNoLabels | 33.23K | ± 1.47K | ops/s | 1.0x slower |
| prometheusInc | 32.65K | ± 697.75 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.28K | ± 805.24 | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 7.53K | ± 17.15 | ops/s | 4.5x slower |
| simpleclientInc | 7.50K | ± 44.49 | ops/s | 4.6x slower |
| simpleclientAdd | 7.45K | ± 47.97 | ops/s | 4.6x slower |
| openTelemetryAdd | 961.54 | ± 27.97 | ops/s | 36x slower |
| openTelemetryIncNoLabels | 933.39 | ± 61.71 | ops/s | 37x slower |
| openTelemetryInc | 921.46 | ± 14.82 | ops/s | 37x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.24K | ± 38.56 | ops/s | **fastest** |
| prometheusClassic | 2.91K | ± 306.88 | ops/s | 1.8x slower |
| prometheusNative | 1.98K | ± 113.34 | ops/s | 2.6x slower |
| openTelemetryClassic | 367.89 | ± 17.79 | ops/s | 14x slower |
| openTelemetryExponential | 278.22 | ± 19.01 | ops/s | 19x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 429.55K | ± 3.05K | ops/s | **fastest** |
| prometheusWriteToByteArray | 428.60K | ± 2.14K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 401.20K | ± 1.09K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 400.15K | ± 1.78K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33231.226   ± 1468.363  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        961.535     ± 27.966  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        921.462     ± 14.822  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        933.386     ± 61.711  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34163.765   ± 1040.165  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32653.810    ± 697.748  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32277.160    ± 805.243  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7448.465     ± 47.975  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7495.717     ± 44.491  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7527.205     ± 17.152  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        367.892     ± 17.788  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        278.222     ± 19.014  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2914.933    ± 306.879  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1979.817    ± 113.343  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5236.019     ± 38.562  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     400146.581   ± 1779.324  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     401202.265   ± 1089.276  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     428598.306   ± 2135.441  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     429549.800   ± 3052.629  ops/s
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
