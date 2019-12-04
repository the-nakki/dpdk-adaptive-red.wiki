# Welcome to the dpdk-adaptive-red wiki!

## About Adaptive RED
Adaptive RED(Random Early Detection) is an algorithm used in packet scheduling to control network traffic. In ARED, the parameters are automatically adjusted based on the prevailing traffic conditions. The main purpose of the RED algorithm is to achieve a low delay for packets queued in the network and obtain maximum throughput in the link.

Congestion algorithms are used to reduce latency by randomising the dropping of packets. When the egress traffic is high then the queue in the router gets filled and therefore there is no place for the incoming packets. This is where RED algorithm comes into place.

In the traditional RED mechanism the selection of parameters has to be done manually, which is difficult. For low loads(high _p<sub>max</sub>_) , the average queue length oscillates around the minimum threshold _min<sub>th</sub>_ . For high loads(low _p<sub>max</sub>_), it oscillates around the maximum threshold _max<sub>th</sub>_ .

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

To implement ARED algorithm in DPDK, we had to use a DPDK timer. We created a function adaptive_red_timer and we used rte_timer_reset_sync function included in rte_timer.h file. We made this timer call our adaptive red function after a period of 0.5 seconds(used in the adaptive red paper we referenced). 

To check the implementation we were required to run QOS and install packet generator. We created a virtual machine containing Linux OS and installed DPDK on the VM. On our native linux OS we installed packetGen and set it up. We attempted to install Hugepages on the VM but we faced difficulty here.