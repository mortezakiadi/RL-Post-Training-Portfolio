# Project 2: On-call agent

## The problem

The organization that builds the courses also runs the systems behind them: a web site, sign-in, a catalog, checkout and more. When an alert fires at night, the engineer on call must find which service is at fault and why. The service that raises the alert is often only a victim of a fault somewhere else.

The question for this project: can a small open model, Qwen2.5-7B, be trained with RL to investigate like a careful on-call engineer?

An agent is a model that works in a loop. It calls a tool, reads the result, decides on the next call, and finally gives an answer. Here the tools only read: they list services, fetch metrics, search logs, list recent deploys and read configs.

## Why this needs reinforcement learning

- **The right steps cannot be written down in advance.** Each incident needs a different path, so there are no example investigations to copy.
- **The answer can be checked.** Each incident is generated with a planted fault, so a grader knows the right service and cause and scores every try with no person labelling anything.
- **A prompt is not enough for a small model.** Without training, small models mostly blame the service that raised the alert.
- **A hand-written program only works for faults someone already knows.** Rules that know all nine fault signatures score 0.875, but they would miss any new kind of failure.
- **A large hosted model can do it, but it is slow and costly to run on every alert.** Claude Haiku 4.5 scores 0.90 without training. The point is to bring a 7B model closer to that.

## The incident world

![The stages of the design](../images/agent-stages.png)

A program generates every incident from a description and a seed.

- **A shop of 13 services:** a web front end, an API gateway, sign-in, catalog, search, checkout, payments, stock, an email worker, two PostgreSQL databases, a Redis cache and an Elasticsearch index. Each has 60 minutes of metrics, logs in its own format, 24 hours of deploys and its config.
- **One planted fault of nine kinds:** a bad config deploy, an exhausted connection pool, an expired certificate, rotated credentials, a memory leak, a full cache, a full disk, a slow query after a migration, or a CPU limit set too low. Each fault leaves the evidence it would really leave, such as an expired-certificate error or a saw-tooth memory graph with restarts.
- **Cascades:** the services that call the faulty one time out and log more errors than it does. This is why "blame the service with the most errors" scores 0.
- **Decoys:** a harmless deploy near the start, a short blip in a healthy database, and the everyday warnings every service writes.
- **A fair test:** 600 incidents, 480 for training and 120 held out. Six combinations of fault and service appear only in the held-out set, so the test measures whether the agent learned to investigate, not to remember.

One limitation: in this data the alert always fires on a victim, never on the faulty service itself.

## How one try is scored

![How the grader scores a diagnosis](../images/agent-grader.png)

The grader runs after the try and never talks to the agent. It holds the answer key, which no other container can read.

- **Outcome:** 1 for the right service and the right cause, 0.4 for the right service with the wrong cause, 0 otherwise.
- **Step points (weight 0.3):** +1 the first time the agent looks at the faulty service's own evidence, −1 for naming a service it never looked at, −0.5 for repeating a call.
- **Shaping:** a small cost per tool call, a penalty for a failed call, and a bonus for progress toward the answer.
- **Rules:** a judge model on Amazon Bedrock checks three written rules about how to investigate. Each broken rule costs 0.5.

![From the turns of one try to one score](../images/agent-reward-terms.png)

GRPO then compares each try with the other 7 tries of the same incident, so a try is rewarded for being better than its siblings.

## Results

![Mean outcome on the same 40 held-out incidents](../images/agent-baselines.png)

On 80 held-out tries (2 per incident over 40 incidents), before and after 16 GRPO steps:

| | Before training | After training |
|---|---|---|
| Mean grader outcome | 0.11 | 0.26 |
| Right service and right cause | 5% | 11% |
| Right service (cause right or wrong) | 20% | 48% |
| Blamed a service that only suffered from the fault | 74% | 49% |
| Looked at the faulty service before answering | 19% | 43% |
| Rules broken per try (judged by a model) | 0.43 | 0.25 |

- The way the agent investigates improved clearly. It looks at the faulty service more than twice as often and blames a victim much less.
- Naming the exact cause improved less, from 5% to 11%.
- This was a short run: 16 steps of 32 tries each, about 2 hours of training.

![Mean outcome of the training tries in each step](../images/agent-training-steps.png)

Each step draws 4 different training incidents, and some are much harder than others, so the bars jump around. The held-out test before and after training is the fair comparison.

## How it runs on Amazon EKS

![The physical design](../images/agent-architecture.png)

- **The cluster:** EKS Auto Mode in us-west-2. Auto Mode starts machines when pods wait and removes them when they are empty.
- **Two GPU machines,** one NVIDIA L40S each. One runs the vLLM server that answers the agents. The other runs the GRPO trainer, which updates a LoRA adapter and sends it to vLLM after every step.
- **The tries:** each try is one message on an Amazon SQS queue. KEDA starts one pod per message. The pod holds four containers: fetch, the incident world, the agent and the grader.
- **Isolation:** each try pod runs in its own Nitro Sandbox, a small virtual machine (Firecracker) with its own kernel. All four containers of the try share that one sandbox.
- **Permissions:** pods get AWS credentials through EKS Pod Identity. No key is stored anywhere.
- **Cost:** about $4.60 an hour while running. Setup, two trial runs and the full run took about 3.5 hours, roughly $17 in total.

## Problems the real run found

- The trial pod's CPU request was written as a number, and KEDA rejected it. It must be text.
- The trainer's task list was too big for a normal `kubectl apply`, so server-side apply is used.
- The rules judge spent its whole token budget thinking and returned no answer. It now has 2,000 tokens and only its text is read.
- Search results that contained the word "error" were counted as failed tool calls. A call now counts as failed only when the tool itself returned an error.

## Credits

Harbor, vLLM, TRL, PEFT, KEDA and Qwen are open-source projects owned by their authors. The incident data is generated and contains no real company's logs.
