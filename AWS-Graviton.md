## Graviton series
* First-generation  - a1
* Second-generation - m6g, c6g, r6g
* Third-generation - c7g

### Graviton 1 vs 2 Specification
| Area | Graviton A1 | Graviton 2| Graviton 3|
|-|-|-|-|
|Instances|a1|m6g, c6g, r6g|c7g|
|vCPUs|16|64|64|
|Process|16nm|7nm|5nm|
|Transistors|~5 billion|~30 billion|50 billion|
|Core|[[Cortex A72]]|[[Neoverse N1]]|?|
|Memory channels||8 DDR4-3200 channels| DDR5 |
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

#### Free trial
* Until Dec 31st 2020, all new and existing AWS customers can try the t4g.micro (2 core) instances free for up to 750 hours per month. 
* During the free-trial period, customers who run a t4g.micro instance will automatically get 750 free hours per month deducted from their monthly bill through Dec 2020

### Graviton2 - SPEC CPU 2017 
![SPEC CPU 2017](https://zdnet1.cbsistatic.com/hub/i/2019/11/30/3d951e9e-d550-4fb0-8ea4-dd74ee8627e6/17ba97951b8e4876f35ebadf1d31e10d/aws-graviton-spec1.png)
### Graviton2 Machine Learning
![ML](https://zdnet3.cbsistatic.com/hub/i/2019/11/30/907edb6a-fc9b-4629-9ef2-29ba30a784c1/804e95f2459dd42460353d4d3482a12d/aws-graviton-spec-5.png)

### Graviton2 - Target segments
> "We're going big for our customers and our internal workloads," said Raj Pai, vice president of AWS EC2.

> Ed Hunter, Director of Performance and operating systems at Netflix. “We tested the new M6g instances using industry-standard LMbench and certain Java benchmarks and saw up to 50% improvement over M5 instances. We’re excited about the introduction of AWS Graviton2-based Amazon EC2 instances.”

## See also
* [[AWS SageMaker]] | [[AWS Lambda]]
* [[Amazon EC2]] | [[AWS Elastic Inference]]
* [[AWS Graviton]] | [[AWS Inferentia]]

## Other CPU vendors
* x86 CPU : [[Intel]] | [[AMD]]
* [[Arm]] CPU: [[AWS]] | [[Marvell]] | [[Fujitsu]] | [[Huawei]] | [[NVIDIA]] | [[Ampere|Ampere Computing]]

