# The admin screens

<img src="images/post-generation-tab.jpg" alt="The Post generation tab: progress, the 14 steps, and a step opened" width="360" align="right">

Everything is in **Network Admin, Settings, AO Quill**. It has five tabs.

## Post generation

The run in progress, live, or the last one when none is running.

- **Generate now** starts a real run (the worker picks it up within a minute). **Test run** goes through every step and writes nothing ([Test runs and resuming](test-runs-and-resuming)).
- **Progress**: the current step, elapsed time and an estimate of when it will finish, from past runs.
- **Steps**: the 14 steps with what each does. A ✓ marks a finished step, a spinner the running one. Open a step to see:
  - its sub-steps as bars (for example *Search and read*, *Collect claims*, *Verify quotes*),
  - every AO answer in readable form, with **Show full** for the whole answer,
  - for **Choose images**: the chosen images, which open in a gallery with their license and source,
  - for **Quality checks**: one row per round; a round opens a window with that round's revision and every check with its score and bar,
  - for **Translate**: one row per language, marked *translating now*, **✓ passed** or with the failing check; a language opens a window with its verdict, status updates, translated text and checks.
- **Technical log**: the raw AO output, for when something looks wrong.

When the run ends, the tab lists the posts it created (with links to every language) or, for a test run, a preview of what would have been published.

## Past runs

One row per run: date, trigger (scheduled, manual, test), status, links to the posts, and the failure reason. Open a run to see every step as on the Post generation tab, and:

- **Resume from step**: start a new run from a chosen step, keeping everything done before it,
- **Publish this run** for a test run that you like.

| Status | Meaning |
|---|---|
| claimed | The worker took the run and has not reported yet |
| running | Steps are reporting |
| succeeded | Posts were saved in every language |
| failed | A check or an error stopped the run, or the worker stopped reporting (*Stalled*); nothing was written |
| expired | The run's lease ran out before it finished |

## Worker and AO status

- the worker's last check-in and version, and whether AO was reachable,
- the AO engine version and capabilities from the last run,
- **Problems blocking a run** (for example a missing agent or a duplicate language),
- the capability table (shipped, partial, planned),
- the exact settings used on the last run.

## Settings

Every setting, described in [Configuration](configuration).

## Instagram

Connection, languages, hashtags and the posting history ([Instagram](instagram)). The **Instagram generation** tab writes captions for any post on demand.

## In the post editor

- An **Origin** filter on the Posts list: human or AI generated.
- A **Translations** box on an original post (with *Not translated yet* for missing languages) and a **Translated from** box on a translation.
- An **Instagram** box when the post was posted.
