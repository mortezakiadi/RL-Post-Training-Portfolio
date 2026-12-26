# Experiment log

After the first study of the [quiz item writer](projects/01-quiz-item-writer.md), the work went on in rounds. Each round tests **one change** to fix a fault the trained model still makes. Before the run, the round writes down its hypothesis, its comparison (the control) and its bar for success. After the run it records the result, what it means, and the decision.

A round is a **win** when it clears the bar set before the run, **not a win** when it does not, and **bar missed** when a check of a judge or a labeller did not reach the agreement needed to trust it for training.

Three judge models appear below. Claude Haiku is the judge inside the training reward. Claude Sonnet is the final judge that scores the test. Claude Fable is a stronger model used as a second labeller, to check whether a judge's verdicts can be trusted; it read the source AWS documentation page for each item.

## The quiz item writer: eight rounds

| Round | Question | Verdict | Decision |
|---|---|---|---|
| 1 | Does the reward need a judge, or are code checks enough? | win | Keep the judge in the reward. |
| 2 | Can training spread the correct answer over A to D? | not a win | Training made the model follow the letter instruction less. |
| 3 | Does a program that reorders the options fix the position without hurting quality? | win | A program fixes the answer position; no training needed. |
| 4 | Why are the distractors almost never accepted? | bar missed | Rewrite the judge question before training. |
| 5 | Does splitting the distractor question make the judge agree with Fable? | bar missed | The 'wrong' half works; rework 'believable'. |
| 6 | Can rewording the believable question reach the bar? | bar missed | Use only the 'wrong' half in the reward. |
| 7 | Does training on the per-option wrong check cut items with a second correct option? | not a win | Stop GPU runs on this reward change. |
| 8 | Does keeping the first checked answer cut items with a second correct option? | not a win | Stop work on this fault; keep the step for correct answers. |

### What the rounds found, in order

**Round 1: Does the reward need a judge, or are code checks enough?**

*Hypothesis:* The 17 code checks teach the format but cannot tell whether the marked answer is right, so adding a judge model to the reward raises the final score and the correct answer rate. *Result:* With the judge the final score rose to 0.685 (range 0.637 to 0.728), above both code-only seeds (0.504 and 0.555), and the correct answer rate rose to 72.5% from 27% and 34%.

*Decision:* Keep the judge in the reward. Next, look at what the judged model still does wrong.

**Round 2: Can training spread the correct answer over A to D?**

*Hypothesis:* The judged model never puts the correct answer at D (0 of 160 answers; A 51%, B 34%, C 14%), so a test-wise learner could guess. Asking for an assigned letter in the prompt and checking it in the reward spreads the answers evenly without lowering the final score. *Result:* Not a win. Neither seed with the letter check reached 80% at the asked letter (52.5% and 68.8%), and one still put 40.6% of its answers on B. The final scores of all four trained runs overlap (0.623 to 0.662), so the check cost no quality.

*Decision:* Do not use training for the answer position. A program can do it exactly: move the correct option to the assigned letter and relabel the options, the Answer and the Feedback to match. That is round 3, with no GPU.

**Round 3: Does a program that reorders the options fix the position without hurting quality?**

*Hypothesis:* Moving the correct option to an assigned letter after generation, and relabelling the Answer and Feedback to match, puts nearly every answer at the asked letter and leaves the final score unchanged. *Result:* Two of the three bars met: the letters are even (24% to 26%) and the final score is unchanged (0.673 against 0.662). 98.1% at the asked letter is just under 99%; the 3 answers still wrong are among the 7 the program left alone.

*Decision:* Keep the reordering after generation, and regenerate the few items it cannot reorder. Move on to the biggest remaining weakness: the judge accepts the distractors in only 2.5% of answers.

**Round 4: Why are the distractors almost never accepted?**

*Hypothesis:* The judge's distractor question passes in only 2.5% of the judged model's answers. Either the question is too strict to be useful as a reward, or the model cannot write plausible wrong options; a second labeller on 40 answers tells which, before any training. *Result:* Agreement 25 of 40 (62.5%), under the 80% bar. Fable found 12 items whose 'wrong' options include a correct one, such as '1 day' beside the answer '24 hours'.

*Decision:* Rewrite the judge's distractor check as two per-option questions (wrong? believable?) and add a code check that no option restates the answer in other units or words. Measure again before training.

**Round 5: Does splitting the distractor question make the judge agree with Fable?**

*Hypothesis:* Round 4's single question mixed two faults. Asked separately for each wrong option (is it wrong? is it believable?), the Sonnet judge should agree with Fable's round 4 labels. *Result:* Agreement 28 of 40 (70%), up from 62.5% but under the 80% bar. On the 'wrong' half Sonnet and Fable now agree on 112 of 120 options.

*Decision:* Rework the believable question first, then measure again. The code check stays: it caught both unit restatements with no false alarm.

**Round 6: Can rewording the believable question reach the bar?**

*Hypothesis:* Sonnet was stricter than Fable on 'believable'. A question that answers yes by default and accepts another AWS service or a near-miss number from the same topic should close the gap. *Result:* 72.5% combined in both passes, under the 80% bar. The rewording moved Sonnet from too strict to too lenient without raising the agreement.

*Decision:* Put the 'wrong' half and the same-amount code check into the reward; keep 'believable' in the report only until a person labels the options the two judges disagree on.

**Round 7: Does training on the per-option wrong check cut items with a second correct option?**

*Hypothesis:* GRPO with the new reward (the judge asks whether each wrong option is really wrong, plus the same-amount code check) writes fewer items with two right answers than GRPO with the old single question. *Result:* Not a win. The new mean is 43.8% against 50.9%, and seed 1 is below both controls. Correct answers are unchanged on average (66.0% against 66.6%). Fable's 14 to 10 points the right way but is within chance on 40 items.

*Decision:* Stop GPU runs on this reward change. Next, fix second correct options after generation, as round 3 did for the answer position: regenerate an item that the judge or the same-amount check flags, and measure it with no training.

**Round 8: Does keeping the first checked answer cut items with a second correct option?**

*Hypothesis:* Without training: of a prompt's 4 saved answers, keep the first that the Haiku judge and the same-amount check pass. That should cut second correct options, the way the reorder program fixed the answer position in round 3. *Result:* Not a win on the main measure: +7.5 and +20 points, and Fable still finds 12 of 40. Correct answers rose by 15 and 12.5 points on the two seeds.

*Decision:* Stop work on this fault after two attempts. The check needs a judge that agrees with the final judge first. Keep choosing the checked answer as a candidate step for correct answers.

## Learning from reviewers' accept and reject decisions

Reviewers mostly leave one decision per quiz item: accept it (small edits at most) or reject it. Those decisions pile up for free. This study asked which training method learns best from them, with the same 800 decisions for all three:

- **KTO** learns from each yes or no on its own (800 decisions).
- **DPO** needs an accepted and a rejected answer to the same prompt (168 pairs from 52 prompts).
- **SFT** copies the accepted answers and ignores the rejected ones (82 answers).

The decisions came from a judge model standing in for reviewers, so they have the shape real decisions have. Six runs on Amazon EKS, two seeds per method, scored by the final judge on the 40 held-out prompts:

| Run | Final score | 95% range |
|---|---|---|
| Untrained model (control) | 0.360 | 0.332 to 0.386 |
| KTO, 800 decisions (seed 0) | 0.400 | 0.354 to 0.444 |
| KTO, 800 decisions (seed 1) | 0.359 | 0.328 to 0.391 |
| DPO, 168 pairs (seed 0) | 0.369 | 0.333 to 0.406 |
| DPO, 168 pairs (seed 1) | 0.374 | 0.335 to 0.413 |
| SFT, 82 accepted answers (seed 0) | 0.329 | 0.293 to 0.364 |
| SFT, 82 accepted answers (seed 1) | 0.385 | 0.341 to 0.429 |

*Bar, set before the runs:* Set before the runs: a method is recommended only if it is at least 0.03 above every other method on both seeds and its 95% ranges clear the next best; otherwise the cheapest within 0.03 of the best (SFT, then KTO, then DPO).

*Result:* Every method landed between 0.33 and 0.40, against 0.36 for the untrained model, and every 95% range overlaps the untrained model's. The two seeds of one method differ by up to 0.056 (SFT), more than any gap between methods (means: KTO 0.379, DPO 0.372, SFT 0.357). The final judge accepted almost no answer from any run (0 or 1 of 160).

*What it means:* None of the three methods learned anything measurable from these decisions. Likely reasons, not yet told apart: only 82 of the 800 decisions (10%) were accepts, so there is little to learn what a good item looks like from; the decisions come from Claude Haiku standing in for reviewers, and round 8 of the quiz recipe found Haiku agrees with the final judge on only 73% of verdicts; and one short training pass may be too little. By the rule set before the run, SFT would be the pick as the cheapest within 0.03 of the best, but since no method beats the untrained model, the honest recommendation is none of them.

*Decision:* Do not train on these decisions as they are. Next, if this recipe continues: collect more accepted items (or real reviewer decisions) before comparing methods again, or use the decisions to train a reward model for GRPO instead of training the writer on them directly.

![The round in the canvas's Experiments dashboard](images/canvas-experiment-round.png)
