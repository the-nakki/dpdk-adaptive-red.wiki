# Welcome to the dpdk-adaptive-red wiki!

## About Adaptive RED
Adaptive RED(Random Early Detection) is an algorithm used in packet scheduling to control network traffic. In ARED, the parameters are automatically adjusted based on the prevailing traffic conditions. The main purpose of the RED algorithm is to achieve a low delay for packets queued in the network and obtain maximum throughput in the link.

In the traditional RED machanism the selection of parameters has to be done manually, which is difficult. For low loads(high _p<sub>max</sub>_) , the average queue length oscillates around the minimum threshold _min<sub>th</sub>_ . For high loads(low _p<sub>max</sub>_), it oscillates around the maximum threshold _max<sub>th</sub>_ .

In the ARED algorithm _p<sub>max</sub>_ changes in the router operation, so that the average queue length is maintained between _min<sub>th</sub>_ and _max<sub>th</sub>_. This reduces variability in queue delays and reduces the amount of dropped packets.


### The ARED algorithm
```
Every interval seconds
    if (avg > target and pmax <= 0.5):
        pmax <- pmax + alfa        //increase pmax
    else if (avg < target and pmax >= 0.01)
        pmax <- pmax * beta        //decrease pmax
```
* avg = average queue length
* interval = the time at which calculations are carried out
* target = the factor avg seeks to achieve
* alfa = increment factor
* beta = decrement factor