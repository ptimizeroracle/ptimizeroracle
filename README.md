## Atik Lahiyane

I built data platforms, now LLM inference and distributed serving systems: KV-cache-aware routing, session scheduling for agents, GPU-verified engine debugging, and deterministic software factories.

[atiklhy.fr](https://atiklhy.fr/en/) · [writing](https://atiklhy.fr/en/articles/) · [linkedin](https://www.linkedin.com/in/atik-l-0454b0b9) · [email](mailto:atiklh@outlook.com)

### Upstream

- [llm-d-router](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle) and [llm-d](https://github.com/llm-d/llm-d/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle): KV-cache-aware inference routing & scheduling on Kubernetes (Go)
- [vLLM AIBrix](https://github.com/vllm-project/aibrix/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle): LLM gateway & routing (Go)
- [Temporal sdk-python](https://github.com/temporalio/sdk-python/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle) and [ai-integrations](https://github.com/temporalio/ai-integrations/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle): durable agent workflows & async streaming (Python)
- [Narwhals](https://github.com/narwhals-dev/narwhals/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle), [pandas](https://github.com/pandas-dev/pandas/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle), [ibis](https://github.com/ibis-project/ibis/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle), [Great Expectations](https://github.com/fivetran/great_expectations/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle), [OpenLineage](https://github.com/OpenLineage/OpenLineage/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle), [iceberg-python](https://github.com/apache/iceberg-python/pulls?q=is%3Apr+is%3Amerged+author%3Aptimizeroracle): dataframes, data quality, lineage

### Selected measurements & fixes

- [vllm#65569](https://github.com/vllm-project/vllm/issues/65569#issuecomment-6627373776): tested cuBLAS batch-invariance on H200 across batch sizes 1–8192; found interleaved failures on the `gpt-oss-20b` MoE router (`32×2880`) in bf16/fp16, leading to withdrawal of the cuBLAS routing proposal. [Script & raw data](https://gist.github.com/ptimizeroracle/f0daf044da4624c8d8b70ab506f1249a).
- [llm-d-router#5093](https://github.com/llm-d/llm-d-router/issues/5093) / [#5094](https://github.com/llm-d/llm-d-router/pull/5094): hybrid models emitting 528-token KV blocks caused wrong child-hash offsets in a 64-token router; reproduced and verified by replaying recorded vLLM 0.34 KV events on GPU.
- [llm-d-router#5124](https://github.com/llm-d/llm-d-router/issues/5124): measured the `thunder-agent` admission-gate KV-eviction knee at `usableCapacityRatio: 1.0` on 2×A40 vLLM replicas.
- [llm-d-router#3379](https://github.com/llm-d/llm-d-router/pull/3379): fixed LoRA-affinity idle-pod starvation; confirmed on 4×H100 (idle pod in 10/12 runs before, 0/12 after).
- [llm-d-router#1598](https://github.com/llm-d/llm-d-router/issues/1598#issuecomment-6884182944): benchmarked 8 routing pickers across bursty and prefix-heavy load; none wins both. [Bench & data](https://gist.github.com/ptimizeroracle/889180eb1997e082a81aae8b25d5a78c).
- [aibrix#3297](https://github.com/vllm-project/aibrix/issues/3297): measured lag in lifetime-mean least-latency scoring on degraded pods; fixed upstream to a 1-minute window.

### Mine

- **[Ondine](https://github.com/ptimizeroracle/ondine)**: batch LLM processing SDK for pandas & Polars with checkpointing, budget limits, and 100+ providers.
- **Autonomous software factory** *(private)*: deterministic agent scheduler, zero-network Docker sandboxes, 240-seed DST, Harbor-compatible evaluator.

Python · Go · SQL · Kubernetes
