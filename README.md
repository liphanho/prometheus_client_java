# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2027-01-01T10:39:34Z
- **Commit:** [`8c1cf17`](https://github.com/liphanho/prometheus_client_java/commit/8c1cf1747c382cf80c40e88b7114125976ebd9c4)
- **JDK:** 25.0.2 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 63.34K | ± 4.60K | ops/s | **fastest** |
| prometheusNoLabelsInc | 55.98K | ± 688.80 | ops/s | 1.1x slower |
| prometheusAdd | 50.03K | ± 740.18 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 49.34K | ± 2.49K | ops/s | 1.3x slower |
| simpleclientInc | 6.55K | ± 111.51 | ops/s | 9.7x slower |
| simpleclientNoLabelsInc | 6.22K | ± 236.39 | ops/s | 10x slower |
| simpleclientAdd | 5.91K | ± 115.94 | ops/s | 11x slower |
| openTelemetryAdd | 1.24K | ± 359.15 | ops/s | 51x slower |
| openTelemetryIncNoLabels | 1.19K | ± 94.00 | ops/s | 53x slower |
| openTelemetryInc | 1.15K | ± 120.19 | ops/s | 55x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.33K | ± 119.86 | ops/s | **fastest** |
| simpleclient | 4.32K | ± 77.13 | ops/s | 1.2x slower |
| prometheusNative | 2.69K | ± 473.38 | ops/s | 2.0x slower |
| openTelemetryClassic | 692.45 | ± 57.91 | ops/s | 7.7x slower |
| openTelemetryExponential | 579.90 | ± 24.33 | ops/s | 9.2x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 446.63K | ± 7.35K | ops/s | **fastest** |
| openMetricsWriteToNull | 439.47K | ± 9.35K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 438.65K | ± 5.02K | ops/s | 1.0x slower |
| prometheusWriteToByteArray | 436.95K | ± 19.29K | ops/s | 1.0x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      49341.653   ± 2491.438  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       1238.093    ± 359.153  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1154.149    ± 120.186  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1188.909     ± 94.005  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50030.914    ± 740.181  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      63344.766   ± 4604.539  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55981.185    ± 688.804  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       5906.298    ± 115.938  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6552.196    ± 111.511  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6217.734    ± 236.385  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        692.447     ± 57.913  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        579.900     ± 24.328  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5334.252    ± 119.859  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2685.269    ± 473.384  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4316.057     ± 77.125  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     438650.687   ± 5022.876  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     439469.918   ± 9345.608  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     436945.491  ± 19293.363  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     446627.973   ± 7348.656  ops/s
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
