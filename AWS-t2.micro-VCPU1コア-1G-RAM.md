# Benchmark

## Environment

AWS t2.micro VCPU1コア 1G RAM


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
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    23.43ms   81.60ms   1.01s    97.72%
    Req/Sec   159.71     26.18   250.00     76.75%
  6399 requests in 10.06s, 1.09MB read
Requests/sec:    636.03
Transfer/sec:    111.29KB
```

Swoole

```
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     5.69ms    0.89ms  15.01ms   78.23%
    Req/Sec   352.30     32.49   424.00     74.25%
  14051 requests in 10.02s, 2.68MB read
Requests/sec:   1402.13
Transfer/sec:    273.85KB
```

## 304 Not-Modified Test

```
wrk -t4 -c10 -d10s -H 'if-none-match:4025730522' {uri}
```
200 OK Testとほぼ変わらず