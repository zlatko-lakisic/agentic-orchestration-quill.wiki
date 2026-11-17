# Installation

![Install in order: AO server, then the WordPress plugin, then the worker](images/installation.jpg)

Install in this order: **AO server, WordPress plugin, worker**. Each part checks the one before it.

## What you need

| | |
|---|---|
| **WordPress** | 6.9 or later (it has the Abilities API), PHP 8.1 or later, a **subdirectory multisite with one site per language** |
| **AO engine** | With AO Reach, session overlays and the MCP tunnel enabled, and models for writing, checking, vision and translation |
| **Worker machine** | Linux with Python 3.11 or later (`python3-venv` on Ubuntu), outbound HTTPS to WordPress, AO, SearXNG and the pages it researches. It can be the WordPress server |
| **SearXNG** | With the JSON format enabled (`search.formats: [html, json]`) |

## 1. The AO server

On the AO engine host (full details in `ao-server/INSTALL.md` in the repository):

1. Enable session overlays and the MCP tunnel:

   | Setting | Value |
   |---|---|
   | `AGENTIC_SERVE_SESSION_OVERLAY` | `1` |
   | `AGENTIC_SERVE_MCP_TUNNEL` | `1` |

2. Install the deterministic checks into the engine's Python environment and copy their two agent files into the agent catalog:

   ```bash
   pip install ./ao-server/checks
   cp ao-server/agent_providers/aoq_quote_verifier.yaml ao-server/agent_providers/aoq_text_checks.yaml <engine>/config/agent_providers/
   ```

3. Pull the models your agents will use, for example on Ollama:

   ```bash
   ollama pull qwen2.5:14b-instruct      # writer, analyst
   ollama pull phi4                      # editor (a different family from the writer)
   ollama pull translategemma:12b        # translator
   ollama pull qwen2.5vl                 # vision
   ```

## 2. The WordPress plugin

1. Copy `wordpress-plugin/ao-quill` to `wp-content/plugins/ao-quill` (or install the release zip).
2. **Network activate** it (Network Admin, Plugins). This creates the network tables, the `aoq_worker` role and the `aoq-worker` user.
3. Open **Network Admin, Settings, AO Quill** and fill in at least:
   - the [site brief](configuration#site-brief),
   - the schedule time and timezone,
   - the publishing mode (pending review by default),
   - the post author,
   - **AO connection**: the AO engine URL, the SearXNG URL and a User-Agent with a contact address.
4. Check the **Languages** table: every site needs its own language. If two sites share one, set the right site language (install the language pack first) or exclude one.

## 3. The worker

The worker ships inside the plugin, in `wp-content/plugins/ao-quill/worker/`. Install it as a normal user on the worker machine:

```bash
# An Application Password for the worker user
wp --path=/path/to/wordpress user application-password create aoq-worker "ao-quill worker" --porcelain

# Install (asks for the Application Password in a hidden prompt)
bash /path/to/wordpress/wp-content/plugins/ao-quill/worker/install.sh --wp-url https://example.com

# Only if AO requires client certificates: enrol once with a one-time token from the AO host
~/.local/share/ao-quill-worker/run.sh enroll --ca-file /path/to/ao-ca.pem

# Check WordPress, AO and search
~/.local/share/ao-quill-worker/run.sh check

# Poll every minute
bash /path/to/wordpress/wp-content/plugins/ao-quill/worker/install.sh --cron
```

The worker lives in `~/.local/share/ao-quill-worker` (code, virtual environment, logs) and `~/.config/aoq` (settings, readable only by that user). Nothing is written inside the web root. Run the installer again after every plugin update to upgrade the worker.

`check` prints something like:

```json
{"ao": {"reachable": true, "error": null}, "wordpress": "ok", "search": {"configured": true, "ok": true, "error": null}, "languages": ["en", "de", "ar"]}
```

## 4. A test run before the schedule

On the **Post generation** tab press **Test run**. It goes through every step against your real site and AO, writes nothing, and ends with a preview of every language. Read it, then turn on the schedule. See [Test runs and resuming](test-runs-and-resuming).

## Other ways to run the worker

The repository's `deploy/` folder has a container image, a Kubernetes CronJob and a systemd timer. Each start polls WordPress once and exits within seconds when nothing is due.

## Upgrading

1. Update the plugin files (or install the new zip) on the network.
2. Run `install.sh --cron` again as the worker user. It keeps your settings and the cron job.
3. Avoid upgrading while a run is in progress: the Post generation tab shows whether one is.
