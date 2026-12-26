# Project 4: AI Builder canvas

## What it is

The AI Builder is the same canvas as the [RL Builder](03-rl-builder-canvas.md), filled with general AI building blocks instead of RL ones. It is for designing whole AI systems: data and tokenization, transformer and other architectures, training and its optimizations, quantization, inference optimization, serving, hardware, memory, retrieval, agents, multimodal parts, evaluation, safety, and Amazon SageMaker and Amazon Bedrock.

It has 215 building blocks in 19 palette groups, and 17 ready-made designs, such as a decoder-only language model shaped like Llama, a mixture-of-experts model, a vision-language model, retrieval over your own documents, an agent that uses tools, and a fair comparison of inference engines.

![A decoder-only language model shaped like Llama, dropped on the canvas as one wired design](../images/ai-builder-llama.png)

## What it does

- **Typed connections.** A part only connects to parts that can feed it. Valid targets light up while you drag, and an invalid connection is refused with the reason.
- **Boxes.** Parts that hold other parts, such as a decoder block, a mixture of experts, a retriever or an inference server, open to show what is inside, with the role of each inner part. Their slots can be swapped.
- **Lessons.** Every part has a lesson: its formula, a plain-English reading, each piece of the formula in its own colour with how to say it, and where the part sits in a design.
- **A coverage strip** shows which stages a design has: data, model, training, efficiency, serving, context and agents, evaluation and safety, hardware.
- **A tutor chat** on Amazon Bedrock talks with you while you build. It can light up an idea on your canvas: the parts it talks about glow and the rest fades.
- **Public datasets** that fit each data, evaluation, retrieval or safety part, such as FineWeb-Edu for a tokenizer, MMLU and HumanEval for an evaluation, or JailbreakBench for red-teaming, with license and sample rows.
- **Deploy and test.** It shares the RL Builder's deploy steps: account and project settings, the layered test before you pay, the deploy tab, the list of clusters the canvas made, and the Experiments dashboard.

## How the two canvases relate

The RL Builder started as a copy of the AI Builder. It moved everything an RL post-training researcher needs into its own palettes and added the checks a training pipeline needs before it is worth running. The two canvases still share one engine, so a feature built for one, such as the layered deploy test or the Experiments dashboard, is added to both.
