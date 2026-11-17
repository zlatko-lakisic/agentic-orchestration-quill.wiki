# Configuration

![The settings that steer every run: brief, seed terms, schedule, agents, pass marks, images](images/configuration.jpg)

All settings live in **Network Admin, Settings, AO Quill, Settings**. A run reads them once, when it starts; a change applies from the next run.

## Site brief

What the site is about, who reads it, which topics to favour and which to avoid. Every step that plans or writes reads it, so it is the most important setting. Write it as you would brief a new writer.

A good brief has four parts:

1. **Who you are and who reads you.** One or two sentences.
2. **Topics.** The places, themes and kinds of articles you want, with real names.
3. **Voice.** How the site sounds, and how to handle sensitive subjects.
4. **Rules.** What to point readers to (your services, by name), and what never to do.

Example for a tour company:

```
Example Tours is the blog of a family-run local guiding company in Riverton. It writes for visitors planning a trip to Riverton and the valley, and for travellers already in town looking for something to do, eat or understand.

Topics: the old town and its sights (the stone bridge, the market street, the castle); the town's history from medieval times to today; the river and boat trips; day trips in the valley (the waterfalls, the hill villages, the monastery); local food and wine; festivals and holidays; practical tips (getting there, when to go, money, respectful visits to religious sites).

Voice: a friendly local guide born in Riverton. Warm, practical and specific, with real places, names, seasons and travel times. Explain history clearly and respectfully, without taking political sides.

Where it fits naturally, point readers to the company's guided tours: Old Town Walk, Valley Day Trip and River Boat Tour. Do not invent prices, schedules or opening hours. Avoid generic travel clichés, current politics, and topics with no link to the region.
```

Name only services that exist on the site: the writer will mention what the brief names.

## Seed terms and trend countries

Under **Search interest**. AO Quill looks at what people search for right now, with no account needed:

- **Seed terms** (up to 30, comma separated): the places and themes the site writes about. Google search suggestions are gathered for each one, and trending searches are kept only when they mention one. Write them as people type them, usually without accents (`Pocitelj`, not `Počitelj`).
- **Trend countries** (up to 10, two-letter codes): Google Trends' trending searches in these countries. The **first is the site's own country**; in the others only searches that touch a seed term count. Pick the countries your visitors come from.

Example: `Riverton, Riverton old town, stone bridge, Riverton boat tour, valley waterfalls, hill villages, local food, valley wine, Riverton day trips` with countries `XX, DE, AT, GB, US`.

## Schedule and publishing

| Setting | Default | Notes |
|---|---|---|
| Run time and timezone | 07:00 UTC | One scheduled run a day. **Generate now** starts one any time |
| Publishing mode | Pending review | *Pending review* saves every language for an editor; *Publish* publishes at once |
| Post author | — | A real user. The worker user cannot be the author |

## Languages

The table lists every site of the network with its language. The main site is the primary language. Tick **Exclude** for a site that should not get translations. Two sites with the same language block runs until one is excluded or fixed.

## Agents and models

Which AO agent does each job ([How it works](how-it-works#the-agents)). The choices are checked against the AO catalog the worker reports, so the worker must have polled once. The editor must be a different model family from the writer.

## Quality checks

The pass marks and limits ([Quality checks](quality-checks)):

| Setting | Default |
|---|---|
| Grammar, Facts, Style, SEO, Structure | 0.80, 0.90, 0.70, 0.70, 0.80 |
| Translation grammar, meaning, style | 0.80, 0.80, 0.70 |
| Originality: largest share copied from one source | 15% |
| Revision limit | 3 |
| Minimum words | 300 |
| Minimum verified facts | 5 |
| Human posts needed for a language's style profile | 5 |

## Images

Sources and their order, in-body image count, minimum scores and the fallback image ([Images](images)).

## AO connection

| Setting | Notes |
|---|---|
| AO URL | The AO engine's address (`https://`) |
| IPv4 only | When the AO host's IPv6 address is not reachable |
| SearXNG URL | Search for topics and research |
| User-Agent | Sent with every request the worker makes; include a contact address (Wikimedia refuses requests without one) |
| Client certificate | When AO requires mTLS: filled by `run.sh enroll`, or pasted here. The private key is encrypted with the site's own secret keys and never shown again |

## Advanced

| Setting | Default | Notes |
|---|---|---|
| AO priority | background | Queue priority of the run's calls on AO |
| Step timeout | 3600 s | How long one AO call may take. A slow server is not a failure |
| Lease | 720 min | How long a claimed run may take before WordPress halts it |
