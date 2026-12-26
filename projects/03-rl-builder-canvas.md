# Project 3: RL Builder canvas

## What it is

The RL Builder is a drag-and-drop canvas for designing language-model post-training pipelines: supervised fine-tuning, reward models, PPO, GRPO, RLOO, REINFORCE++, DPO, IPO, SimPO, ORPO, KTO, Online DPO, SPIN and agentic RL, with the data, rewards, rollouts and evaluation around them.

It runs in a browser on your own computer. A small local server saves designs as files, runs training scripts, talks to a tutor model and deploys to your AWS account.

The two projects before this one, the [quiz item writer](01-quiz-item-writer.md) and the [on-call agent](02-on-call-agent.md), are its two ready-made **recipes**. A recipe is a complete solution for one use case. The canvas also has 22 **patterns**. A pattern solves one technical problem, such as "SFT, then DPO", and keeps working when the data changes.

![A GRPO pipeline with verifiable rewards, dropped on the canvas as one wired pattern](../images/canvas-grpo-pipeline.png)

## Building a design

- **Parts in ten palette groups:** data and feedback, models, reward signals, rollout and sampling, trainers, agentic RL, objectives, evaluation, frameworks and deployment.
- **Typed connections.** Every connection point carries a type, such as prompts, preference pairs or a reward function. A connection that cannot work is refused, and the message says why.
- **Boxes.** A trainer that holds several models at once (PPO, GRPO, DPO and others) opens as a box. Each row is one model with its role: trainable, frozen or synced. Any slot can be swapped.
- **Settings with their source.** Each setting says where its default comes from, such as the TRL documentation, and values outside the usual range are flagged.
- **Checks that need no model call:** what is missing, what to add next, and Validate. They catch, for example, GRPO with a group size of 1, evaluating on training prompts, or using the same judge for the training reward and the final score.

![A trainer box: each row is one model held by the training job](../images/canvas-trainer-box.png)

## Learning while building

- **Lessons.** Every part has a lesson: the formula, a plain-English reading, every piece of the formula in its own colour, and where the part sits in a pipeline.
- **A tutor chat.** A model on Amazon Bedrock sees what is on the canvas and teaches from it, step by step. Parts it names appear as chips you can drag onto the canvas. Nothing changes until you click a suggestion.

![The tutor explains GRPO from what is on the canvas](../images/canvas-chat.png)

## From a design to Amazon EKS

The **Infrastructure** view draws how the design would run on an EKS Auto Mode cluster. **Deploy** then writes the whole deployment kit: the Kubernetes files, one workload per training stage, an evaluation job and three scripts. The scripts set everything up, run a trial or the full run, and delete everything afterwards.

![The Infrastructure view of a pipeline on Amazon EKS](../images/canvas-infrastructure.png)

## Test before you pay

A GPU run that fails after an hour wastes money, so the deploy step tests the kit in layers first, from free to paid. Each layer says what it proves and what it cannot prove, so a pass on a laptop is never mistaken for a pass on EKS.

| Layer | Where it runs | What it proves |
|---|---|---|
| 1 | Always, in seconds | Every generated file is well formed and every placeholder is filled in |
| 2 | A local Kubernetes cluster (kind) in Docker | A real Kubernetes API server accepts every object |
| 3 | This computer's CPU, with a tiny model (agent designs so far) | The agent loop, the grader, the reward and the update run end to end |
| 4 | A new EKS cluster, CPU only | EKS itself accepts every object, and the pods' role may use the bucket and the queue |
| 5 | The same cluster with a GPU | The design really trains for a few steps and the results come back |

Each layer lists the tools it needs on this computer, with install steps for macOS, Windows and Linux. Layers 4 and 5 only ever use a cluster the canvas made itself. The canvas keeps a list of every cluster it made, with a Delete now button, plus a safety timer in your AWS account that deletes a forgotten cluster.

![Test before you pay: the layers, what each proves, and what it needs](../images/canvas-test-layers.png)

## Every run is an experiment

When you deploy for real from the canvas, the run can be saved to the **Experiments dashboard** as one round of that design's experiment log. Before the run starts you write down:

1. the one change this round tests,
2. what you expect and why,
3. which score decides, what it is compared with, and by how much it must win.

These are saved before the run, so you decide what counts as a win before you see the score. When the run ends, the canvas reads the score from the results, puts it next to the comparison and marks the round "win" or "not a win". You then write what you decided.

![The experiment form, filled in before a deploy](../images/canvas-experiment-form.png)

A finished round shows the plan, every run with its 95% range, the result, what it means and the decision:

![One round of an experiment log: KTO, DPO and SFT on the same reviewer decisions](../images/canvas-experiment-round.png)

## Data

Each data part lists real public datasets that fit it, such as GSM8K and the Tülu 3 prompts next to a GRPO trainer, or UltraFeedback next to DPO, with their license, pinned version and role. Many show sample rows. The two recipes keep their own data in the canvas itself.
