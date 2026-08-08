# AI Tool Usage Disclosure

## AI Tools Used

- ChatGPT
- OpenAI Codex
- Ollama
- Llama 3.2 3B
- Qwen 2.5 3B

## API Usage

No hosted model API was used to generate the benchmark outputs. The benchmark requests were sent to the local Ollama API at `127.0.0.1:11434` inside the Google Colab virtual machine.

ChatGPT and OpenAI Codex were used as learning and development support outside the benchmark for planning the experiment, explaining code, debugging the notebook, organizing files, and helping review model outputs.

## How AI Was Used

AI assistance was used to:

- Interpret the assignment requirements
- Select a healthcare-administration use case
- Adapt six fictional instructor-provided prompts
- Develop and explain the Python benchmark code
- Troubleshoot Ollama in Google Colab
- Organize benchmark and quality evidence
- Support human evaluation of model outputs
- Draft the README and model-selection memo

## Prompts Used

The complete fixed prompts are documented in:

- `prompt_set.md`
- `data/prompt_inputs.csv`

The exact same six prompts were used for both local models.

## What I Verified Myself

I personally:

- Ran every notebook cell
- Confirmed the Colab hardware
- Installed and started Ollama
- Downloaded both models
- Verified model size and quantization
- Ran all 12 measured benchmark requests
- Reviewed every model output
- Applied the 1-5 scoring rubric
- Confirmed that the charts use the recorded CSV data
- Reviewed the final recommendation and limitations

## Failures and Limitations

- The Colab environment had no GPU.
- CPU inference was slow.
- Both models invented information in the JSON task.
- Both models reached the output limit on the portal-access checklist.
- Runtime memory was not isolated for Qwen because both models remained loaded.
- The study used only six prompts and one quantization level.
- No real patient data was used.
- No hosted API benchmark was performed.

I confirm that AI was used as a learning and support tool, not as a replacement for my own work.
