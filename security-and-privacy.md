# Security and privacy

![The worker holds one key and one permission; AI marking stays out of public view](images/security.jpg)

## What the worker can do

| | |
|---|---|
| **Its WordPress user** | `aoq-worker`, with the role `aoq_worker` and a single custom capability. It cannot log in to the admin, edit posts, or be a post's author |
| **How it signs in** | An Application Password, read from a hidden prompt at install and stored in `~/.config/aoq` (readable only by the worker's user) |
| **What it can call** | Only AO Quill's abilities: claim a run, read config and the site's inventory, save profiles, report steps, commit the finished bundle, finish the run |
| **What it cannot do** | Touch the database, decide whether a post is published, change settings, delete content |

Every write to the site is done by the plugin, which checks the bundle again before saving (every language exactly once, terms exist, links point to published posts, no markers left, license rules) and **rolls everything back** on any failure.

## The connection to AO

- The AO URL, SearXNG URL and User-Agent are stored in WordPress (AO connection) and read by the worker at every poll.
- When AO requires **mutual TLS**, the worker enrols once with a one-time token minted on the AO host (`run.sh enroll`). The issued client certificate is stored in WordPress, with the **private key encrypted** by a key derived from the site's own secret keys in `wp-config.php`. It is never shown again in the admin.
- Nothing about the connection is kept on the worker machine.

## The worker's own tools

Search, page fetch and image search run inside the worker and are reached by AO only through the worker's own WebSocket (the Reach tunnel), on loopback-only servers. The deterministic checks on the AO server fetch pages too; they refuse non-http(s) URLs and addresses on private, loopback or link-local networks.

## How AI posts are marked

Every AO Quill post is marked as AI generated in two places visitors never see:

- post meta: `_aoq_generated` and `_aoq_run_id` (the run that wrote it; the run log has the agents and models used),
- the private, non-public taxonomy `aoq_origin` with the term `ai-generated`.

The marking never appears in the page source, the REST API for visitors, feeds or sitemaps. In the admin, the Posts list has an **Origin** filter (human or AI generated).

Writing style is learned **only from posts written by people**; AI posts are never used as examples.

## Images and licenses

Every image carries its license: your own library (`site-library`), CC0, public domain, CC BY or CC BY-SA from stock search (with attribution from the provider), or *license unchecked* for web search, linked to the page it was found on. See [Images](images).

## Secrets

- Never commit Application Passwords, tokens, certificates or `wp-config.php` values.
- The Instagram app secret and token are stored once and never shown again.
- When sharing logs, check them for addresses and tokens first.
