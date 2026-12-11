Benchmarking Consistent Media Generation on Serverless GPUs

Objective

The objective of this experiment was to evaluate reproducibility, inference latency, cold-start overhead, and cost efficiency of serverless GPU infrastructure for AI-powered image generation.

Experimental Setup

•⁠  ⁠Cloud provider: Nebius AI Cloud
•⁠  ⁠GPU: NVIDIA L40S
•⁠  ⁠Deployment: Preemptible serverless endpoint
•⁠  ⁠Model: SANA 1.6B, FP16
•⁠  ⁠Region: eu-north1
•⁠  ⁠Number of benchmark images: 10
•⁠  ⁠Client: Python and JupyterLab

Experimental Results

Metric	Result
Total generation time	34.175 s
Mean inference latency	3.4175 s
Median inference latency	2.9561 s
Average model initialization time	47.67 s
Average cold-start time	195.7 s
Regular GPU hourly price	$1.35
Preemptible GPU hourly price	$0.65
Potential GPU cost savings	51.85%

Cost and Scalability Analysis

Including estimated cold-start overhead, the projected GPU cost for generating 1,000 images is approximately $0.65.

Increasing batch size significantly reduces the fixed infrastructure overhead per image.

These projections exclude additional CPU, memory, storage, networking, idle time, and operational expenses.

Key Engineering Learnings

•⁠  ⁠Cold-start overhead can dominate small workloads.
•⁠  ⁠Larger batches improve infrastructure cost efficiency.
•⁠  ⁠Preemptible GPUs offer significant potential cost savings.
•⁠  ⁠Fixed seeds support reproducibility but do not guarantee character consistency across different prompts.
•⁠  ⁠Model initialization and inference latency should be measured separately.
•⁠  ⁠Production workloads require monitoring, retry mechanisms, and interruption-aware execution.

Reference Workload Analysis

The course-provided H100 multimodal benchmark was also analyzed separately to understand model-loading bottlenecks, batch-size optimization, and cost scalability.

Conclusion

Efficient production AI systems require more than model performance. Infrastructure selection, workload scheduling, reproducibility, and cost optimization are equally important engineering considerations.