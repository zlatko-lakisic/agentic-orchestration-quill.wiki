# Language sites

![The main site copied into a new language: settings, pages, tours, menus, posts](images/language-site.jpg)

The daily run translates **new** posts. To turn an empty site of the network into a full copy of the main site in another language (everything that is already there), use the `language-site` command.

## What it copies

| Area | Translated |
|---|---|
| Site settings: title, tagline, front page, posts page, permalinks, date format | title, tagline |
| Theme settings (Customizer): home sections, colours, header, banner, footer, social links, contact details | every text field |
| Media used by the settings, pages, tours and testimonials | alt text, titles |
| Tour taxonomies (destinations, activities, trip types, difficulty, tags) | names |
| Tours (WP Travel Engine), with itineraries, facts, galleries and price packages | all text |
| Pages, with their templates, forms and shortcodes | title, content |
| Testimonials, menus, widgets | text, titles |
| Plugin and theme interface words | as a language file |
| SEO titles and descriptions | yes |
| Blog posts (optional, `--posts N`) | title, content, excerpt, SEO, categories |

Not copied: users (shared by the network), orders and enquiries, and anything that is the site's own (its logo, its WhatsApp number).

Every page, tour, category and post is **linked to its original**, so the language switcher and `hreflang` point to the same page in every language. In the editor, a **Translations** box on the original lists its translations, and a **Translated from** box on a translation links back.

## Running it

On the WordPress server, as the worker's user:

```bash
~/.local/share/ao-quill-worker/run.sh language-site --url https://example.com/de/ --locale de_DE
```

It shows what the target holds, asks once before changing anything, backs up the target site's tables, and prints its progress. It can be stopped and run again at any time: what was copied is updated, and translations come from a cache, so only new or changed English texts go to AO.

| Option | What it does |
|---|---|
| `--posts N` | Also translate the N newest blog posts that have **no translation on the target yet** |
| `--until 2026-11-15T08:00:00-05:00` | Start no new text after this time; what is done is copied, and the command ends with exit code 5 |
| `--step check\|backup\|language\|export\|translate\|apply\|words\|link\|verify` | Run one step only |
| `--yes` | Do not ask before changing the site |
| `--force` | Continue when the target has many pages of its own |
| `--writer` | Translate with the writer agent instead of TranslateGemma |

Blog posts are translated **one whole post at a time and published as soon as each is done**, with its categories (missing ones are created with translated names) and its language link. If a run stops, every finished post is already live.

## Translating every blog post at night

A big blog takes days on a single GPU (about 5 minutes per post). `translate-nightly.sh` runs the language sites in a nightly window and continues each night where the last one stopped.

![The nightly window: translate, pause for the daily post, translate again, stop at the end](images/nightly-window.jpg)

Settings in `~/.config/aoq/nightly.env`:

```bash
SITES="https://example.com/de/=de_DE https://example.com/ar/=ar"   # done in this order
WINDOW_TZ="America/New_York"   # the window starts at 00:xx in this timezone
WINDOW_END="08:00"             # and ends at this time
PAUSE_UTC="07:00"              # the daily post's schedule time (UTC): translation pauses for it
POSTS=100000                   # posts per language per night (default: as many as fit)
```

Cron (both lines; the script only runs when it is 00:xx in `WINDOW_TZ`, so summer time works):

```
0 4,5 * * * ~/.local/share/ao-quill-worker/translate-nightly.sh >> ~/.local/share/ao-quill-worker/translate-nightly.log 2>&1
```

What a night looks like:

1. Translate the sites in order until 5 minutes before the daily post.
2. Pause, let the daily post start, and wait for it.
3. Translate again until the end of the window.
4. Keep a week of backups.

If AO stops answering, the worker waits, reconnects and tries the same text again (for about 18 minutes in all). A post AO cannot be reached for is skipped and picked up the next night; two in a row end that site's part of the night.

Run it now, outside the window: `~/.local/share/ao-quill-worker/translate-nightly.sh --now`.

## Good to know

- The site's language must be installed: the command installs WordPress, theme and plugin language packs where they exist.
- Right-to-left languages (Arabic) need nothing special; the theme handles direction.
- Translations are cached in `~/.local/share/ao-quill-worker/language-sites/`. Delete a site's file to translate everything again.
