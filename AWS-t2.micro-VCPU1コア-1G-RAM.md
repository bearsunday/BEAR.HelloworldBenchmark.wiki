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
wrk -t4 -c400 -d10s {uri}

Running 10s test @ http://swoolebench.bitnauts.co.jp:80/
  4 threads and 400 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    84.05ms   32.62ms   1.39s    91.72%
    Req/Sec   246.06    108.09   505.00     65.56%
  9740 requests in 10.08s, 1.66MB read
  Socket errors: connect 153, read 0, write 0, timeout 116
Requests/sec:    966.30
Transfer/sec:    169.03KB
```

Swoole

```
  4 threads and 400 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    39.22ms   50.46ms 910.47ms   97.93%
    Req/Sec     1.77k   288.92     2.24k    61.87%
  70194 requests in 10.03s, 13.39MB read
  Socket errors: connect 153, read 0, write 0, timeout 0
Requests/sec:   6998.46
Transfer/sec:      1.33MB
```
