# Translation

![TranslateGemma translates, translates back, and the editor compares](images/translation.jpg)

After the article passes its checks, AO Quill translates it into every other active language of the network, one language at a time, and checks each translation before anything is saved.

## Who translates

**TranslateGemma** (the `client.aoq_translator` agent, `translategemma:12b` on Ollama) does the translating. It is a model made only for translation: it keeps names, places and grammar right and stays in one language.

TranslateGemma translates text and nothing else, so the work is split:

| Part | Done by |
|---|---|
| Title, excerpt, SEO title, SEO description, focus keyword | TranslateGemma, one at a time |
| Image alt texts and captions | TranslateGemma, one at a time |
| The body | TranslateGemma, with every HTML tag, image position and fact marker replaced by a numbered placeholder such as `{3}`, so the markup comes back exactly as it was |
| The slug | The worker: the translated title in plain letters (`istraživanje-blidinje` becomes `istrazivanje-blidinje`). For Arabic and other scripts WordPress builds it from the title |
| Links to other posts | The worker: each link points to the same post in that language, or becomes plain text when that post has no translation yet |

If the `aoq_translator` agent is not installed, or TranslateGemma fails, the writer agent translates the whole post in one call instead.

## How a translation is checked

For each language, in this order:

1. **Back-translation.** TranslateGemma translates the new version back into English. It is still loaded from translating, so the AO server does not have to swap models.
2. **Meaning.** The editor compares the back-translation with the original article and scores how much meaning was kept.
3. **Grammar** and **style** in the target language, by the editor.
4. **Structure** and **originality**, by `aoq_text_checks`.
5. **Writing system.** The worker counts the letters: an Arabic translation must be almost all Arabic letters, a German one Latin letters, and no translation may contain a third script. Models sometimes drift into another language mid-text (one once switched from Arabic to Chinese halfway through); this catches it.

Pass marks are on [Quality checks](quality-checks#the-checks-on-each-translation).

## When a check fails

TranslateGemma **translates the post again**, and the new version is checked. If it returns exactly the same translation, the run stops at once instead of looping. This repeats up to the revision limit.

The writer model no longer revises TranslateGemma's translations: its revisions were often worse than the original translation (made-up words, or Cyrillic letters inside Bosnian). It still revises when TranslateGemma is not available.

## Speed

On a single GPU the AO server can hold two of these models at once. A translation now uses only TranslateGemma and the editor, so they stay loaded and nothing is swapped. A language that passes on the first try takes about **10 minutes** (3 to translate, 6–7 to check).

## Resuming by language

After each finished language (translated, checked, categories chosen) the run saves its progress. If the run stops in the middle of translating, **Resume from Translate** keeps the finished languages and translates only the rest. A language is kept only if it was translated from the same article and the same images; if an earlier step changed the article, it is translated again. See [Test runs and resuming](test-runs-and-resuming).

## Watching it

On the Post generation tab, the **Translate** step has one row per language:

- the language being translated is marked *translating now*,
- a finished language shows **✓ passed**, a failing one the check that holds it back, for example **✗ Meaning 0.70 (needs 0.80)**,
- clicking a language opens its window: the verdict, every status update (translation time, each attempt with its scores), the translated text (right to left for Arabic) and every check with its bar.

![A language window: verdict, status updates, translated text and checks](images/translate-window.jpg)
