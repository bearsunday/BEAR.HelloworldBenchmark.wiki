# Benchmark

## Environment

AWS t2.micro VCPU1コア 1G RAM


## Parameters

```
wrk -t4 -c100 -d10s {uri}
```
## 200 OK Test

```
wrk -t4 -c100 -d10s {uri}
```

Apache

```
Running 10s test @ http://swoolebench.bitnauts.co.jp:80/
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    55.08ms  112.81ms   1.93s    98.32%
    Req/Sec   273.37    175.39     0.93k    67.53%
  9542 requests in 10.10s, 1.63MB read
  Socket errors: connect 0, read 0, write 0, timeout 112
Requests/sec:    944.96
Transfer/sec:    165.27KB
```

Swoole

```
Running 10s test @ http://swoolebench.bitnauts.co.jp:8080/
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    15.01ms    2.39ms  32.02ms   73.64%
    Req/Sec     1.66k   116.07     1.91k    86.25%
  66327 requests in 10.02s, 12.65MB read
Requests/sec:   6622.09
```
