## About  
* Inference Benchmark

## Components  
* Vision: Image Classification : [[ResNet-50]] v1.5, MobileNet-v1
* Vision: Object detection: [[SSD]]-RESNET34, [[SSD]]-MOBILENET-V1
* Language: Machine Translation - GNMT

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