# Awesome Human-in-the-Loop AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of papers, tools, datasets, and resources for human-in-the-loop AI training — supervised fine-tuning, RLHF, preference optimization, red-teaming, and evaluation.

Maintained by [Sonnet Code](https://sonnetcode.com). See also the companion [AI Training Glossary](https://github.com/Sonnet-Code/ai-training-glossary).

Human-in-the-loop is the discipline of improving a model's behavior by combining automated training with structured human judgment. This list focuses on the resources that practitioners actually reach for — not everything ever published — with a bias toward durable references over news.

## Contents

- [Foundational papers](#foundational-papers)
- [Preference optimization and RLHF training](#preference-optimization-and-rlhf-training)
- [Evaluation frameworks](#evaluation-frameworks)
- [Labeling and annotation platforms](#labeling-and-annotation-platforms)
- [Red-teaming and safety tooling](#red-teaming-and-safety-tooling)
- [Datasets](#datasets)
- [Industry scaling policies](#industry-scaling-policies)
- [Reading](#reading)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## Foundational papers

- [InstructGPT (Ouyang et al., 2022)](https://arxiv.org/abs/2203.02155) — The canonical RLHF paper. Defines the three-stage pipeline: SFT, reward model, PPO.
- [Constitutional AI (Bai et al., 2022)](https://arxiv.org/abs/2212.08073) — Alignment via model-critiqued revisions against a written constitution.
- [Sparrow (Glaese et al., 2022)](https://arxiv.org/abs/2209.14375) — DeepMind's rule-conditioned dialogue agent trained with human feedback.
- [Direct Preference Optimization (Rafailov et al., 2023)](https://arxiv.org/abs/2305.18290) — Closed-form preference loss that skips the explicit reward model.
- [RLAIF (Lee et al., 2023)](https://arxiv.org/abs/2309.00267) — Reinforcement learning from AI feedback as a substitute for human labels.
- [Kahneman-Tversky Optimization (Ethayarajh et al., 2024)](https://arxiv.org/abs/2402.01306) — Single-rating alternative to DPO; no paired preferences required.
- [ORPO (Hong et al., 2024)](https://arxiv.org/abs/2403.07691) — Monolithic preference optimization that combines SFT and preference alignment.
- [Process Reward Models (Lightman et al., 2023)](https://arxiv.org/abs/2305.20050) — OpenAI's work on step-level reward models for reasoning.

## Preference optimization and RLHF training

- [TRL](https://github.com/huggingface/trl) — Hugging Face library for RLHF, DPO, KTO, ORPO, and reward modeling on top of transformers.
- [trlX](https://github.com/CarperAI/trlx) — CarperAI's distributed RLHF training library.
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) — Fine-tuning wrapper that supports SFT, DPO, ORPO, and reward model training across popular model families.
- [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) — Ray-based RLHF framework designed for 70B+ parameter models.
- [DeepSpeed-Chat](https://github.com/microsoft/DeepSpeedExamples/tree/master/applications/DeepSpeed-Chat) — End-to-end RLHF training pipeline built on DeepSpeed.
- [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) — Unified fine-tuning framework covering SFT, DPO, PPO, ORPO, and reward modeling.

## Evaluation frameworks

- [HELM](https://github.com/stanford-crfm/helm) — Stanford CRFM's holistic evaluation framework with scenario-based benchmarks.
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — EleutherAI's framework; the de facto standard for running standard LM benchmarks.
- [FastChat (MT-Bench, Chatbot Arena)](https://github.com/lm-sys/FastChat) — LMSYS's judgment-based and pairwise-vote evaluation platforms.
- [OpenAI Evals](https://github.com/openai/evals) — OpenAI's open framework for writing and running model evaluations.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) — UK AI Safety Institute's evaluation framework, designed for safety-oriented evals and capability testing.
- [AlpacaEval](https://github.com/tatsu-lab/alpaca_eval) — Automatic LLM evaluation benchmark using a strong judge model.
- [Promptfoo](https://github.com/promptfoo/promptfoo) — Configurable prompt and model evaluation CLI for regression testing.
- [Weave](https://github.com/wandb/weave) — Weights and Biases' LLM observability and evaluation tooling.
- [Inter-Annotator Agreement Calculator](https://groundsetdata.com/tools/inter-annotator-agreement-calculator) — Free browser-based calculator for Cohen's kappa, Fleiss' kappa, and Krippendorff's alpha on CSV or pasted annotation tables, with no sign-up required.

## Labeling and annotation platforms

- [Label Studio](https://github.com/HumanSignal/label-studio) — Open-source data labeling platform with dedicated LLM preference and ranking templates.
- [Argilla](https://github.com/argilla-io/argilla) — Open-source labeling platform focused on feedback collection for LLM training.
- [Lilac](https://github.com/lilacai/lilac) — Dataset curation and exploration tool for LLM training data.
- [doccano](https://github.com/doccano/doccano) — Open-source text annotation tool for sequence labeling, classification, and preference tasks.
- [Prodigy](https://prodi.gy/) — Commercial annotation tool from Explosion; pairs with spaCy.

## Red-teaming and safety tooling

- [PyRIT](https://github.com/Azure/PyRIT) — Microsoft's Python Risk Identification Tool for generative AI.
- [garak](https://github.com/leondz/garak) — LLM vulnerability scanner with jailbreak, prompt-injection, and toxicity probes.
- [HarmBench](https://github.com/centerforaisafety/HarmBench) — Standardized framework for automated red-teaming and refusal evaluation.
- [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) — NVIDIA's runtime guardrails library for conversational AI.
- [llm-attacks](https://github.com/llm-attacks/llm-attacks) — Reference implementations of adversarial prompt attacks from the original GCG paper.
- [Giskard](https://github.com/Giskard-AI/giskard) — Testing framework for ML models, including LLM-specific vulnerability scans.

## Datasets

- [Anthropic HH-RLHF](https://huggingface.co/datasets/Anthropic/hh-rlhf) — Helpfulness and harmlessness preference pairs released alongside Anthropic's early alignment work.
- [OpenAssistant Conversations (OASST1/OASST2)](https://huggingface.co/datasets/OpenAssistant/oasst1) — Community-contributed conversation trees with preference ratings.
- [UltraFeedback](https://huggingface.co/datasets/openbmb/UltraFeedback) — Large-scale GPT-4-judged preference dataset widely used for DPO training.
- [LMSYS-Chat-1M](https://huggingface.co/datasets/lmsys/lmsys-chat-1m) — One million real-world conversations collected from Chatbot Arena.
- [PRM800K](https://github.com/openai/prm800k) — Step-level human feedback for process reward model training on math reasoning.
- [Nectar](https://huggingface.co/datasets/berkeley-nest/Nectar) — 7-wise ranked preference dataset with 183K prompts.

## Industry scaling policies

- [Anthropic Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) — AI Safety Levels (ASL) framework with capability-gated deployment thresholds.
- [OpenAI Preparedness Framework](https://openai.com/safety/preparedness) — Tracked capability categories and deployment thresholds.
- [Google DeepMind Frontier Safety Framework](https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/) — Critical Capability Levels and mitigation commitments.
- [METR](https://metr.org/) — Independent evaluation organization focused on autonomous capabilities of frontier models.
- [UK AI Safety Institute](https://www.aisi.gov.uk/) — Government evaluation body with published methodology for pre-deployment testing.

## Reading

- [Chip Huyen — RLHF: Reinforcement Learning from Human Feedback (2023)](https://huyenchip.com/2023/05/02/rlhf.html) — Accessible end-to-end walkthrough of the RLHF pipeline.
- [Nathan Lambert — Interconnects](https://www.interconnects.ai/) — Ongoing coverage of post-training, RLHF, and preference optimization research.
- [Sebastian Raschka — Ahead of AI](https://magazine.sebastianraschka.com/) — Regular explainers on fine-tuning methods including DPO, ORPO, and KTO.
- [Anthropic — Core Views on AI Safety](https://www.anthropic.com/news/core-views-on-ai-safety) — Anthropic's published framing on alignment work.

## Related lists

- [Awesome RLHF](https://github.com/opendilab/awesome-RLHF) — OpenDiLab's list focused narrowly on RLHF research.
- [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) — Broader LLM resource list; useful for pretraining and architecture references.
- [Awesome LLM Interpretability](https://github.com/JShollaj/awesome-llm-interpretability) — Companion area that intersects with evaluation work.

## Contributing

Additions should be:

- **Durable.** Link to a paper, a maintained repo, or a stable site. Not conference-keynote videos, not news articles about a launch.
- **Widely useful.** A resource that only one team uses is out of scope, even if it is good. This list is for things practitioners reach for repeatedly.
- **Non-promotional.** No vendor pitches, no links to paid products unless they are genuinely category-defining (Prodigy is the one exception currently).
- **One line.** The description is a single sentence. If it needs more, the resource is in the wrong section.

Open a pull request with the entry added to the appropriate section, alphabetized where the section is alphabetical, or placed logically otherwise.

## License

The list content is released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — free for any use without attribution. The repository scaffolding is [MIT](LICENSE).
