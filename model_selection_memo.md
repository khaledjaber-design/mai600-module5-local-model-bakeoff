# Model Selection Memo

**Course:** MAI 600 - Natural Language Processing  
**Student:** Khaled Jaber  
**Project:** Module 5 High-Code Local Model Bake-Off  
**Date:** August 8, 2026

## Decision

Llama 3.2 3B is the recommended model for continued low-risk healthcare-administration experimentation on the tested hardware. The recommendation is narrow: neither tested model should operate without human review or make clinical, access-control, billing, or scheduling decisions independently.

## Use Case

The study tested local language models on six fictional healthcare-administration tasks:

1. Scheduling-request summarization
2. Urgency classification
3. Structured JSON output
4. Hallucination-sensitive administrative review
5. Privacy-conscious portal-access reasoning
6. Patient-friendly message rewriting

A local model may reduce hosted-API dependency and support offline experimentation. However, local execution alone does not make a workflow safe, compliant, accurate, or appropriate for real patient information.

## Models and Runtime

| Model | Family | Parameters | Quantization | File Size | Runtime |
|---|---|---:|---|---:|---|
| llama3.2:3b | Llama | 3.2B | Q4_K_M | 1.88 GB | Ollama |
| qwen2.5:3b | Qwen 2 | 3.1B | Q4_K_M | 1.80 GB | Ollama |

Model pages:

- Llama 3.2: https://ollama.com/library/llama3.2
- Qwen 2.5: https://ollama.com/library/qwen2.5

## Hardware

The benchmark ran in a temporary CPU-only Google Colab virtual machine:

- Operating system: Linux
- Logical CPU cores: 2
- RAM: 12.67 GB
- GPU: None
- Model storage: `/root/.ollama/models`

Because no GPU was available, the results represent a constrained CPU-only deployment.

## Benchmark Method

The same six prompts were sent to both models through Ollama's local HTTP API. Generation settings were held constant:

- Temperature: 0
- Seed: 42
- Maximum generated tokens: 350
- Streaming: disabled
- Warm-up: one unmeasured warm-up request per model

The notebook recorded wall-clock response time, Ollama generation tokens per second, generated-token count, output length, load duration, and runtime-reported loaded-model memory.

## Performance Results

| Model | Average Response Time | Average Generation Speed | Average Generated Tokens |
|---|---:|---:|---:|
| llama3.2:3b | 65.80 seconds | 3.04 tokens/second | 171.00 |
| qwen2.5:3b | 73.21 seconds | 3.18 tokens/second | 201.67 |

Qwen generated tokens slightly faster but produced longer answers. Consequently, its average completed-response time was 7.41 seconds slower than Llama.

## Quality Results

Both models received an overall average quality score of approximately 3.48 out of 5.

Llama was stronger in format adherence, grounding, clarity, and perceived speed. Qwen was stronger in helpfulness and completeness. Accuracy was tied.

Important failures included:

- Both models invented a visit date in the JSON task.
- Both violated the exact `JSON only` instruction.
- Both reached the 350-token limit on the portal-access checklist.
- Llama proposed a circular and potentially unsafe identity-verification sequence.
- Qwen produced malformed or overly verbose output on some prompts.
- Both sometimes assigned urgency or added claims without sufficient evidence.

## Memory Limitation

Ollama reported 2.39 GB while Llama was the only loaded model. During Qwen testing, the runtime reported 4.40 GB because both models remained loaded. Therefore, 4.40 GB must not be interpreted as Qwen's individual memory requirement. A controlled unload-and-measure procedure would be required for an isolated memory comparison.

## Trade-Off

The accepted trade-off is lower cost, offline capability, and local control in exchange for slow inference and weaker reliability on a two-core CPU. Quantization made both 3B models small enough to run, but this experiment did not compare multiple quantization levels, so it cannot establish the quality effect of Q4_K_M relative to Q5, Q8, or full precision.

## Recommendation

Use Llama 3.2 3B only for:

- Classroom experimentation
- Low-risk administrative drafts
- Format and workflow prototyping
- Human-reviewed demonstrations

Do not use either tested model independently for:

- Medical diagnosis or treatment
- Urgent clinical triage
- Final billing or insurance decisions
- Patient identity verification
- Autonomous appointment decisions
- Processing real protected health information without an approved compliant environment

A hosted API model may offer better speed and instruction following, but it would require an approved privacy, security, contracting, and data-governance review before handling sensitive information.

## Final Conclusion

Llama 3.2 3B is the more practical choice on the tested CPU-only hardware because it completed responses faster while matching Qwen's overall quality score. The experiment also demonstrates that benchmark averages alone are insufficient: reviewing individual failures revealed hallucination and workflow-safety risks that would be hidden by the final score.
