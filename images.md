# Images

![Candidate images pass through a vision check: fit, no text, no logos, no watermarks, no faces](images/image-check.jpg)

Every article gets a **featured image** and, by default, **one image in the text** (Settings, Images, *In-body images*). AO Quill does not generate images; it finds them.

## Where images come from

Sources are tried in the order you set, until enough images pass the checks.

| Source | What it is | License |
|---|---|---|
| **Media library** (on by default) | Images already in your site's media library | Your own, recorded as `site-library` |
| **Stock image search** | Openverse and Wikimedia Commons, served by the worker | Only CC0, public domain, CC BY and CC BY-SA. The license and the attribution come from the provider, never from a model |
| **Web image search** | Any image found through SearXNG | **Not checked.** Each image is linked to the page it was found on and marked *license unchecked*. Use only if you accept that |

## How an image is chosen

1. **What to show.** The analyst lists the subjects the article needs pictures of.
2. **Shortlist.** Up to 40 candidates (*Media candidate limit*) from the enabled sources.
3. **Vision check.** The vision model looks at each image and answers: is it relevant, does it show text, a logo, a watermark, or a recognizable person? Any yes except *relevant* rejects it.
4. **Relevance score.** Each remaining image gets a score from 0 to 10. The featured image needs at least 8 (*Featured minimum score*), an in-body image at least 6 (*Image minimum score*).
5. **Alt text and caption** are written for each chosen image, and translated with the article.

If no image reaches the mark, the step falls back to the best-scoring one, or to the **fallback image** you set, instead of failing the run.

## On each language site

Each site in a multisite has its own media library. When the post is saved, each chosen image is copied into every language site's library, with the translated alt text and caption and its license recorded in post meta (`_aoq_license_code`, attribution, source page). Copied images carry `_aoq_run_id`, so you can find everything a run added.

## Tips

- A well-captioned media library is the best source: images of your own places, without text or people.
- Turn on stock image search when your library is small. Wikimedia asks for a contact in the worker's User-Agent; set it under AO connection.
- Look at the chosen images in the run's **Choose images** step: every candidate, its score and why any were rejected.
