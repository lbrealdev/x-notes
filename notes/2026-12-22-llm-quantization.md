# Source

- Author: [@liuliu](https://x.com/liuliu)
- Article/Post: https://x.com/liuliu/status/2135233272477331671
- Date: 2026-12-22
- Title: LLM & Quantization

## Long summary

Since early April this year, the author’s team shifted toward running large language models locally. That work led to Local Code, a coding agent that runs model inference, the agent harness, and the code execution environment on iPhone, iPad, or Mac. The article shares quantization formats, techniques, and recipes developed for that effort. A good quantized model should retain as much of the original’s capability as possible, both in-distribution and out-of-distribution.

In-distribution means tasks from a similar distribution to those used for quantization calibration and distillation. Example: they used 400 math problems from the GSM8K training set to calibrate Qwen 4, and would treat problems from its test set as in-distribution even though those particular problems were never used for calibration. Out-of-distribution means tasks or data that differ substantially from calibration and distillation data, evaluated with informal vibe checks and with quantitative evaluations on deliberately different distributions.

**Quantization formats.** Early work explored affine and ternary quantization and the IQ series pioneered by llama.cpp. Their main contribution in that period was an INT8-compatible family of IQ formats that improved quantization accuracy while allowing direct dequantization to INT8, so prefill can use INT8 matrix multiplication on Apple’s GPU Neural Accelerators. They started implementing INT8 inference in ccv in March and introduced the INT8-compatible IQ formats in May. Other projects, including Uzu, Splash, and FITQ, have since explored similar ideas.

Conventional two-bit affine (scalar) quantization gives each weight one of four values given a scale and offset. Many lower-bit IQ formats use vector quantization: several weights share a codebook of value combinations. For llama.cpp’s IQ2_XXS, eight consecutive weights are an 8-bit index into 256 magnitude patterns plus a 7-bit sign-pattern index; four such groups share a 4-bit scale (64 bits for 32 weights), plus an FP16 scale every 256 weights, for 2.0625 bits per weight. In their variant they kept the original codebook’s magnitude patterns but remapped levels from {8, 25, 43} to {1, 3, 5} and redesigned group multipliers so decoding yields signed INT8 with a single floating-point scale per row applied after matrix multiplication. On samples from 12 weight matrices of Qwen3.6-27B, that variant reduced importance-weighted mean squared quantization error by 13.85% versus llama.cpp’s IQ2_XXS, at 2.00625 vs. 2.0625 bits per weight.

They then built on QTIP (2024), which applies trellis coding to LLM quantization, and developed Flexible Trellis Quantization (FTQ). At about two bits per weight, FTQ reduced mean relative squared quantization error by 38% versus their INT8-compatible IQ2_XXS, with improvements on all 84 sampled expert weight matrices from seven layers of Qwen4-35B-A3B. The ccv implementation supports 1 to 5.5 bits per weight in 0.125 increments and still decodes directly to INT8. FTQ encodes a 16 × 16 tile of weights into a circular bitstream. A 16-bit sliding window maps to a pair of signed INT8 values via a shared codebook; at two bits per weight the window advances four bits per pair, sharing 12 of the 16 bits. Encoding uses the Viterbi algorithm to search a low-error path; decoding of each pair remains independent and parallel.

For weights already in NVFP4 or MXFP4, they built INT8-compatible variants instead of requantizing with conventional four-bit affine formats. Four-bit floats are nonuniformly spaced: on all 20.38 billion NVFP4 weights in Inkling 2 Mini, llama.cpp’s Q4_K introduced 7.039% relative L2 error versus 0.695% for their INT8-compatible NVFP4, at about the same bitrate. Their MXFP4 conversion recovered all 188 million sampled weights from DeepSeek-V4.1-Flash-1214 exactly. Both NVFP4 and MXFP4 use E2M1 (one sign bit, two exponent bits, one mantissa bit); multiplying E2M1 values by two yields integers of magnitudes 0, 1, 2, 3, 4, 6, 8 and 12. NVFP4 uses an FP8 scale per 16 weights; MXFP4 a power-of-two scale per 32 weights. Their NVFP4 replaces the FP8 scale with an 8-bit integer multiplier; their MXFP4 replaces the power-of-two scale with a 2-bit shift (multipliers 1, 2, 4 and 8). Both share a floating-point scale per row. On Inkling 2 Mini, NVFP4 conversion preserves every original E2M1 code; error comes from approximating scales and rounding to INT8. MXFP4 conversion can preserve original numerical values even when the original group scale is out of range by adjusting E2M1 codes (for example, 1.0 × 2⁻⁸ and 0.5 × 2⁻⁷ represent the same value).

**Quantization procedure.** Given a size budget, they combine initial quantization, fine-tuning, and evaluation. The walkthrough is Qwen4-35B-A3B 2-bit S, a mixed-precision preset: 32.2 billion routed expert weights occupy 11.33 GB (2.815 bits per weight including scales and metadata); text weights of the whole model occupy 13.53 GB, excluding the vision tower and a separate n-gram table. Inkling 2 Mini 2-bit S is largely the same. For substantially larger models such as DeepSeek-V4.1-Flash-1214 they reduce the search space and selectively keep some weights in higher-precision formats.

Calibration for post-trained models uses self-rollout: the original model generates its own calibration data (the same idea Wang et al. study in Attend to Your Own Thoughts). They collect challenging user prompts, use the model’s recommended chat template, and vary reasoning effort for single-turn responses. For Qwen4-35B-A3B they collected 2,120 complete responses, about 3.76 million tokens, of which 3.57 million were response tokens. Complete sequences are used for activation statistics and layer reconstruction; prompt tokens are masked when computing next-token prediction losses.

Sensitivity is measured by quantizing one component while leaving the rest at original precision and computing KL divergence between original and partially quantized next-token distributions on a small self-rollout set. Quantizing only the gate and up projections of all 256 routed experts in the first layer of Qwen4-35B-A3B gave KL 0.05073; the same experiment on the penultimate layer gave 0.00683, a 7.4-fold difference for the same number of parameters. They repeat this independently for five components per layer: routed expert gate/up projections, routed expert down projections, shared experts, attention (or Gated DeltaNet), and hyper-connections. Across 40 layers that is 200 measurements, typically at 2-bit or 3-bit.

They then quantize a representative sample of matrices at several formats and bitrates, measure relative squared quantization error, combine that with the sensitivity profile, and treat bit allocation as a multiple-choice knapsack that minimizes estimated KL under the size budget and inference-engine constraints, assuming contributions are approximately additive. In the example, routed expert gate/up projections get 3.125 bits per weight in the first layer and 1.75 bits per weight in the penultimate layer.

Layer work has two optimizations: initial quantization and per-layer output reconstruction. These can be two full-model passes or interleaved so later layers see improved reconstructions during initial quantization.

Initial quantization collects activation statistics and a Hessian per weight matrix over the calibration set. Following CoreQ, activations come from both the original and partially quantized models. For FTQ they use a shared codebook trained on weight samples from Qwen3.8-27B and DeepSeek-V4.1-Flash, then iteratively search for trellis codes and refine row scales. Dependence on preceding quantized layers makes this sequential across layers; experts within a layer can be quantized in parallel. For DeepSeek-V4.1-Flash-1214, fitting a single projection across all 384 routed experts in a layer took about two to three GPU-hours on NVIDIA RTX 6000 Ada; across 40 layers that was over 300 GPU-hours for the routed experts alone.

Per-layer output reconstruction then fine-tunes row scales with quantization codes fixed, feeding the same activations from preceding quantized layers into original and quantized versions of the current layer and minimizing mean squared error between their outputs. For Qwen4-35B-A3B 2-bit S, two epochs per layer, keeping the scales with lowest reconstruction error on a separate validation set, reduced overall KL by about 3.7%.

Whole-model distillation then fine-tunes row scales across all layers at once, codes still fixed, using the dynamic KL divergence loss from Right On Q, which adaptively balances forward and reverse KL. At each response position they take the union of the 64 most probable tokens from each model and aggregate remaining probability mass into one extra category. For Qwen4-35B-A3B 2-bit S they fine-tuned about 32.8 million row scales over two epochs, reducing full-vocabulary KL on the validation set by a further 8.5% (about 12% cumulative from both fine-tuning stages). On the 48 sequences used to select checkpoints, the first epoch accounted for 94% of the KL drop during distillation; the article notes that chart percentages include reconstruction.

**Evaluation.** First-round metrics are KL divergence and top-1 agreement with the original model on data unlike calibration: pre-training-style Wikipedia and public-domain literature, plus conversation traces generated by other models. Comparisons are published in the Local Code community repository. On 35 conversation traces, Qwen4-35B-A3B 2-bit S had 13.3% lower KL than Unsloth UD-IQ2_S, with top-1 agreement 91.86% versus 91.31%. On Wikipedia and public-domain literature, Unsloth had lower KL. Both checkpoints use about 13.53 GB of text weights; n-gram tables are 21.12 GB and 11.52 GB respectively. They typically run only two or three quantization-and-evaluation iterations to limit overfitting to these metrics.

Capability evaluation uses AIME 2026 and MathArena Apex for mathematical reasoning, GPQA Diamond for scientific knowledge and reasoning, and a 150-question subset of LongBench v2 for long-context understanding, run on Macs with their own inference engine. Across eight runs of the same 30 AIME 2026 problems, Qwen4-35B-A3B 2-bit S averaged 95.0% versus 96.25% for its 4-bit S counterpart. On GPQA Diamond the two checkpoints scored 86.4% and 88.9%; on the LongBench v2 subset, 72.0% and 73.3%. The article also presents comparison figures of Qwen 4 35B A3B 2-bit S versus Unsloth and oMLX, and of Inkling 2 Mini 2-bit S versus Unsloth and Atomic Chat. They are still establishing a consistent agentic-task benchmark suite.

**Vibe checks.** An evolving set of pet problems in Local Code covers web search and browsing, game strategy, high-school math, and coding, plus instruction following, response formatting, tool usage, and reasoning length. These subjective checks are treated as a last line of defense against overfitting quantitative metrics.

**Credits, availability, and limitations.** The quantization research is a collaboration between Draw Things and Feiteng Li. They credit llama.cpp contributors and the authors of QTIP, CoreQ, BRECQ, ToDi, and Right On Q. Standalone FTQ is published on GitHub; quantization formats and decoding kernels are in ccv; the inference engine is in Local Code; quantized models are on Hugging Face under their respective licenses. The same piece is concurrently published at engineering.drawthings.ai.

Compute remains a severe constraint on calibration size and diversity, search space, and distillation ambition. Sensitivity is currently measured by quantizing one group in an otherwise full-precision model; once the rest of the model is quantized, that group can affect the output differently. They are exploring the reverse: start from a quantized model and measure how much KL falls for each additional megabyte spent on a group.

## Key claims

- A good quantized model should retain original capabilities both in-distribution (similar to calibration/distillation data) and out-of-distribution (substantially different tasks or data).
- INT8-compatible IQ formats, introduced in ccv in May after INT8 inference work started in March, improve accuracy while decoding directly to INT8 for Apple GPU Neural Accelerator prefill matmul.
- On 12 sampled Qwen3.6-27B matrices, their IQ2_XXS variant (magnitude levels remapped {8, 25, 43} → {1, 3, 5}) cut importance-weighted mean squared quantization error by 13.85% versus llama.cpp’s IQ2_XXS, at 2.00625 vs. 2.0625 bits per weight.
- FTQ, building on QTIP’s trellis coding, cut mean relative squared quantization error by 38% versus their INT8-compatible IQ2_XXS at about two bits per weight, with gains on all 84 sampled expert matrices from seven layers of Qwen4-35B-A3B; ccv supports 1–5.5 bits per weight in 0.125 steps with INT8 decoding.
- INT8-compatible NVFP4 introduced 0.695% relative L2 error on all 20.38 billion NVFP4 weights in Inkling 2 Mini, versus 7.039% for llama.cpp’s Q4_K at about the same bitrate; INT8-compatible MXFP4 recovered all 188 million sampled DeepSeek-V4.1-Flash-1214 weights exactly.
- Qwen4-35B-A3B 2-bit S stores 32.2 billion routed expert weights in 11.33 GB (2.815 bits per weight including scales and metadata); text weights occupy 13.53 GB excluding the vision tower and n-gram table.
- Self-rollout calibration for Qwen4-35B-A3B used 2,120 complete responses (~3.76 million tokens, 3.57 million response tokens).
- Quantizing only routed-expert gate/up projections of all 256 experts produced KL 0.05073 in the first layer versus 0.00683 in the penultimate layer (7.4×); bit allocation assigned those components 3.125 vs. 1.75 bits per weight.
- Per-layer output reconstruction (two epochs, codes fixed) reduced overall KL by about 3.7%; whole-model distillation of ~32.8 million row scales over two epochs cut full-vocabulary KL a further 8.5% (~12% cumulative). On 48 checkpoint-selection sequences, the first distillation epoch accounted for 94% of that stage’s KL drop.
- On 35 conversation traces, Qwen4-35B-A3B 2-bit S had 13.3% lower KL than Unsloth UD-IQ2_S (top-1 91.86% vs. 91.31%); Unsloth had lower KL on Wikipedia and public-domain literature. Both use ~13.53 GB of text weights (n-gram tables 21.12 GB vs. 11.52 GB).
- On eight runs of the same 30 AIME 2026 problems, 2-bit S averaged 95.0% vs. 96.25% for 4-bit S; GPQA Diamond 86.4% vs. 88.9%; LongBench v2 150-question subset 72.0% vs. 73.3%.
- Compute limits calibration size, search space, and distillation; current one-at-a-time full-precision sensitivity estimates may not match effects once the rest of the model is quantized.

## Actionables

- For post-trained models, collect calibration data via self-rollout from the original model (challenging prompts, recommended chat template, varied reasoning effort), and mask prompt tokens when computing next-token losses.
- Measure per-component quantization sensitivity with KL on next-token distributions before allocating bits; treat allocation as a budgeted multiple-choice knapsack rather than a uniform bitrate.
- When source weights are already NVFP4 or MXFP4, convert with an INT8-compatible format that preserves E2M1 structure instead of requantizing with conventional four-bit affine formats such as Q4_K.
- After assigning quantization codes, fine-tune row scales only: per-layer output reconstruction, then whole-model distillation with Right On Q dynamic KL (union of each model’s top-64 tokens plus one leftover bin).
- Evaluate on held-out distributions (KL and top-1), established suites (AIME, MathArena Apex, GPQA Diamond, LongBench v2), and subjective vibe checks; limit optimize-against-KL loops to a small number of iterations.
- Use the published FTQ implementation, ccv formats and decoding kernels, Local Code inference engine, and Hugging Face `drawthingsai` checkpoints under their respective licenses.

## References

### X source

- https://x.com/FeitengLi

### Docs

- https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/

### GitHub

- https://github.com/ggml-org/llama.cpp/pull/4773
- https://github.com/liuliu/ccv
- https://github.com/liuliu/ccv/commit/2f74b930cabe2d33455f8ef8c79e44b53cd841b3
- https://github.com/lifeiteng/FTQ
- https://github.com/drawthingsai/local-code-community

### HF

- https://huggingface.co/drawthingsai

### Other

- https://getlocalcode.app/
- https://arxiv.org/abs/2406.11235
- https://arxiv.org/abs/2608.01078
- https://arxiv.org/abs/2602.05902
- https://arxiv.org/abs/2610.29378
- https://engineering.drawthings.ai/p/llm-and-quantization
