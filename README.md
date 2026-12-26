# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-26T09:31:07Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 34.28K | ± 2.16K | ops/s | **fastest** |
| prometheusAdd | 33.85K | ± 353.42 | ops/s | 1.0x slower |
| prometheusInc | 33.22K | ± 827.03 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.51K | ± 1.13K | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 7.45K | ± 88.33 | ops/s | 4.6x slower |
| simpleclientInc | 7.43K | ± 50.23 | ops/s | 4.6x slower |
| simpleclientAdd | 7.41K | ± 69.18 | ops/s | 4.6x slower |
| openTelemetryIncNoLabels | 987.21 | ± 67.96 | ops/s | 35x slower |
| openTelemetryAdd | 972.53 | ± 49.20 | ops/s | 35x slower |
| openTelemetryInc | 934.84 | ± 40.14 | ops/s | 37x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.30K | ± 30.38 | ops/s | **fastest** |
| prometheusClassic | 2.68K | ± 122.04 | ops/s | 2.0x slower |
| prometheusNative | 1.80K | ± 24.38 | ops/s | 2.9x slower |
| openTelemetryClassic | 353.11 | ± 9.04 | ops/s | 15x slower |
| openTelemetryExponential | 315.92 | ± 34.86 | ops/s | 17x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 441.92K | ± 8.94K | ops/s | **fastest** |
| prometheusWriteToByteArray | 439.87K | ± 9.35K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 415.45K | ± 8.53K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 407.26K | ± 3.73K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34280.997   ± 2164.300  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        972.526     ± 49.204  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        934.845     ± 40.140  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        987.214     ± 67.957  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33850.146    ± 353.417  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33222.451    ± 827.028  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32505.868   ± 1127.450  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7405.113     ± 69.182  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7425.149     ± 50.231  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7449.577     ± 88.332  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        353.111      ± 9.036  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        315.920     ± 34.856  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2679.634    ± 122.038  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1799.617     ± 24.377  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5296.509     ± 30.377  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     407261.392   ± 3729.053  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     415454.903   ± 8534.804  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     439868.004   ± 9352.883  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     441921.166   ± 8942.695  ops/s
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
