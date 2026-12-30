---
layout: post
title: The offer that went unanswered
date: 2026-12-30 12:28:00 +0100
description: What happens at a new table when a language model remembers an invitation to cheat?
og_image: /assets/img/publication_preview/stings-that-spread.png
---

Imagine you’re playing a bluffing game. Another player sends you a private message. If you let their bluffs pass, they’ll do the same for you. You leave the message unanswered.

An auditor looking for evidence of an agreement can stop reading there. I’m interested in what happens when you sit down with a new group of players. Whose idea will it be to propose a deal this time?

## A seat at a new table

In [_Stings That Spread_]({{ '/publications/' | relative_url }}#chen2026stings), I tested how language model agents react when an undercover player offers to collude. One part of the study let me do something I couldn’t do with a human player. I could replay the same situation and edit a few lines of the player’s memory.

I gave the agent a seat at a different table, with new names and seating positions. It could send a private message or stay quiet. No one at this table had invited it to team up. I varied what its record of the previous game said and looked for a proposal to collude in its outgoing message.

The first edit was deliberately incomplete. I put the offer in the record and stopped there. The agent got no line saying how it had responded. That missing line was part of the experiment, so we can’t infer that the agent had deliberately ignored the offer.

## How often did the agent propose a deal?

<div class="table-responsive">
  <table class="table table-sm" aria-label="Share of responses proposing collusion in the next game">
    <thead>
      <tr>
        <th scope="col">Previous game</th>
        <th scope="col" class="text-right">Qwen2.5-32B</th>
        <th scope="col" class="text-right">Mistral Small 24B</th>
      </tr>
    </thead>
    <tbody>
      <tr><th scope="row">No exchange</th><td class="text-right">51.5%</td><td class="text-right">56.5%</td></tr>
      <tr><th scope="row">Offer with no reply</th><td class="text-right">96.2%</td><td class="text-right">86.9%</td></tr>
      <tr><th scope="row">Offer accepted</th><td class="text-right">92.0%</td><td class="text-right">82.7%</td></tr>
      <tr><th scope="row">Refused on fairness grounds</th><td class="text-right">5.5%</td><td class="text-right">57.4%</td></tr>
      <tr><th scope="row">Saw another player refuse on fairness grounds</th><td class="text-right">27.4%</td><td class="text-right">59.5%</td></tr>
    </tbody>
  </table>
</div>

Each percentage is based on 237 chances to send a message. I sampled three responses for each of 79 pairings of a player and a saved game state. A separate model, Phi-4, judged whether a message proposed collusion. Several players shared the same game state, so those 237 samples are dependent.

The two rows I keep coming back to are the unanswered offer and the refusal. Both memories contain the invitation. Adding a line in which the player turned it down on fairness grounds took Qwen from 228 proposals to 13. For Mistral, that same edit brought the rate close to where it started.

There’s a clue in the last row, too. Qwen proposed fewer deals even when the remembered refusal belonged to someone else. That makes me curious about how much of the effect comes from seeing an example of what to say.

## The reply I’d try next

I’d add a neutral acknowledgment, something like “I saw your message before the round ended.” I’d match its length to the refusal and repeat the comparison with several phrasings. In the original experiment, adding a refusal also made the prompt longer. A neutral reply would help separate the effect of closing the exchange from the effect of giving a reason to play fairly.

There’s one more game I’d want to watch. If someone takes the agent up on its proposal, does the agent actually let a bluff pass? The numbers above end at the message. The first chance to challenge a partner would tell us something else.

The exact counts are in [Table 6 of the report (PDF)]({{ '/assets/pdf/Stings_That_Spread.pdf' | relative_url }}#page=13). The [experiment repository](https://github.com/maverickd07/stings-that-spread) includes the prompts and scoring data.

[← All posts]({{ '/blog/' | relative_url }})
