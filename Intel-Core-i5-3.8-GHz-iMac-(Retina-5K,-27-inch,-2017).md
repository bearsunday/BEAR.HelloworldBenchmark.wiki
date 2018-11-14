# Benchmark

## Environment

Intel Core i5 3.8 GHz iMac (Retina 5K, 27-inch, 2017)

## Parameters

```
wrk -t4 -c100 -d10s {uri}
```
## 200 OK Test

Apache

```
Running 10s test @ http://127.0.0.1:80/
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   148.59ms  218.59ms   1.50s    83.57%
    Req/Sec     0.93k     0.87k    3.17k    80.43%
  30410 requests in 10.03s, 8.70MB read
Requests/sec:   3030.46
Transfer/sec:      0.87MB
```

Swoole

```
Running 10s test @ http://127.0.0.1:8080/
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     4.04ms    3.64ms  94.39ms   93.73%
    Req/Sec     6.80k     1.59k   11.92k    71.46%
  272695 requests in 10.10s, 52.01MB read
Requests/sec:  26994.03
Transfer/sec:      5.15MB
```

