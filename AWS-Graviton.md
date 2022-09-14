## Graviton series
* First-generation  - a1
* Second-generation - m6g, c6g, r6g
* Third-generation - c7g

### Graviton series
| Area | Graviton A1 | Graviton 2| Graviton 3|
|-|-|-|-|
|Instances|a1|m6g, c6g, r6g|c7g|
|vCPUs|16|64|64|
|Process|16nm|7nm|5nm|
|Transistors|~5 billion|~30 billion|~55 billion|
|Core|[[Cortex A72]]|[[Neoverse N1]]|[[Neoverse V1]]|
|Memory channels||8 DDR4-3200 channels| 8 DDR5-4800 channels  |
|L2 cache per core |0.5MB? | 1MB|?|
|L3 cache| | 32MB|?
|PCIe lanes| | 64 PCIe4 | PCIe5|
|EBS bandwidth|3.5Gbps|18Gbps||
|Networking bandwidth|10Gbps|25Gbps ||
|Memory| up to 32GB |up to 512GB||

### Performance comparison
| Area | Graviton A1 | Graviton 2|
|-|-|-|
| Overall|1x|7x|
|Per Core|1x|2x|
|Memory|1x|5x||


### Graviton2 - EC2 instances
* m6g - For general purpose
* c6g - For compute-optimized workloads - HPC, Machine learning inference
* r6g - For memory-optimized workloads
* t4g - For burstable general-purpose workloads


### Graviton2 - Launch slides
![SPEC CPU 2017](https://www.zdnet.com/a/img/resize/c8d21a32975059f2d97431256ce0aa3095eb255d/2019/11/30/3d951e9e-d550-4fb0-8ea4-dd74ee8627e6/aws-graviton-spec1.png?fit=bounds&auto=webp)
![ML](https://www.zdnet.com/a/img/resize/877fb92adea34c7e33f30da4759422aab2af7aaf/2019/11/30/907edb6a-fc9b-4629-9ef2-29ba30a784c1/aws-graviton-spec-5.png?fit=bounds&auto=webp)

### Graviton3 - Launch slides
![Memory](https://3s81si1s5ygj3mzby34dq6qf-wpengine.netdna-ssl.com/wp-content/uploads/2021/12/aws-graviton3-memory-bandwidth.jpg)
![ML Inference](https://3s81si1s5ygj3mzby34dq6qf-wpengine.netdna-ssl.com/wp-content/uploads/2021/12/aws-graviton3-ml-performance.jpg)
![vs Graviton2](https://i2.wp.com/semianalysis.com/wp-content/uploads/2021/12/7.jpg?w=2048&ssl=1)
![Bert uplift](https://scr3.golem.de/screenshots/2203/AWS-Graviton3-Deep-Dive/thumb620/Graviton3-15.png)

## See also
* [[AWS SageMaker]] | [[AWS Lambda]]
* [[Amazon EC2]] | [[AWS Elastic Inference]]
* [[AWS Graviton]] | [[AWS Inferentia]]

## Other CPU vendors
* x86 CPU : [[Intel]] | [[AMD]]
* [[Arm]] CPU: [[AWS]] | [[Marvell]] | [[Fujitsu]] | [[Huawei]] | [[NVIDIA]] | [[Ampere|Ampere Computing]]

