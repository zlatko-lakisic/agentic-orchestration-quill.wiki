# Test runs and resuming

![A run saves a checkpoint after every step; a new run can resume from any of them](images/resume.jpg)

## Test runs

**Test run** on the Post generation tab goes through every step against your real site and real AO, and **writes nothing to the site**. It ends with a preview of every language: the article with its images, the scores of every check, the sources, and the verified quote behind every factual sentence.

Use it:

- before turning on the schedule,
- after changing the site brief, the agents or the pass marks,
- to see what a new model does.

A test run you like can be published as it is with **Publish this run** on its Past runs page. Nothing is written again by AO; the saved result is used.

From the command line, `run.sh run --dry-run --out ~/aoq-dry-run` does the same and leaves `run.json`, `bundle.json` and a `preview-<language>.html` per language in a folder.

## Checkpoints

After every step a run saves a **checkpoint** in WordPress: everything the step produced (topic, sources, verified facts, outline, draft, images, translations, scores). The Translate step also saves one after **each finished language**.

## Resuming

A run that failed, or that you stopped, can be continued. On its Past runs page choose **Resume from step** and a step:

- everything **before** that step is taken from the checkpoint, as it was,
- the steps **from** that step on run again,
- *Read the site*, *Site profile* and *Writing style* always run again (they are quick and read the live site).

The list offers every step up to the one where the run stopped, marked *(where it stopped)*. The new run is linked to the one it resumes (*Resumed from*), and can itself be resumed.

Resuming from **Translate** keeps the languages that were already finished, as long as the article and its images are the same: only the remaining languages are translated. The Translate view shows a kept language as *Kept: translated and passed its checks in the run this one resumes*.

### When to resume, and from where

| The run stopped at | Resume from | Why |
|---|---|---|
| Translate (a language failed, AO was down) | Translate | Keeps the article and the finished languages |
| Quality checks | Quality checks, or Write the draft for a fresh draft | Keeps the research |
| Choose images | Choose images | After adding images to the media library |
| Research and verify | Find topics | A topic whose sources do not hold up is better dropped |
| Publish or preview | Publish or preview | After fixing what the plugin refused (the message says what) |

## Stopping a run

There is no stop button. A run that has to stop (for example to deploy a new worker) is stopped on the worker machine:

```bash
pkill -TERM -f "venv/bin/[a]oq-worker run"
```

WordPress marks a run that stops reporting as **failed** (*Stalled: the run reported nothing for N minutes*) once the step timeout plus 10 minutes has passed, or you can mark it failed at once with WP-CLI. Then resume it.

Use the `[a]` in the pattern: without it, `pkill` also matches the shell running the command.
