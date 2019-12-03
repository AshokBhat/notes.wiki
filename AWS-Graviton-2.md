## About
* Second generation Graviton processor
* Target segments
> "We're going big for our customers and our internal workloads," said Raj Pai, vice president of AWS EC2.
## Graviton 1 vs 2
| Area | Graviton A1 | Graviton 2|
|-|-|-|
|Instances|a1|m6g, c6g, r6g|
|vCPUs|16|64|
|Process|16nm|7nm|
|Transistors|~5 billion|~30 billion|
|Core|Cortex A72|Neoverse N1|
|Memory channels||8 DDR4-3200 channels|
|L2 cache per core | | 1MB|
|L3 cache| | 32MB|
|PCIe lanes| | 64 PCIe4 |
|EBS bandwidth||18Gbps|
|Networking bandwidth||25Gbps |
|Memory||up to 512GB|

### Performance comparison
| Area | Graviton A1 | Graviton 2|
|-|-|-|
| Overall|1x|7x|
|Per Core|1x|2x|
|Memory|1x|5x||


## EC2 instances


### Graviton series
![AWS Graviton](https://zdnet3.cbsistatic.com/hub/i/2019/11/30/409055f2-7b8c-4fad-9eea-9c1722533f23/bc28fb5ae4deebc398beab60facdef3e/aws-gravitron-4.png)
### SPEC CPU 2017 
![SPEC CPU 2017](https://zdnet1.cbsistatic.com/hub/i/2019/11/30/3d951e9e-d550-4fb0-8ea4-dd74ee8627e6/17ba97951b8e4876f35ebadf1d31e10d/aws-graviton-spec1.png)
### SPEC JVM
![SPEC JVM](https://zdnet4.cbsistatic.com/hub/i/2019/11/30/95619a87-7f84-4356-9c0e-577a5db9ad7b/7579845ade7d33a7bff742aa6208eba2/aws-graviton-spec-2.png)
### Machine Learning
![ML](https://zdnet3.cbsistatic.com/hub/i/2019/11/30/907edb6a-fc9b-4629-9ef2-29ba30a784c1/804e95f2459dd42460353d4d3482a12d/aws-graviton-spec-5.png)
## See also
* Hardware - [[Arm]] | [[Intel]] | [[AMD]]