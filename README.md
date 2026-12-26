# RL Post-Training Portfolio

This repository describes four projects about post-training language models with reinforcement learning (RL) and running that training on Amazon EKS. It holds the write-ups, the pictures and the measured results. The code of each project is kept private.

The setting for all four is the same: an organization that builds courses for AWS certifications. Its course writers draft quiz questions, reviewers accept or reject them, and its engineers run systems that sometimes fail at night. Each project asks whether a small open model, trained with RL, can take over part of that work at a lower cost than a large hosted model.

Every number on these pages comes from a real run on Amazon EKS with real GPUs, unless the page says otherwise.

## The four projects

| Project | What it does | Main result |
|---|---|---|
| [Quiz item writer](projects/01-quiz-item-writer.md) | Trains Qwen2.5-1.5B to write AWS knowledge-check questions that a course reviewer would accept. Compares seven training methods in three training libraries. | The judged score rose from 0.36 to 0.685, and correct answers from 36% to 72%. |
| [On-call agent](projects/02-on-call-agent.md) | Trains Qwen2.5-7B to investigate an alert in a simulated online shop of 13 services, using tools over many steps, and name the service at fault and the cause. | The agent named the right service in 48% of held-out tries, up from 20%, after 16 training steps. |
| [RL Builder canvas](projects/03-rl-builder-canvas.md) | A drag-and-drop tool for designing RL post-training pipelines, checking them, testing their deployment step by step, deploying them to Amazon EKS, and keeping an experiment log of every run. | Both projects above can be rebuilt on it as ready-made recipes, and their deployment kits are generated from it. |
| [AI Builder canvas](projects/04-ai-builder-canvas.md) | The same canvas for general AI systems: model architectures, training, serving, retrieval, agents and evaluation. | 215 building blocks in 19 palette groups, each with a lesson. |

## How the projects fit together

1. The quiz item writer and the on-call agent are the two real use cases. Each was built, trained and measured on Amazon EKS.
2. The RL Builder canvas turns each of them into a recipe: a complete pipeline you can drop on the canvas, change, test and deploy again.
3. The canvas keeps an experiment log for every design. The [experiment log](experiments.md) has eight rounds of the quiz writer and one round of the reviewer-feedback study so far, each with its question, its bar for success set before the run, its result and the decision that followed.
4. The AI Builder canvas shares the canvas engine and covers the parts of AI systems that are not RL.

## What I learned, in short

- **A reward that only checks format teaches format.** With code checks alone, the quiz writer learned the rules almost perfectly but its answers were not more correct. Adding a judge model to the reward raised correct answers from 36% to 72%.
- **Some problems should not be solved with training.** Moving the correct answer to a chosen letter (A to D) worked better with a short program run after generation (98.1% of answers at the asked letter) than with two GPU training runs (52.5% and 68.8%).
- **Check the judge before training on it.** At first, two judge models agreed on the wrong options of only 25 of 40 quiz items (62.5%). Training on a noisy judge would have taught noise, so the judge question was split and reworded first.
- **Two seeds are not enough for small effects.** In one round, the two seeds of the same method differed by 16 points, more than any difference between methods.
- **Agents need a world that can be checked.** The on-call agent could be trained because every incident is generated with a planted fault, so a grader knows the right answer without a person labelling anything.

## Pages

- [Project 1: Quiz item writer](projects/01-quiz-item-writer.md)
- [Project 2: On-call agent](projects/02-on-call-agent.md)
- [Project 3: RL Builder canvas](projects/03-rl-builder-canvas.md)
- [Project 4: AI Builder canvas](projects/04-ai-builder-canvas.md)
- [The experiment log of the quiz writer and the reviewer-feedback study](experiments.md)

## About the code

The code of the four projects is private. These pages describe what was built, how it works and what it measured. Open-source projects used here (Hugging Face TRL, veRL, OpenRLHF, vLLM, SGLang, PEFT, KEDA, Harbor and the Qwen models) belong to their authors.
