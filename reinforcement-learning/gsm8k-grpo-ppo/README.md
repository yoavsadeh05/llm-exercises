# GSM8K with Qwen2.5-1.5B

Compare supervised fine-tuning, group relative policy optimization (GRPO), and proximal policy optimization (PPO) on GSM8K. Both reinforcement-learning methods start from the same supervised adapter and sample 384 training answers each.

On one Colab T4, the base model scored 13/128 on validation, supervised fine-tuning and GRPO scored 90/128, and PPO scored 93/128. These are single-seed results. The official test split was reserved.

Open the [experiment notebook](gsm8k-grpo-ppo-qwen-1p5b.ipynb) in Colab and run it with a GPU. The notebook documents the verifier, training settings, and checkpoint recovery.
