# MAI 600 Module 5 - Local Model Bake-Off

## Student

Khaled Jaber

## Project Overview

This high-code project compares two local open-weight language models for fictional healthcare-administration tasks. It evaluates whether a small local model can produce useful summaries, classifications, structured output, administrative reasoning, and patient-facing messages on limited hardware.

## Use Case

The selected use case is low-risk healthcare-administration assistance. Potential users include clinic supervisors, scheduling staff, billing staff, and front-office personnel. Expected outputs include concise summaries, grounded classifications, valid JSON, administrative checklists, and patient-friendly drafts.

No real patient data was used.

## Why Local Inference

Local inference can provide:

- Greater local control
- Reduced hosted-API dependency
- Offline experimentation
- Predictable model-access cost
- A useful environment for privacy-conscious prototyping

Local execution does not automatically provide HIPAA compliance, accuracy, security, or safe clinical use.

## Runtime and Hardware

- Runtime: Ollama
- Environment: Google Colab temporary cloud VM
- Operating system: Linux
- CPU cores: 2 logical cores
- RAM: 12.67 GB
- GPU: None
- Execution mode: CPU only
- Model storage: `/root/.ollama/models`

## Models Tested

| Model | Family | Parameters | Quantization | File Size |
|---|---|---:|---|---:|
| llama3.2:3b | Llama | 3.2B | Q4_K_M | 1.88 GB |
| qwen2.5:3b | Qwen 2 | 3.1B | Q4_K_M | 1.80 GB |

Official Ollama model pages:

- https://ollama.com/library/llama3.2
- https://ollama.com/library/qwen2.5

## Prompt Set

Six fixed prompts tested:

1. Summarization
2. Classification
3. Structured JSON output
4. Hallucination-sensitive review
5. Multi-step administrative reasoning
6. Tone and audience adaptation

See `prompt_set.md` and `data/prompt_inputs.csv`.

## Benchmark Method

Each model received the same six prompts through Ollama's local HTTP API. Both models used temperature 0, seed 42, a 350-token generation limit, and an unmeasured warm-up request. The benchmark recorded response time, generation speed, generated tokens, output length, load duration, and available runtime memory information.

## Results Summary

| Model | Average Response Time | Tokens/Second | Overall Quality |
|---|---:|---:|---:|
| llama3.2:3b | 65.80 seconds | 3.04 | 3.48/5 |
| qwen2.5:3b | 73.21 seconds | 3.18 | 3.48/5 |

Qwen generated tokens slightly faster but produced longer answers, resulting in a slower average completed-response time. Llama and Qwen tied on overall quality, but their strengths differed.

## Quality Findings

Llama was stronger in:

- Format adherence
- Grounding
- Clarity
- Completed-response speed

Qwen was stronger in:

- Helpfulness
- Completeness
- Detail

Both models demonstrated material risks:

- Invented dates
- Unsupported urgency judgments
- Imperfect structured-output compliance
- Incomplete long-form responses
- Unsafe or incomplete identity-verification guidance

## Speed, Quality, and Memory Trade-Off

The Q4_K_M models fit within the CPU-only Colab environment, but inference was slow. Llama averaged 65.80 seconds per response and Qwen averaged 73.21 seconds.

The 4.40 GB runtime figure observed during Qwen testing included both loaded models and is not Qwen's isolated memory use. This is documented as a benchmark limitation.

## Final Recommendation

Llama 3.2 3B is recommended for continued low-risk, human-reviewed experimentation on the tested hardware. It matched Qwen's overall quality while completing responses faster and showing slightly stronger grounding and format adherence.

Neither model is recommended for autonomous healthcare operations, clinical decisions, patient identity verification, or use with real protected health information without appropriate technical, privacy, security, and human-review controls.

## Repository Contents

- `README.md` - Project overview and recommendation
- `prompt_set.md` - Fixed prompt set
- `benchmark_results.csv` - Measured benchmark data
- `quality_scores.csv` - Human-reviewed quality scores
- `model_selection_memo.md` - Evidence-based recommendation
- `ai_usage_disclosure.md` - AI assistance disclosure
- `data/prompt_inputs.csv` - Machine-readable prompts
- `results/raw_benchmark_log.csv` - Raw benchmark log
- `results/sample_outputs.csv` - Raw local-model outputs
- `results/sample_outputs.md` - Readable model outputs
- `results/model_metadata.csv` - Model details
- `results/hardware_info.json` - Colab hardware evidence
- `results/model_comparison_summary.csv` - Aggregated results
- `results/deployment_tradeoff_table.csv` - Deployment comparison
- `images/benchmark_chart.png` - Response-time chart
- `images/quality_chart.png` - Quality-score chart
- `notebooks/local_model_benchmark.ipynb` - Executed notebook

## Limitations

- One CPU-only Colab session
- Two 3B model families
- One quantization level
- Six fictional prompts
- No isolated Qwen memory measurement
- No hosted API comparison
- No production, security, or compliance validation

## AI Usage Disclosure

See `ai_usage_disclosure.md`.
