# How it works

![The three parts: WordPress, the worker and the AO engine](images/architecture.jpg)

AO Quill has three parts. Each does one job and nothing else.

| Part | Where it runs | What it does |
|---|---|---|
| **The WordPress plugin** | Your WordPress network | Settings, schedule, the run log, and **every write to the site**: posts, images, categories, SEO fields, translation links. It decides whether a post is published or waits for review. |
| **The worker** | Any Linux machine that reaches WordPress and AO (often the WordPress server) | A small Python program. It asks WordPress whether a run is due, walks through the steps in a fixed order, sends each step to AO, checks every answer, and hands the finished article back to WordPress. It keeps no state of its own and needs no GPU. |
| **The AO engine** | Your AO server (for example a Jetson with Ollama) | All model work: writing, research with tools, image judging, quality scoring, translation, and two deterministic checks (quote verification and text checks). |

## How they talk

```
WordPress plugin  <── HTTPS, Application Password ──  worker  ── WebSocket + REST (optional mTLS) ──>  AO engine
   abilities only                                                 one call per step, JSON schemas
```

- **Worker to WordPress:** only through WordPress *abilities* (REST endpoints the plugin registers), signed in as a dedicated `aoq-worker` user that holds a single custom capability. The worker never touches the database.
- **Worker to AO:** through AO Reach. Each step is one call to an AO agent with a JSON schema for the answer. Steps that need tools (search, reading pages) or images take two calls: the agent's findings in prose, then a structurer that turns them into JSON.
- **AO to the worker:** the worker serves three tools to AO through the Reach tunnel: **web search** (SearXNG), **page fetch** and **licensed image search**. AO's agents decide when to call them.

## The agents

The worker registers its own agents on AO as a *session overlay* (files in `overlays/agent_providers/`). You choose which model each one uses.

| Agent | Role | Typical model |
|---|---|---|
| `client.aoq_analyst` | Site profile, topics, novelty, research, outline, review plans | A general instruct model |
| `client.aoq_writer` | Draft, revisions, Instagram captions | A strong writing model |
| `client.aoq_editor` | Quality checks: grammar, facts, style, SEO, translation checks | A different model family from the writer |
| `client.aoq_structurer` | Turns prose answers into JSON | A small, reliable JSON model |
| `client.aoq_vision` | Judges images | A vision model |
| `client.aoq_translator` | Translates and back-translates | TranslateGemma |
| `aoq_quote_verifier` | Checks every quote against the fetched page | Deterministic (no model) |
| `aoq_text_checks` | Heading order, lengths, originality | Deterministic (no model) |

The editor must use a different model family from the writer, so a model never grades its own work. The plugin checks this when you save the settings.

## One site per language

The network is a **subdirectory multisite with one site per language**, for example:

| Site | Language |
|---|---|
| `example.com/` | English (the main site, the primary language) |
| `example.com/de/` | German |
| `example.com/ar/` | Arabic |

There is no multilingual plugin. Each site's language comes from its own language setting. AO Quill writes one post per site and links them in a network table, so the language switcher and `hreflang` tags point each post to its translations.

## The rules it lives by

- **Fixed steps, no free planning.** Every run follows the same 14 steps ([The daily run](the-daily-run)).
- **Gates in code.** Every step has checks written in code: an answer that breaks them is retried, repaired or stops the run. Nothing relies on a model following instructions.
- **All or nothing.** The article and every translation are saved in one call. If anything fails, nothing is written.
- **Facts need quotes.** A sentence that states a fact must point to a verified quote, or it is removed.
- **Visitors never see the AI marking.** Posts are marked in post meta and a private taxonomy that never appears on the site, in feeds or in sitemaps.
