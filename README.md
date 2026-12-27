# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-27T09:35:10Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.06K | ± 821.18 | ops/s | **fastest** |
| prometheusInc | 33.02K | ± 89.62 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 32.96K | ± 791.15 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.51K | ± 985.81 | ops/s | 1.0x slower |
| simpleclientAdd | 7.54K | ± 114.84 | ops/s | 4.5x slower |
| simpleclientInc | 7.50K | ± 37.71 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.45K | ± 61.77 | ops/s | 4.6x slower |
| openTelemetryIncNoLabels | 905.03 | ± 7.71 | ops/s | 38x slower |
| openTelemetryInc | 896.43 | ± 56.61 | ops/s | 38x slower |
| openTelemetryAdd | 873.13 | ± 57.04 | ops/s | 39x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.27K | ± 71.69 | ops/s | **fastest** |
| prometheusClassic | 2.79K | ± 131.09 | ops/s | 1.9x slower |
| prometheusNative | 1.91K | ± 151.17 | ops/s | 2.8x slower |
| openTelemetryClassic | 343.94 | ± 22.64 | ops/s | 15x slower |
| openTelemetryExponential | 301.37 | ± 10.43 | ops/s | 17x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 436.68K | ± 5.94K | ops/s | **fastest** |
| prometheusWriteToByteArray | 424.37K | ± 4.19K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 403.76K | ± 3.97K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 403.16K | ± 2.27K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32961.648    ± 791.151  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15        873.131     ± 57.041  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15        896.426     ± 56.607  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15        905.028      ± 7.710  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34058.719    ± 821.180  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33019.359     ± 89.618  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32509.915    ± 985.809  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7540.886    ± 114.838  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7504.037     ± 37.712  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7446.086     ± 61.765  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        343.942     ± 22.638  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        301.373     ± 10.434  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2792.997    ± 131.093  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1907.267    ± 151.171  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5265.938     ± 71.695  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     403758.919   ± 3971.560  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     403161.649   ± 2267.785  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     424369.228   ± 4193.988  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     436677.521   ± 5937.811  ops/s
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
