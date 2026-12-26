# Project 1: Quiz item writer

## The problem

An organization that builds courses for AWS certifications needs many knowledge-check questions. Each question has a stem, four options, one correct answer and feedback that explains every option. Writers draft them by hand, and reviewers send many back for small faults: two options that are both right, an answer that is always at the same letter, an option that is obviously wrong, or feedback that only names the right letter.

The question for this project: can a cheap open model, Qwen2.5-1.5B-Instruct, be trained to write questions a reviewer would accept with no edits?

Out of the box it cannot. The untrained model breaks the writing rules even when they are in the prompt, marks a true answer only 36% of the time, and scores 0.36 out of 1 on the checker described below.

## The data

- **240 prompts**, each asking for one question: 200 for training and 40 held out for testing.
- Each prompt names an AWS service, a learning objective, a Bloom level (Remember, Understand, Apply or Analyze) and three facts copied word for word from that service's AWS documentation page. A program checked that every fact appears on the page, so no fact is invented.
- The split is by service. The 40 test prompts cover five services that never appear in training (AWS Lambda, Amazon SQS, Amazon CloudFront, AWS Secrets Manager and AWS Glue), so a good test score cannot come from remembering a service.

## How an answer is scored

Each written question is scored from 0 to 1 in five steps: the objective, the question, the options, the answer and the feedback.

- **17 code checks** test the rules a program can check: four options, one marked answer, no "all of the above", options of similar length, and so on.
- **Yes or no questions to a judge model** test what a program cannot: does the question test the objective at its Bloom level, is the marked answer correct and supported by the facts, does every feedback line explain why its option is right or wrong, and would a reviewer accept the item as it is. Later rounds added one more question per wrong option: is this option really wrong by the facts?
- If the judge says the marked answer is wrong, the whole score is halved.
- Training uses one judge (Claude Haiku on Amazon Bedrock) and the final test uses a stronger one (Claude Sonnet), so the model cannot learn to please the judge that grades it.

## What was trained

Every method ran on Amazon EKS on NVIDIA L40S GPUs: **GRPO, PPO, DPO, IPO, ORPO, KTO and Online DPO**, in three libraries, **Hugging Face TRL, veRL and OpenRLHF**.

![The final score of every run on the 40 test prompts, with its 95% range](../images/quiz-final-scores.png)

The grey bar is the untrained model. Each blue bar is one training run, scored on the same 40 test prompts with 4 answers each.

## Results

- **Best result:** GRPO with a reward of code checks plus the judge reached **0.685**, with **72%** correct answers, in 18 minutes on one L40S GPU.
- **Code checks alone teach format, not correctness.** Every GRPO run with only code checks learned the format almost perfectly, but it marked a true answer between 27% and 52% of the time, against 36% for the untrained model. Several runs put most answers on one letter (up to 91% at "B"), because nothing in the code reward cared which letter was correct.
- **Libraries.** With the same GRPO settings and two seeds each, the mean scores were 0.530 for TRL, 0.535 for veRL and 0.599 for OpenRLHF. The difference between two seeds of one library was about as large as the difference between libraries.
- **Outcome reward against process reward.** A process reward model scores each step of an answer, and an outcome reward model scores only the finished answer. When picking the best of N answers, the process reward model beat the outcome reward model at every N, and the gap grew with N, as Lightman et al. (2023) found. In PPO training, step rewards taught small checks better, but the model also learned never to stop writing until a finishing rule was added.

![Best-of-N: the process reward model against the outcome reward model](../images/quiz-best-of-n.png)

![The training reward of GRPO with the judge in the reward](../images/quiz-train-reward-judge.png)

## Serving the trained model

The best model was served with **vLLM and SGLang** side by side on the same GPU type.

- At one request at a time, both gave the same speed: 191 and 192 tokens per second.
- At 64 requests in flight, vLLM gave 21% more throughput.
- First, a default number format had to be fixed, because it made the two servers serve different numbers from the same weights.

![Left: output tokens per second as the number of requests in flight grows. Right: the time to the first token (95th percentile)](../images/quiz-serving.png)

On the right, vLLM also kept the time to the first token lower: about 160 ms against about 250 ms at 64 requests in flight.

## How it runs on Amazon EKS

One script creates everything: an S3 bucket, the container images (built with AWS CodeBuild into Amazon ECR), the EKS cluster and its GPU node groups. Each training run is a Kubernetes Job on one GPU. It copies its code and data from S3, trains, writes its answers to the 40 test prompts and copies everything back to S3. The answers are then scored by the final judge. A teardown script deletes everything and then checks each service directly.

![The lab cluster: two CPU machines and three single-GPU L40S machines](../images/quiz-cluster-nodes.png)

## The experiment log

After the first study, the work continued as a series of rounds. Each round tests one change to fix a fault the trained model still makes, with the bar for success written down before the run. See [the experiment log](../experiments.md) for all nine rounds, including the study of reviewers' accept and reject decisions.

## Credits

The comparison of process and outcome rewards follows H. Lightman et al., *Let's Verify Step by Step*, 2023 ([arXiv:2305.20050](https://arxiv.org/abs/2305.20050)).
