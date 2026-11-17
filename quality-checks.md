# Quality checks

![A score bar with the pass mark: green when the score is at or above the line](images/quality-gauge.jpg)

Every article, and every translation of it, goes through a set of checks. Each check gives a **score from 0 to 1** (1 is perfect) and has its own **pass mark**. A draft passes only when **every** check reaches its pass mark.

## The checks on the article

| Check | Who checks | What it measures | Default pass mark |
|---|---|---|---|
| **Grammar** | Editor model | Spelling, grammar and punctuation | 0.80 |
| **Facts** | Editor model, with the verified quotes | Every factual sentence is supported by a verified quote | 0.90 |
| **Style** | Editor model, with the style profile | Voice, tone and structure match the site's human posts | 0.70 |
| **SEO** | Editor model | Title, description, focus keyword, headings and readability | 0.70 |
| **Structure** | `aoq_text_checks` (no model) | Heading order (H2, then H3, then H4), no H1, title up to 70 characters, SEO title up to 60, meta description 120–160 | 0.80 |
| **Originality** | `aoq_text_checks` (no model) | How many of the article's 5-word sequences also appear in a source page or an existing post | at most 15% overlap |
| **Length** | The worker | At least the minimum word count | 300 words |

The editor model must come from a different model family than the writer, so no model grades its own writing.

## The checks on each translation

| Check | What it measures | Default pass mark |
|---|---|---|
| **Grammar** | Spelling and grammar in the target language | 0.80 |
| **Meaning** | The translation is translated back into English and compared with the original: anything added, dropped or changed lowers the score | 0.80 |
| **Style** | Voice and tone of that language's site | 0.70 |
| **Structure** | Headings, paragraphs and image positions match the article | 0.70 |
| **Originality** | Not copied from the sources | at most 15% overlap |

On top of these, every translation must be written in its own alphabet (no Chinese inside Arabic, no Cyrillic inside German); see [Translation](translation).

## Revisions

When a check fails, the run does not give up at once:

1. **The article:** an editor turns the failed checks into a numbered plan of concrete edits, and the writer applies the plan and changes nothing else. Things that can be counted are fixed by the worker itself: a draft that is too short gets one or two new sections; a title or meta description that is too long is replaced by the first proposal that fits, counted by code.
2. **A translation:** TranslateGemma translates it again, and the new version is checked ([Translation](translation#when-a-check-fails)).
3. All checks run again on the new version.

This repeats up to the **revision limit** (3 by default). If a check still fails after that, the run stops and nothing is saved.

## Reading the scores

On the Post generation tab, open **Quality checks** or click a language under **Translate**. Every check shows:

- a green **PASS** or red **FAIL** label,
- a bar from 0 to 1 with a black line at the pass mark and ▼ at the score: the check passes when ▼ is on the line or to its right,
- the numbers, for example `0.80 / needs 0.85`,
- the editor's full answer when you expand it.

A line at the top names what holds a draft or language back, for example *Not passing yet, being revised: Meaning 0.70 (needs 0.80). Attempt 1 of 4.*

## Changing the pass marks

Network Admin, Settings, AO Quill, Settings, **Quality checks**. Raise a mark for stricter posts and more revisions; lower it for fewer revisions and faster runs. Before lowering one, look at what the failing check says in the run details: a stronger model often helps more than a lower mark.
