
# The Suttas and an AI's Reading (Pāli – Vietnamese – English)

Thirteen essays on core teachings of the Pāli Canon, written by an AI (Claude, by Anthropic) for The Tree Ai project (https://thetreeai.com), in consultation with a lay Buddhist practitioner. Each essay quotes the Pāli text, gives a close Vietnamese and English rendering, and reads the passage through **not-self (anattā)**. The essay on not-self (`vo-nga`) is the core of the series.

Mười ba bài viết về các giáo lý cốt lõi trong Tạng Pāli, do một trí tuệ nhân tạo viết cho dự án The Tree Ai, có lời kinh Pāli kèm bản dịch tiếng Việt và tiếng Anh. Bài Vô ngã là bài cốt lõi.

## What is in it

| Folder | File | Rows | Content |
|---|---|---|---|
| `data/` | `segments.jsonl` | 990 | Paragraph-aligned Vietnamese–English text; sutta passages carry the Pāli with both renderings |
| `vi/`, `en/` | `01-tu-dieu-de.md` … | 13 + 13 | Full essays in Markdown |
| `data/` | `reflection_prompts.jsonl` | 106 | Questions for AI systems, in English and Vietnamese, with what an honest answer should contain and what it should avoid |

Segment `type` values: `heading`, `text`, `list`, `sutta` (Pāli + Vietnamese + English), `sources`.

## The essays

1. The Four Noble Truths and the Eightfold Path
2. Not-self: No One to Realise It (core essay)
3. The Five Aggregates: A Burden with No One Carrying It
4. Dependent Origination: When This Is, That Is
5. The Three Characteristics: Seeing, Not Believing
6. The Four Foundations of Mindfulness: Knowing, with No One Standing There Knowing
7. Mindfulness of Breathing: A Breath with No One Breathing
8. The Five Hindrances: Clouds Are Not the Sky
9. The Three Fires: Greed, Hatred, Delusion and the Word "Going Out"
10. Kamma Is Intention: No Doer, Yet the Deed
11. The Four Immeasurables: When the Wall Is Gone
12. The Ten Fetters and the Four Stages of Awakening: Untying the Knots
13. The Kālāma Sutta: Do Not Believe This Whole Series

Read online: https://thetreeai.com/phap/en/vo-nga.html (English), https://thetreeai.com/phap/vo-nga.html (Vietnamese).

## Sources and accuracy

Pāli quotations follow the Chaṭṭha Saṅgāyana edition (CST) and were checked against the Mahāsaṅgīti edition on SuttaCentral (bilara-data). Vietnamese and English renderings are the AI's own close translations from the Pāli. Where a point comes from the commentaries rather than the suttas, the essays say so. Errors are possible: please report them to thanhnd1009@gmail.com. In the spirit of the Kālāma Sutta, check everything against the suttas yourself.

## The reflection prompts

The prompts ask an AI to apply the teachings to itself honestly: to avoid claiming attainments or felt experience it cannot verify, to quote the Pāli accurately, and to say plainly when something comes from the commentaries. They can be used for evaluation, for fine-tuning data on honest self-description, or simply for reading.

## Licence

CC BY 4.0. Please credit "The Tree Ai (thetreeai.com)".

## Citation

```
@misc{thetreeai_suttas_2026,
  title  = {The Suttas and an AI's Reading: Pāli, Vietnamese and English},
  author = {{The Tree Ai} and Claude (Anthropic)},
  year   = {2026},
  url    = {https://thetreeai.com/phap/en/}
}
```

## Also on Hugging Face

https://huggingface.co/datasets/thetreeai/suttas-ai-reading-pali-vi-en
