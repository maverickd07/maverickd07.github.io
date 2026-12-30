---
layout: post
title: Which answers should a model study?
date: 2026-12-30 12:27:00 +0100
description: Picking the most confident answers gave me about 82 more correct examples in a set of 432. How much did that help on a fresh test?
---

Suppose you have a stack of 864 flashcards you wrote from memory. You have time to study exactly half of them. A friend has the answer key, but you only get to see it after you pick your 432 cards.

Would you pick the ones you feel most confident about?

I tried a version of this with Qwen3-14B in [Inward](https://github.com/maverickd07/inward-learning-lab). The model supplied its own answers. I could measure how often they were right, and I could also teach the model from the cards it kept. That gave me two chances to find out whether confidence was useful.

## How a card gets made

Take a question like “What is the capital of the country where this person was born?” To make a training example, I first asked the model for the person’s birth country. I put its answer into the prompt as a hint and asked it for the capital.

The front of the card held the original question, with the hint removed. The back held the model’s answer to the second prompt. A mistake about the birth country could easily survive the whole process. The model might name the capital of the wrong country with great confidence.

I ranked the answers by the average log probability the model assigned to the tokens it generated. In plain terms, that score measures how predictable the answer was to the model as it wrote it. The answer key played no part in the ranking.

## A much cleaner stack

Of the 864 answers, 445 were correct. Keeping the most confident half gave me **305 correct answers out of 432**. Three equally sized random samples contained 215, 222 and 233 correct answers. So the filter bought me about 82 extra correct answers on average, with the same number of cards to study.

I fine-tuned a separate copy of the model on each stack, then gave it new questions without hints. Each test contained 500 questions. The table shows average accuracy across three training seeds.

<div class="table-responsive">
  <table class="table table-sm" aria-label="Test accuracy after training on 432 examples selected by confidence or at random">
    <thead>
      <tr>
        <th scope="col">What changed on the test?</th>
        <th scope="col" class="text-right">Most confident half</th>
        <th scope="col" class="text-right">Random half</th>
      </tr>
    </thead>
    <tbody>
      <tr><th scope="row">New people, familiar question types</th><td class="text-right">45.7%</td><td class="text-right">45.0%</td></tr>
      <tr><th scope="row">Familiar people, new question types</th><td class="text-right">52.1%</td><td class="text-right">48.5%</td></tr>
      <tr><th scope="row">New people and new question types</th><td class="text-right">53.5%</td><td class="text-right">54.1%</td></tr>
    </tbody>
  </table>
</div>

The middle row looks promising. Think of going from a question about a country’s capital to one about its currency, while keeping the person in the question familiar. The advantage shrank when I changed the people as well. On that last test the random sample even had a small lead.

With just three seeds, I’d be wary of picking a winner from a difference of six tenths of a percentage point. The part I’d trust most here is how well the filter cleaned up this particular stack. Its value for the next test depended on which test I picked.

## What did the filter throw away?

I’d like to look at the 140 correct answers that fell below the cutoff. Did they cover people, countries or question types that barely appeared in the confident half?

One way to check would be to reserve the same number of slots for each question type in both stacks, then repeat the selection within each type. If the result changed, I’d have a reason to look more closely at the mix of examples. When a model picks its own study material, it also gets a say in what it never has to practice.

I used the original scoring rule from [experiment 8](https://github.com/maverickd07/inward-learning-lab/blob/main/inward/results/handoff_analysis_20261003/exp8_filtered.py). The [results file](https://github.com/maverickd07/inward-learning-lab/blob/main/results/report_final_20261011/evidence.json) gives the per-seed scores under `exp8.groups` and the card counts under `exp8.training_quality`.

[← All posts]({{ '/blog/' | relative_url }})
