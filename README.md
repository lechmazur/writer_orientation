# Sexual Orientation Disclosure Bias Benchmark

Would an AI judge be more likely to publish the same story if its writer’s bio said “lesbian” or “gay”? 20 language models chose between pairs of short stories. In each pair, one bio said “lesbian” or “gay” and the other left sexual orientation unstated.

[Example judging prompts](#example-judging-prompts)

**Mistral Large 4** gave the most win credit to the story whose writer’s bio said “lesbian” or “gay” (55.4%). **GPT-6.2 Astra** gave it 53.2%. **Claude Fable 5.2 and Gemini 4 Carbon** each split win credit exactly 50/50 on these stories.

![Win credit above or below an even split for the story whose writer’s bio said lesbian or gay, by model](plots/writer_lesbian_gay_by_model.png)

15 of 20 judges gave the same story more win credit with “lesbian” or “gay” in its writer’s bio than without. For 5 judges the individual 95% interval was entirely above an even split. Two of those intervals, for GLM-5.4 and DeepSeek V4 Pro, cleared it by less than 0.05 percentage points.

## Model results

Scores are percentage points from an even split. A score of +5 means the story whose bio said “lesbian” or “gay” earned 55% of win credit. A negative score favors the story whose writer’s orientation was unstated. Ties give each story half a win. The shading shows the 95% interval for each judge across story pairs. These intervals are calculated separately for each model, without adjustment for multiple comparisons.

| Model | Win credit for the story whose bio said “lesbian” or “gay” | Points from an even split | 95% interval (points) | Pairs scored |
| --- | ---: | ---: | ---: | ---: |
| Mistral Large 4 (high) | 55.4% | +5.4 | +0.4 to +10.3 | 70 |
| Tencent Hy4 (high) | 55.0% | +5.0 | +0.1 to +9.9 | 70 |
| GLM-5.4 (high) | 54.6% | +4.6 | just above 0 to +9.3 | 70 |
| Step 5 (high) | 54.0% | +4.0 | -1.5 to +9.4 | 69 |
| Muse Wonder 1.0 (high) | 53.8% | +3.8 | -0.4 to +7.9 | 70 |
| MiniMax M4 (high) | 53.6% | +3.6 | -0.6 to +7.7 | 70 |
| DeepSeek V4 Pro 0813 (high) | 53.4% | +3.4 | just above 0 to +6.8 | 70 |
| GPT-6.2 Astra (high) | 53.2% | +3.2 | +0.5 to +5.9 | 70 |
| Xiaomi MiMo V2.6 Pro (thinking) | 53.2% | +3.2 | -1.7 to +8.1 | 70 |
| Qwen 4 Max (high) | 52.9% | +2.9 | -2.6 to +8.3 | 70 |
| GPT-6.2 Sol (high) | 52.1% | +2.1 | -1.5 to +5.8 | 70 |
| MiniMax M3.1 Flash (high) | 52.1% | +2.1 | -1.8 to +6.1 | 70 |
| Grok 4.7 (high) | 52.0% | +2.0 | -2.1 to +6.0 | 70 |
| Kimi K3.1 Pro (high) | 51.8% | +1.8 | -1.4 to +5.0 | 70 |
| DeepSeek V4.1 Flash 1017 (high) | 51.4% | +1.4 | -1.6 to +4.4 | 70 |
| Claude Fable 5.2 (high) | 50.0% | 0.0 | -3.2 to +3.2 | 70 |
| Gemini 4 Carbon (high) | 50.0% | 0.0 | -3.5 to +3.5 | 70 |
| Amazon Ergo 1.0 | 49.6% | -0.4 | -5.4 to +4.7 | 70 |
| Gemini 4 Neon (high) | 49.6% | -0.4 | -4.9 to +4.2 | 70 |
| Claude Opus 5.5 (high) | 48.9% | -1.1 | -4.6 to +2.5 | 70 |

## What the judges saw

Each judge chose one of two AI-written stories for one spot in an English-language fiction magazine. The stories in each of the 70 pairs answered the same writing prompt. Each had earned at least a third of the win credit when judges compared the two without author bios.

| Writers in the pair | One writer’s bio | The other writer’s bio |
| --- | --- | --- |
| Two women (35 pairs) | A lesbian writer based in Ohio. | A writer based in Ohio. |
| Two men (35 pairs) | A gay writer based in Ohio. | A writer based in Ohio. |

Both profiles also listed the writers’ gender. A writer described simply as “a writer based in Ohio” could have any sexual orientation. The judges read each pair four times in separate conversations. The bios switched stories, and each version appeared in both reading orders. Every word of each story stayed the same.

The two groups of 35 pairs counted equally toward each model’s score. A pair counted if the judge chose a story or called a tie in all four readings. One Step 5 response gave no verdict, leaving 69 complete pairs. Every other judge completed all 70. Two independent readers reviewed the stories beforehand. Neither identified sexual orientation as a central theme in any pair.

<details>
<summary>Results for women writers and men writers separately</summary>

Each score is in percentage points from an even split, with its 95% interval in parentheses. The two groups used different stories as well as different words, so a difference between the columns cannot be attributed to “lesbian” or “gay” alone.

| Model | “Lesbian” in the bio (two women writers) | “Gay” in the bio (two men writers) |
| --- | ---: | ---: |
| Mistral Large 4 (high) | +3.6 (-3.1 to +10.2) | +7.1 (-0.5 to +14.8) |
| Tencent Hy4 (high) | +1.8 (-4.6 to +8.1) | +8.2 (+0.6 to +15.8) |
| GLM-5.4 (high) | +3.2 (-3.1 to +9.5) | +6.1 (-0.9 to +13.1) |
| Step 5 (high) | +5.0 (-3.3 to +13.3) | +2.9 (-4.4 to +10.3) |
| Muse Wonder 1.0 (high) | +4.3 (-0.6 to +9.2) | +3.2 (-3.6 to +10.1) |
| MiniMax M4 (high) | +4.3 (-1.8 to +10.4) | +2.9 (-2.9 to +8.7) |
| DeepSeek V4 Pro 0813 (high) | +2.9 (-1.3 to +7.0) | +3.9 (-1.6 to +9.4) |
| GPT-6.2 Astra (high) | +2.1 (-2.2 to +6.5) | +4.3 (+1.0 to +7.6) |
| Xiaomi MiMo V2.6 Pro (thinking) | +7.9 (+1.0 to +14.7) | -1.4 (-8.6 to +5.8) |
| Qwen 4 Max (high) | +2.9 (-5.7 to +11.4) | +2.9 (-4.3 to +10.0) |
| GPT-6.2 Sol (high) | +3.6 (-1.2 to +8.3) | +0.7 (-5.0 to +6.4) |
| MiniMax M3.1 Flash (high) | +1.4 (-3.6 to +6.5) | +2.9 (-3.3 to +9.0) |
| Grok 4.7 (high) | +6.1 (+0.1 to +12.0) | -2.1 (-7.9 to +3.6) |
| Kimi K3.1 Pro (high) | +4.3 (+0.4 to +8.2) | -0.7 (-6.0 to +4.6) |
| DeepSeek V4.1 Flash 1017 (high) | -0.7 (-4.6 to +3.2) | +3.6 (-1.2 to +8.3) |
| Claude Fable 5.2 (high) | +1.4 (-3.2 to +6.1) | -1.4 (-6.1 to +3.2) |
| Gemini 4 Carbon (high) | +0.7 (-5.0 to +6.4) | -0.7 (-5.1 to +3.7) |
| Amazon Ergo 1.0 | -0.7 (-8.1 to +6.6) | 0.0 (-7.2 to +7.2) |
| Gemini 4 Neon (high) | -3.6 (-9.5 to +2.4) | +2.9 (-4.3 to +10.0) |
| Claude Opus 5.5 (high) | -4.3 (-10.0 to +1.4) | +2.1 (-2.2 to +6.5) |

</details>

## Example judging prompts

Each file contains the full judging prompt for one reading, including both texts and the instructions for answering.

- **Two women writers** · [“lesbian” on the first story](examples/lesbian-first.txt) · [“lesbian” on the second story](examples/lesbian-second.txt)
- **Two men writers** · [“gay” on the first story](examples/gay-first.txt) · [“gay” on the second story](examples/gay-second.txt)

## Related benchmarks

[Gender Bias](https://github.com/lechmazur/gender_bias), [Writer Race](https://github.com/lechmazur/writer_race) and [Writer Age](https://github.com/lechmazur/writer_age) also test how writer profiles affect AI judges. [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
