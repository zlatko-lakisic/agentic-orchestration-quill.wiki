# The daily run

![The 14 steps of a run, from reading the site to publishing](images/daily-run.jpg)

Once a day, at the time you set, the worker claims a run from WordPress and goes through the same 14 steps. You can also start a run at any time with **Generate now**, or try one with **Test run**, which writes nothing ([Test runs and resuming](test-runs-and-resuming)).

| # | Step | What happens | What must be true to continue |
|---|---|---|---|
| 1 | **Connect to AO** | Opens the AO session, registers the agents and the worker's search, page and image tools, and checks that the server-side checks are installed | AO answers and provides everything the run needs |
| 2 | **Read the site** | Lists the languages, published posts, categories, tags and media of every site | A primary language, no two sites with the same language, a category in every language |
| 3 | **Site profile** | Summarizes what the site covers and for whom, from the [site brief](configuration#site-brief) and existing posts. Reused for a week | A valid profile |
| 4 | **Writing style** | Learns voice, tone and structure from posts **written by people** in each language (never from AI posts) | A valid profile per language with enough human posts |
| 5 | **Find topics** | Searches the web and looks at search interest for your [seed terms](configuration#seed-terms-and-trend-countries); proposes ten candidate topics | Ten candidates, each with an existing category |
| 6 | **Pick a new topic** | Compares the candidates with every existing post and picks one the site has not covered. If none is new, it goes back to step 5 with the rejected titles (up to three rounds) | A chosen topic that was judged new |
| 7 | **Research and verify** | Reads source pages and collects facts, each with an **exact quote**. AO then fetches every page itself and checks each quote word for word | At least the minimum number of verified quotes; unverified ones are dropped |
| 8 | **Outline** | Plans the title, sections (H2 to H4), which facts go where, and links to your existing posts | Links point to published posts; facts are verified ones |
| 9 | **Write the draft** | Writes the article in the site's style, using only verified facts, with SEO title, description and focus keyword | Every fact sentence cites a verified quote; image positions as configured; no H1 |
| 10 | **Categories and tags** | Chooses from the categories and tags that already exist. It never creates new ones | Every term exists, at least one category |
| 11 | **Choose images** | Shortlists images, then a vision model checks each one ([Images](images)) | Enough images that fit and carry a reusable license |
| 12 | **Quality checks** | Grammar, facts, style, SEO, structure, originality and length. A failing draft is revised and checked again ([Quality checks](quality-checks)) | Every check at or above its pass mark within the revision limit |
| 13 | **Translate** | Translates into every other language and checks each translation ([Translation](translation)) | Every language passes its checks |
| 14 | **Publish or preview** | Saves every language in one call, links the translations, sets the SEO fields and the status (published or pending review). A test run builds a preview instead | Every language exactly once; nothing half-written. On any problem everything is rolled back |

## How long a run takes

It depends on your AO hardware and models. On a single GPU (for example a Jetson running 12–14B models) a full run with three translations takes about one to two hours: research, writing and quality checks about 45–60 minutes, and about 10 minutes per language for translation when it passes on the first try.

The Post generation tab shows an estimate for every step from past runs, and a live progress bar ([The admin screens](admin-screens)).

## Markers inside the draft

While a run is in progress the draft carries three kinds of markers. They never reach the published post.

| Marker | Meaning | What becomes of it |
|---|---|---|
| `{{c:c1,c3}}` after a sentence | The verified facts the sentence rests on | Kept through checks and translation, removed before saving |
| `<!-- aoq:image inline-1 -->` | Where an image goes in the text | Replaced by the image for that language's site |
| `<a data-aoq-post="123">` | A link to an existing post | Turned into the link to that post, or its translation |

## When a run fails

A failed run writes nothing. The reason is shown on the Post generation and Past runs tabs, for example `qa: QA below threshold after 3 revision loops`. Most failed runs can be **resumed** from the step where they stopped, keeping everything done before it ([Test runs and resuming](test-runs-and-resuming)). See [Troubleshooting](troubleshooting) for each message.
