---
title: "How Small Can a Language Model Be and Still Do Math?"
draft: true
authors:
    - Gokulakannan Sakthivel
    - Basil Varghese
date: 2026-12-15
description:
categories:
    - AI Research
    - LLM
---

TL;DR: We trained six language models from scratch, from 1M to 1.3B parameters,
and about 50M parameters was the smallest size that solved two- and three-step
word problems with 90% accuracy.

<!-- more -->

_By Gokulakannan Sakthivel and Basil Varghese_

A language model that runs offline on a phone can help with math homework only
if it can still reason. Small models are cheap to train and to run, and we wanted
to know how small one can get before multi-step reasoning breaks down.

Over one semester, the two of us trained six decoder-only models from scratch,
at 1M, 10M, 50M, 119M, 358M and 1.31B non-embedding parameters. Every model went
through the same four training stages on the same data, and we tested every
stage on the same problems. No model judged another model's answers: an answer
counted as correct when it matched the dataset's answer.

_This post summarizes our MSML610 class project at the University of Maryland.
The paper, the code and the models are linked at the end._

## Why Math and Logic

Grade-school math and simple deductive logic have answers you can check. A word
problem ends in a number, and a logic question ends in "yes", "no" or
"unknown". With checkable answers, you can score a model with exact match and
use correctness as a training reward, without a larger model in the loop.

Earlier work answers parts of our question. TinyGSM reached high GSM8K scores
with 1.3B models, but it used a second 1.3B model as a verifier and data
written by GPT-3.5. SmolLM2 and Qwen2.5 report math results at a few fixed
sizes after training on trillions of tokens of general text, so you cannot tell
the effect of size apart from the effect of data. We kept one recipe and
changed only the size.

## The Recipe

All six models use the Qwen2 architecture with a 2,048-token context and a
32,763-token vocabulary that gives each digit its own token. The pretraining
data is 90% open math datasets (FineMath, TinyGSM, OpenMathInstruct-2 and
smaller sets) and 10% problems we generated ourselves. Our generators write
arithmetic, symbolic math, word problems and logic puzzles with worked
solutions, one step per line. We confirmed every logic label with the z3 solver,
and our scripts recompute every arithmetic step. Before training, we
removed every document that shared a 13-word sequence with any test set.

Each model then went through four stages, shown in Figure 1:

1. **Pretraining**: next-token prediction on 0.5B tokens (1M model) up to 12B
   tokens (1.31B model)
2. **Supervised fine-tuning (SFT)**: problem and solution pairs
3. **Rejection-sampling fine-tuning (RFT)**: training on the model's own correct
   answers
4. **GRPO**: reinforcement learning with a reward of 1 for a correct final answer

![Training pipeline](reports/figures/fig0_pipeline.png)

_Figure 1. Data flows into pretraining, then SFT, RFT and GRPO; we evaluate
every stage on the same test sets_

## The Smallest Size That Works

We called a size reliable when it reached 90% accuracy. On our generated word
problems, the 50M model solved 98% of two-step problems and 92% of three-step
problems. The 10M model fell short at 86% and 80%, and the 1M model solved 11%
and 3%. Arithmetic expressions need more capacity as the number of operations
grows: two operations reach 95% at 50M, three reach 95% at 119M, and four reach
97% at 358M (Figure 2).

![Arithmetic accuracy by number of operations](reports/figures/fig2_arithmetic_by_steps.png)

_Figure 2. Arithmetic accuracy by number of operations and model size; training
covered 1 to 4 operations, and 5 to 8 test longer problems_

Two caveats apply. Real problems are much harder than generated ones: the 50M
model solves 95% of two-operation expressions but 27% of GSM8K. Larger models
also saw more pretraining tokens, so these thresholds mix model size with data
size.

## Pretraining Does Most of the Work

On GSM8K, the pretrained models score from 2.1% at 1M to 47.5% at 1.31B.
Fine-tuning did less than we expected. SFT and RFT did not raise GSM8K at any
size, and GRPO added 4.8 points at 10M and 3.0 points at 119M, with changes
within noise at the other sizes. Each doubling of size also buys less: going
from 358M to 1.31B, 3.7 times the parameters, adds 4 points (Figure 3).

![Validation loss and GSM8K accuracy by size](reports/figures/fig1_scaling.png)

_Figure 3. Validation loss falls with every increase in size; GSM8K accuracy
rises but flattens at the top, and post-training moves it by a few points at most_

We think format explains part of this. We converted the real datasets to our
format before pretraining, so the pretrained models already wrote GSM8K answers
in the right shape. The largest model also knows more than its first answer
shows: it gets 46.3% right on its first try and 70.0% when we count any correct
answer among eight samples.

## Reading the Wrong Answers Paid Off

Fine-tuning earned its keep when we aimed it at a failure we had found by
reading outputs. After pretraining, our models scored 0.4% to 13% on
ProofWriter, a logic benchmark, below the 34% you get by always giving the most
common label. Most of their answers never reached a final label, because our
logic data used template English and ProofWriter's wording was new to them. We
added 60,000 ProofWriter proofs to the fine-tuning data, and every size rose to
51% to 64%.

Long arithmetic had a similar fix. We taught the models to rewrite the
remaining expression after each step, and with this fix in the fine-tuning data,
accuracy on problems with 5 to 8 operations rose by 15 points at 10M and 48
points at 1.31B. Deep proofs remain
a weak spot. On proofs that need five steps, the 119M and 1.31B models answer
"unknown" for 61% and 69% of problems, and our training proofs stopped at
three steps.

## Is the Reward Worth It

GRPO trains on the reward alone, so we asked whether a supervised model given
the same compute would do as well. We trained a control from the same starting
checkpoint with ordinary fine-tuning on the same problems, for about 20% more
GPU time than GRPO. GRPO beat the control on GSM8K by 11.1 points at 119M and
8.3 points at 358M (Figure 4).

![GRPO against a supervised control](reports/figures/fig5_grpo_vs_supervised.png)

_Figure 4. Greedy accuracy of the starting checkpoint, the supervised control
and GRPO at two sizes, with 95% intervals_

The gap overstates the reward's value. The control made about 21 passes over
the problems, overfit and fell below its own starting point. Our conservative
estimate of what the reward adds is GRPO's gain over its starting point: 3.0
points at 119M, which is significant, and 0.9 points at 358M, which is within
noise. The reward also has a cost: it checks only the final answer, and accuracy
on 5- to 8-operation arithmetic fell by 5 to 7 points at 10M, 50M and 119M.

## Two Ideas That Did Not Help

We expected logic training to help arithmetic. At 10M and 50M, we pretrained a
variant without the logic data, and GSM8K moved by 0.6 and 1.8 points, inside
the noise. We also tried ordering the generated problems from easy to hard. At
10M the curriculum lowered GSM8K by 2.1 points and SVAMP by 5.0, and at 50M it
matched the fixed mixture.

## How Our Models Compare

Our 119M model scores 38.4% on GSM8K, ahead of SmolLM2-1.7B at 27.1% and
Qwen2.5-0.5B at 34.6%. Qwen2.5-1.5B scores 62.2%, 16 points above our largest
model (Figure 5). Read this comparison with care: we fine-tuned our models on
this answer format, and we prompted the open models with eight worked examples.
They also trained on trillions of tokens, against our 0.5B to 12B.

![Comparison with open models](reports/figures/fig8_open_models.png)

_Figure 5. GSM8K, SVAMP and ProofWriter accuracy against total parameters, for
our final models and open models prompted with a few examples_

## Limitations

We trained each model once, so differences of a few points between stages could
change with a second run. Our intervals cover the noise of the test problems,
and the noise of training stays unmeasured. Several of our open datasets came
from larger models, so our models learn from that distillation, even though no
large model runs anywhere in our pipeline.

## Takeaways

- About 50M parameters reached 90% on two- and three-step word problems, and
  three-operation arithmetic needed about 120M
- Size and pretraining data set the real-benchmark score, and fine-tuning paid
  off when we aimed it at a failure found by reading wrong answers

Training all six models through the four stages took 138.6 H100 GPU-hours. You
can download the six models from
[Hugging Face](https://huggingface.co/ShigaGo9), and the
[project folder](https://github.com/gpsaggese/gpsaggese.github.io/tree/master/class_project/msml610/Fall2026/projects/UmdTask778_MSML610_Fall2026_Create_a_Small_Language_Model_for_Logic)
holds the code, the evaluation results and the paper
([`paper/paper.md`](https://github.com/gpsaggese/gpsaggese.github.io/blob/master/class_project/msml610/Fall2026/projects/UmdTask778_MSML610_Fall2026_Create_a_Small_Language_Model_for_Logic/paper/paper.md)).
Try the 1M model on your laptop, and see how far one million parameters gets
you on a two-step problem.
