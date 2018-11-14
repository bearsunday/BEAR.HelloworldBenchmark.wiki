# Benchmark

## Environment

Intel Core i5 3.8 GHz iMac (Retina 5K, 27-inch, 2017)

## Parameters

```
wrk -t4 -c10 -d10s {uri}
```
## 200 OK Test

```
wrk -t4 -c10 -d10s {uri}
```

Apache

```
Running 10s test @ http://127.0.0.1:80/
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    16.82ms   33.61ms 251.70ms   86.74%
    Req/Sec   773.95    380.71     1.59k    65.74%
  30775 requests in 10.04s, 8.81MB read
Requests/sec:   3065.97
Transfer/sec:      0.88MB
```

Swoole

```
http://127.0.0.1:8080
Running 10s test @ http://127.0.0.1:8080/
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   340.88us  748.01us  32.02ms   98.91%
    Req/Sec     6.92k     2.29k   11.89k    64.27%
  277701 requests in 10.10s, 52.97MB read
Requests/sec:  27495.03

```

