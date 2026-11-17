# FAQ

**Does AO Quill send my content to OpenAI, Google or another cloud AI?**
No. Every model call goes to your own AO engine. The worker reaches the web only to search (through your SearXNG), read source pages and find stock images.

**Will it edit or delete posts my people wrote?**
No. It only creates posts. It reads human posts to learn the site's style and to avoid repeating subjects.

**Can visitors tell a post was written by AI?**
The marking is private: post meta and a non-public taxonomy, never in the page, feeds, the public REST API or sitemaps. Whether you tell your readers is your choice.

**How does it avoid making things up?**
Every factual sentence must point to a quote that AO fetched and found word for word on the source page. Sentences without one are removed, and the facts check fails a draft that states unsupported facts.

**How does it avoid writing about the same thing twice?**
The *Pick a new topic* step compares every candidate with every existing post in the site's language. When none is new, it searches again, up to three rounds.

**Why does a run take an hour or more?**
Each step is a model call on your own hardware. On one GPU, swapping between large models costs as much as the calls themselves. Fewer, smaller models that fit in memory together make runs faster; translation now uses only two ([Translation](translation#speed)).

**Can I publish at once instead of reviewing?**
Yes: Settings, Schedule and publishing, *Publish*. The default is *Pending review*.

**Can I run more than one post a day?**
The schedule makes one. **Generate now** starts another at any time, after any run in progress.

**What happens when AO is down?**
The run fails at *Connect to AO* and writes nothing. Resume it later, or press Generate now. The language-site command waits and reconnects by itself.

**Can I add a language later?**
Yes. Add a site with its language to the network; new posts are translated into it from the next run. To copy everything already on the main site into it, use the [language-site command](language-sites).

**Can I correct a translation?**
Edit the post on that language's site like any other post. AO Quill never edits a post after saving it.

**Where are the settings the worker uses?**
In WordPress. The worker machine keeps only the WordPress URL and the Application Password (`~/.config/aoq`).

**Does it work without a multisite?**
Not yet. The translation adapter is built so WPML, Polylang or TranslatePress could be added; only the multisite adapter exists.
