## About  
* Inference Benchmark

## Components  
| Area | Task | Load | Reference Model | Parameters | GOPS per Input | Data Set | Quality Target | Metric |
| -- | -- | -- | -- | -- | -- | -- | -- | --|
| Vision | Image Classification | Heavy | [[ResNet-50]] v1.5 | 25.6 million | 7.8 | [[ImageNet]] (224x224) | 99% OF FP32 (76.456%) | Top-1 Accuracy |
| Vision | Image Classification | Light | [[MobileNet-v1]] 224 | 4.2 million | 1.138 | [[ImageNet]] (224x224) | 98% OF FP32 (71.676%) | Top-1 Accuracy |
| Vision | Object detection | Heavy | [[SSD]]-ResNet34 | 36.3 million | 433 | [[COCO]] (1200x1200) | 99% OF FP32 | 0.20 MAP |
| Vision | Object detection | Light | [[SSD]]-MobileNet-V1 | 6.91 million | 2.47 | [[COCO]] (300x300) | 99% OF FP32 | 0.22 MAP |
| Language | Machine translation | ? | GNMT | 210 million | | WMT16 EN-DE | 99% OF FP32 | 23.9 SacreBleu |


## Scenarios and Metrics
### Single stream
* Represents one inference query stream with a query sample size of one, reflecting the many client applications where responsiveness is critical.
* Query generation: Sequential
* Metric: 90th-percentile latency
* Examples: Typing Autocomplete, Real-Time AR
### Multiple stream 
* Applications with a stream of queries, but each query comprises multiple inferences
* Typical industrial-automation and remote-sensing applications
* For example, many autonomous vehicles analyze frames from six to eight cameras that stream simultaneously.
* Query generation: A new query comprising N input samples at a fixed time interval
* Metric: Number of streams that the system supports while meeting the QoS requirement
### Server
* For online server applications where query arrival is random and latency is important
* Query generation: Poisson distribution
* Metric: Queries per second achievable while meeting the QoS requirement
* Example: Almost every consumer-facing website

### Offline
* Batch-processing applications where all the input data is immediately available and latency is unconstrained.
* How: All queries at the start (BATCH)
* Metric: Throughput
* Example: Photo Categorization

## Closed vs Open systems 
Closed division - For comparison of different systems
* Same models, data sets, and quality targets to ensure comparability across wildly different architectures. 

Open division - For fostering innovation
* Innovation in ML systems, algorithms, optimization, and hardware/software co-design. 
* Same ML task but can change the model architecture and the quality targets

## Further information  
* [[ MLPerf Inference Benchmark Paper | https://edge.seas.harvard.edu/files/edge/files/mlperf_inference.pdf]]

## See also 
* [[MLPerf Training]]
* [[ResNet-50]] | [[MobileNets]] | [[SSD]]