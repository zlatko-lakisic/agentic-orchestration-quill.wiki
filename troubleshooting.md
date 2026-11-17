# Troubleshooting

![Read the failure reason, find it below, fix, then resume](images/troubleshooting.jpg)

A failed run writes nothing. Its reason is on the Post generation tab and in Past runs; it starts with the step that failed. Most failed runs can be **resumed** after the fix ([Test runs and resuming](test-runs-and-resuming)).

## Failure reasons

| Reason starts with | What it means | What to do |
|---|---|---|
| `Configuration problems` | A setting blocks every run | Fix what **Worker and AO status, Problems blocking a run** lists |
| `connect: AO catalog unreachable` | The worker cannot reach AO | Check the AO URL and that AO is up; `run.sh check` |
| `connect: AO does not provide` | An overlay setting, the MCP tunnel or a deterministic check is missing on AO | Install what is named ([Installation](installation#1-the-ao-server)) |
| `inventory` | Two sites share a language, or a language has no category | Fix the site language, or exclude the site |
| `wordpress: get-inventory: ... ability_invalid_output` | A value on the site is larger than WordPress allows | Update the plugin: long titles, alt texts and captions are shortened since this was found |
| `novelty: No topic candidate was judged new` | Three rounds of topics were all too close to existing posts | Widen the seed terms or the site brief's topics |
| `verify_quotes: Only N claims` | The source pages did not contain the quoted text | Usually passing; resume from *Find topics*. Lower *Minimum verified facts* only if it keeps happening |
| `qa: QA below threshold after N revision loops` | A check still failed after the last revision | Look at the failing check in the last round; a stronger model helps more than a lower pass mark |
| `images: Only N images passed` | Too few fitting images without text, logos, watermarks or people | Add images to the media library, enable stock search, or set a fallback image |
| `translate: [ar] The translation is not all in ar` | Three translations slipped into another alphabet | Use TranslateGemma for translation (the `aoq_translator` agent) |
| `translation_qa: [de] QA below threshold` | A language failed its checks after translating again | Open the language in the Translate step to see which check; resume from Translate |
| `translation_qa: ... gave the same translation again` | TranslateGemma's second translation was identical | Resume from Translate later, or lower the failing pass mark |
| `wordpress: commit-post` | WordPress refused or rolled back the save | The message says why (for example a category deleted during the run); fix and resume from *Publish or preview* |
| `Stalled: the run reported nothing for N minutes` | The worker died or lost AO | Check the worker log; resume |

## The worker

```bash
~/.local/share/ao-quill-worker/run.sh check             # WordPress, AO and search
tail -f ~/.local/share/ao-quill-worker/worker.log         # every poll and run
crontab -l | grep ao-quill                                # the every-minute poll
```

A poll with nothing due logs `no run due` and `{"status": "idle"}`. A run logs every step (`step 7/14 research`) and ends with its status and reason.

## AO

| Symptom | Likely cause |
|---|---|
| Steps take much longer than the estimates | The AO server swaps models between calls (each 13–14 GB model takes time to load). Keep the models a run uses to two that fit in memory at once |
| `Session bridge is not active` | AO's connection dropped. The language-site command reconnects by itself; a daily run fails and can be resumed |
| A model answers in the wrong language | Check the agent's model; translation should run on TranslateGemma |

## The language-site command

| Symptom | What to do |
|---|---|
| A blank page on the new site | The site's theme settings were saved under another theme. Run `--step apply` again: it switches the site to the main site's theme first |
| A translated text needs a correction | Correct it in the site's cache file (`~/.local/share/ao-quill-worker/language-sites/`) and run `--step apply`. A correction made only on the site is overwritten the next time the command copies that text |
| A run was stopped | Run the same command again: done work is kept and cached translations are reused |

## Getting help

When asking for help, include the run ID (Past runs), the failure reason, and the step's details from the Post generation tab. Never paste Application Passwords, tokens or keys.
