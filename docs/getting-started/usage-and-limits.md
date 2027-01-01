> The full documentation index: https://palbase.studio/llms.txt

# Usage & Limits

Every environment's use is metered by the calendar month (UTC): what its modules did, what its machines and databases ran, and what it sent. A project's environments use its plan and its free quota together: what a free project gets is the project's, once, whatever environments it has. Studio shows it on the project's **Settings › Usage**: the project's month, and each environment's part of it.

An environment is held to limits of three kinds, and each one says so in its answer:

- **Rates**, per second: a call over one is refused for that second (`429` with `Retry-After: 1`).
- **Limits on the month**: a limit set on one of the environment's metrics refuses that use, or only counts it, until the month ends.
- **What a free project gets**: its traffic is slowed past 5 GB, its chat messages past a million a month or 1 GiB kept, and a free database sleeps past its 400 hours. None of them stops the project or loses its data.

## Where usage is shown

**Project › Settings › Usage** shows the project's month first — its environments together:

- its plan (Free or Pay as you go), and whether it is held to the free quotas now (on Free, at its monthly limit, or its payment account unpaid);
- every item it used this month, its environments together, and below it what each environment used of it; to an owner or an admin, what the month was charged and the project's monthly limit, with a link to Billing.

Below it, one environment at a time (choose it there when the project has more than one) over the last 3, 6 or 12 months:

- this month's API requests, monthly active users, stored data and machine hours, each beside its months;
- **Limits**: each limit set on the environment, with what this month has used against it, and **Blocked** once a limit that refuses is reached;
- a chart per month of requests, active users, notifications sent by channel, stored data, download traffic, realtime messages, analytics events, machine hours, machine internet traffic, response traffic and database hours by size;
- **Every metered item**: every metric the environment used, this month and the month before.

The organization's **Usage** page lists every project's month, each opening to its environments ([Billing](https://palbase.studio/docs/getting-started/billing#what-is-charged)).

Every member of the organization reads it ([Organizations](https://palbase.studio/docs/getting-started/organizations#roles)). The organization's owners are also mailed when a free project has sent 80% of its month's traffic and when it has sent all of it, and when a project's free databases have been awake 80% of their 400 hours and all of them: on Free that they then sleep until the month ends, on Pay as you go that each hour past the 400 is billed.

## What is metered

| Metric | What counts |
|---|---|
| `requests` | **API requests**: each request to the environment's address that a module answers. Not among them: the cache's calls, the stores' reports to purchases (`/billing/webhooks/…`), and the files the platform moves for a module's own work, such as an AI workspace's |
| `auth.mau` | **Monthly active users**: the users who signed in or kept a session alive in the month |
| `notify.email`, `notify.push`, `notify.sms`, `notify.whatsapp` | **Email**, **Push**, **SMS** and **WhatsApp** sent: an email through any sender (those through Palbase's shared sender are also `notify.email.shared`), a push delivered to a user on any of their devices, a text or a verification code, a WhatsApp message |
| `notify.sms.shared` | **Verification codes through Palbase's shared channel**, in nano-dollars at carrier cost: each code's text at the country rate, plus $0.05 for each code approved. An environment with no SMS provider or verification service of its own sends its codes (phone sign-in, SMS second factor, `/notify/verifications`) this way: its texts identify your project when the environment has paid rights, and Palbase otherwise. Billed at carrier cost plus 10%, with the first $4 of a month free; a free environment past that quota sends no more until the month ends (`429 quota_exceeded`) |
| `storage.bytes` | **Stored data**: the objects and their renditions, the month's largest |
| `storage.egress` | **Download traffic**: what storage sent, a part of response traffic |
| `storage.delivered` | **Files through the CDN**: what the CDN sent of the environment's private files, videos and files over 25 MiB, from its own copy or not, a download its reader left included as far as it was sent. Beside response traffic, not in it, and at the same price ([The CDN](https://palbase.studio/docs/backend/storage#the-cdn)) |
| `storage.operations` | The requests storage served |
| `storage.transforms` | **Image transformations**: a picture made over from an original (resized, cropped, re-encoded); one answered from what was made before is not one |
| `storage.video_seconds` | **Videos made ready to play**: how long the video plays, once however many qualities are made of it. A video of a minute is a minute ([Videos](https://palbase.studio/docs/backend/videos)) |
| `cache.bytes`, `cache.egress` | **Cache memory**, the month's largest, and **Cache reads**, a part of response traffic ([Cache](https://palbase.studio/docs/backend/cache)) |
| `realtime.messages` | **Realtime messages**: each one delivered — a broadcast to ten subscribers is ten. What Palbase itself tells a signed-in user about their own chats and machines (`ai:sessions:<user id>`, `ai_machines:<ref>:<user id>`) is not counted, and keeps reaching apps already connected when your quota is used up; anything else on those channels is counted |
| `realtime.connections` | Realtime connections open at once, the month's largest |
| `messaging.messages` | **Chat messages**: each message the project's people, or its server, sent in its conversations; one sent again with the same client id is one |
| `messaging.bytes` | **Chat message storage**: total stored size of the project's messages (payload and storage metadata), the month's largest |
| `calls.bytes` | **Call data**: what the media server sent the people, and the agents, of the project's calls — their sound, picture and data from the others and the media server's control messages to their app, voice and video alike ([Calls](https://palbase.studio/docs/calls/overview#what-it-costs)) |
| `flags.reads` | The flag reads clients made, answered in full or not modified |
| `analytics.events` | **Analytics events**: captures, identifies, aliases, screens and page views (setting a person's properties is not counted) |
| `analytics.perf`, `analytics.traces`, `analytics.console` | Performance samples kept, request traces taken, console records kept ([Analytics](https://palbase.studio/docs/analytics/overview)) |
| `ads.shown` | **Ads shown**: each ad that came on a person's screen, test ads too ([Ads](https://palbase.studio/docs/ads/overview)) |
| `saves.bytes` | **Saves storage**: what the people's saves weigh, their older ones with them, the month's largest. A large save is in the project's storage and counts as stored data |
| `commerce.orders` | **Orders** placed through [Commerce](https://palbase.studio/docs/commerce/overview) |
| `promotions.redemptions` | **Promotions used**: each time a held [promotion](https://palbase.studio/docs/commerce/promotions) was redeemed |
| `campaigns.broadcast_recipients` | **Campaign recipients**: each person a [campaign](https://palbase.studio/docs/campaigns/overview)'s broadcast was sent to |
| `campaigns.link_clicks` | **Campaign link clicks**: each click on a tracking link, a bot's not counted |
| `machines.seconds` | **Machine hours**: how long the machines were awake, each copy counted; `machines.seconds.<size>` the same by size |
| `machines.egress` | **Machine internet traffic**: what the machines sent to the internet |
| `edge.egress` | **Response traffic**: what the environment's answers sent its clients, its modules' and its machines' alike |
| `machines.builds.seconds` | **Build hours** |
| `machines.runs.seconds` | **Test and migration runs**: how long a machine's test, migration and contract runs ran, billed as build minutes |
| `pipelines.seconds.<runner>` | **Pipelines minutes**: how long the jobs of the project's workflows ran, by the [runner](https://palbase.studio/docs/machines/pipelines) they asked for, counted to the second; waiting for a machine is not counted |
| `machines.images.bytes`, `machines.logs.bytes` | **Machine images** kept, the month's largest, and **Machine logs** kept |
| `machines.domains` | **Custom domains** of the machines and sites, and the environments' own [sign-in domains](https://palbase.studio/docs/auth/providers#your-own-sign-in-domain), the month's most |
| `machines.tasks` | **Tasks** put on the machines' queues |
| `sites.bytes` | **Site files** kept: every kept release's and preview's, the month's largest |
| `sites.egress` | **Site traffic**: what the sites sent out that their CDN did not answer from its own copy |
| `sites.cache.bytes` | What the sites' builds keep between them, the month's largest, priced as machine images |
| `databases.seconds.<size>` | **Database hours**: how long the databases of each size were awake; `databases.seconds.preview` a pull request preview's own database, at the `free` size's price and from its 400 free hours |
| `databases.bytes`, `databases.backups` | What the databases hold, and what their backups hold, the month's largest |
| `databases.disk.idle` | **Database disk while asleep**: the disk of a database that is not awake — asleep, or deleted and kept until it is purged — in GiB-seconds; an awake database's disk is paid for by its hours |
| `databases.traffic` | What the databases read from and wrote to their disks; `databases.traffic.san` the part of it for `free`, `hobby` and preview databases, billed past 100 GB a month |
| `databases.egress` | **Database client traffic**: what the databases sent clients that connect to them over their own addresses (`psql`, a backend on your computer) |
| `ai.tokens.<provider>.<model>.<kind>` | **AI tokens** with Palbase's provider keys, by model and kind: `input`, `image_input`, `output`, `cache_read`, `cache_write`. A model used with the project's own provider key is the provider's to count |
| `ai.images.<provider>.<model>` | **AI images** made, by model |
| `ai.machines.seconds`, `ai.own_machines.seconds`, `ai.voice.seconds`, `ai.web_search.calls` | **AI workspace hours**, **AI workspaces' own machine hours**, **AI voice hours** (of a voice model billed by the minute; one billed by the token is in the cost of its turns) and **AI web searches** |

A metric that is "the month's largest" is a level, not a sum: what the environment held at its most during the month.

## Rates

| What | How much | Past it |
|---|---|---|
| The environment's requests | 200 a second on Free, 2,000 on Pay as you go, unless Palbase set another | `429 rate_limited`, `Retry-After: 1` |
| What apps send to analytics | 1,000 events, samples, traces and records a second, counted apart from the requests | `429 rate_limited` |
| The cache's calls | As many a second as the requests, counted apart from them; 8 MiB read and 2 MiB written a second | `429 rate_limited` |
| WebSockets open to its machines, an app's live answers among them | At least 1,600 at once on Free and 4,000 on Pay as you go; 30,000 where the machine runs ten copies or more | `429 too_many_connections`, `Retry-After: 5` |
| Your backend's own routes | What each route's `rateLimit` says ([Controllers & Routing](https://palbase.studio/docs/backend/controllers)) | `429 too_many_requests` |

Realtime has rates of its own, which a project may lower ([Web Realtime](https://palbase.studio/docs/web/realtime)), and so do sign-ins and the messages a project sends. The SDKs send a refused call again on their own, waiting what `Retry-After` asks, when it is a read or a write that cannot be done twice ([Server SDK](https://palbase.studio/docs/server/overview#retries)).

## Limits on the month

A limit on the month names one metric of one environment and how much of it the month may use, and is one of two kinds: one that **refuses** past it, and one that only **counts**. Palbase sets them; the **Limits** panel lists those set on the environment. A month's use starts again at 00:00 UTC on its first day.

When a limit that refuses is reached, that use is refused until the month ends, and the refusal's `Retry-After` is the seconds until then:

| Limit on | What is refused |
|---|---|
| API requests | Every request to the environment's address but those not counted (above): `429 quota_exceeded` |
| Monthly active users | New sign-ups: `403 signups_closed`. Sign-ins go on: the people already counted keep their accounts |
| Email, push, SMS or WhatsApp | Sending on that channel: `429 quota_exceeded` |
| Stored data | Writing to storage: `429 quota_exceeded`. Reads go on |
| Videos made ready to play | Making new videos ready: the file is kept and plays as it was sent, and its video says `video_quota_exceeded`. Those on their way are finished ([Videos](https://palbase.studio/docs/backend/videos#what-is-not-made-ready)) |
| Realtime messages or connections | A new socket: `429 quota_exceeded`, with `Retry-After: 3600` (an hour, not the month's end); and a server's broadcast: `429 quota_exceeded` |
| Flag reads | Reading the flags: `429 quota_exceeded` |
| Chat messages, or what they weigh | Sending a message, a person's or the server's: `429 quota_exceeded` |
| Voice or video call time | Starting a call of that kind: `429 quota_exceeded`. Calls going on go on to their end |
| Analytics events, samples, traces or console records | Sending that kind: `429 quota_exceeded` |
| Machine hours | The machines: they are stopped, dedicated sizes too, and a request to one, a new machine, a cron or a task is `429 quota_exceeded` |

A limit that counts refuses nothing: the use goes on and is metered.

## What a free project gets

A project is free while it is on the Free plan — every project starts on it — while the payment account that pays for it holds it (a charge unpaid, or a payment disputed with the card's bank), and while its month is at its monthly limit ([Billing](https://palbase.studio/docs/getting-started/billing)). Everything below is the project's, all its environments together, once: a project with a production, a staging and a preview environment gets what a project of one environment gets, and its environments share it. Deleting an environment gives none of it back. Each project's limit is its own: one at its limit holds no other.

- **Sizes.** Its machines are of the `shared-256` size, the one free machine size, and its databases of the `free` size. It opens as many of either as it needs: what Free holds it to is their hours (below), which they share ([Databases](https://palbase.studio/docs/machines/databases#sizes)). Every other size is paid for: opening a machine or a database of one, or moving one to it, is `403 size_not_available`. `palbase machines:sizes` and `palbase databases:sizes` list the sizes and which of them the environment may open now ([Machines](https://palbase.studio/docs/machines/overview#sizes)).
- **Traffic.** It sends 5 GB a month at full speed: its machines' and its workflows' jobs' internet traffic, its response traffic, its files through the CDN, its databases' client traffic and its sites' traffic together. Past it, until the month ends, its machines' traffic and answers, the files its storage hands out, its databases' clients on the internet and its sites go at about 256 kbit/s; nothing is stopped, and the API's other answers are not slowed. A slowed project's downloads are paced, and one more than it may have under way at once is `429 rate_limited` with `Retry-After`. A public picture or small file the CDN answers from its own copy never reaches the project, and is neither counted nor slowed ([The CDN](https://palbase.studio/docs/backend/storage#the-cdn)). See [Reaching the internet](https://palbase.studio/docs/machines/overview#reaching-the-internet).
- **Files.** 1 GiB in storage, what is made of them and what is being uploaded among them. A large file it has no room for is refused before it is sent, a copy before it is made, and past the 1 GiB nothing more is written until the month ends: `429 quota_exceeded`. What is there stays, and is read as ever.
- **Chat messages.** 1 million messages a month, and 1 GiB of them kept. Past either, until the month ends, the project's messages go at about one a second, all its people and its server together: a send waits its turn, 10 seconds at the most, and one whose turn is further off is `429 slowed` with `Retry-After` — the SDKs keep it in their outbox and send it again. No message is lost, and reading, syncing and everything else go on at full speed. What is kept counts at its month's largest, so a project that keeps more than 1 GiB is slowed again early each month: remove old messages, or set the project's retention ([Messaging](https://palbase.studio/docs/messaging/overview#the-projects-settings)), to stay under it.
- **Videos.** 60 minutes of video a month made ready to play. Past them, until the month ends, a new one stays as it was sent (`video_quota_exceeded`) ([Videos](https://palbase.studio/docs/backend/videos)).
- **Calls.** 25 GB of call data a month. Past it, until the month ends, no call starts (`429 quota_exceeded`); calls going on go on to their end ([Calls](https://palbase.studio/docs/calls/overview#what-it-costs)).
- **Machines run one copy each.** Asking for more is `403 copies_not_available`; a machine of a project that is free again runs one copy until it pays.
- **Builds.** 500 build minutes a month, its machines' builds, its sites' builds and its test and migration runs together. Past them, until the month ends, no build starts: opening a machine, a deploy, a preview or a site's build is `429 quota_exceeded`, and a push is not built (its check says why). What runs goes on running.
- **Workflows' jobs.** 500 minutes a month on the `linux` runner and 100 on `mac`, 2 jobs at a time. Past a runner's minutes, until the month ends, a job that asks for it fails before it starts and says why; one that is running goes on to its end. The larger runners are for projects on Pay as you go, which run up to 20 jobs at a time.
- **Logs and images.** 1 GiB of machine logs a month: past it, until the month ends, no new line of its machines is kept; they run on. 1 GiB of images: past it, its sites' build caches and then its machines' older images are taken back — never the image a machine runs, nor its newest.
- **Free databases** are awake 400 hours a month at most, every free and preview database of the project's environments together — one deleted and opened again starts no new hours; several awake at once spend them faster — and read and write 100 GB of their disk. Past either they all sleep until the month ends, refusing connections, with their data kept; from then their next connection wakes them. A database's backups are kept 7 days at most (`backup_days` past it is `403 backup_days_not_available`).
- **A free database asleep a week is archived**: what it holds is kept in its backups and its disk is let go. Its next connection brings it back — the same data, as it was — in a few minutes rather than seconds; the client is told to connect again if it waits longer ([Databases](https://palbase.studio/docs/machines/databases#sizes)).
- **Tasks.** 1,000,000 tasks a month put on its machines' queues: past them, until the month ends, a new one is `429 quota_exceeded`.
- **AI.** $1.00 of Palbase's models a month, its environments together, at the provider's price and 10%. Past it, until the month ends, a call to them is `402 ai_payment_required`; a call under an environment's own provider key goes on ([AI](https://palbase.studio/docs/backend/ai#what-it-costs)).
- **Domains, site files and journeys.** 20 custom domains, 10 GiB of its sites' files and 2 live journeys, its environments together.

A project on Pay as you go is never slowed for its traffic, and the machines and databases of every environment of it may be of any size, as many as it likes and up to 100 copies of a machine; its `free` and preview databases are not put to sleep for their hours or their disk traffic — past the free 400 hours, 100 GB, and a preview database's own 20 GB they run on, billed ($0.0151 an hour, $0.02 a GB), until the project's monthly limit, at which it falls back to the free quotas until the month ends. Its organization's owners are emailed when its free databases have been awake 80% of their 400 hours and all of them, that each hour past the 400 is billed, at what price, and how to keep it down. What its environments use past its free quotas is charged to the payment account that pays for its organization ([Billing](https://palbase.studio/docs/getting-started/billing)).

## What machines and databases cost

On Pay as you go, a machine of a paid size is billed by the second it runs (each copy counted), and a database of a paid size by the second it is awake, with a month counted as 730 hours. A database's storage is billed beside its size at $0.30 a GB-month past its first GB: the database prices below show the compute size price, and the ones in brackets show the total at each size's default storage ([Machines](https://palbase.studio/docs/machines/overview#sizes), [Databases](https://palbase.studio/docs/machines/databases#storage)).

| Machine size | A month | Database size | A month |
|---|---|---|---|
| `starter` (0.5 vCPU, 512 MiB) | $16 | `hobby` (asleep when idle, 5 GB) | $11 awake |
| `standard-1x` (1 vCPU, 2 GiB) | $25 | `starter` (0.5 vCPU, 1 GiB) | $19 ($21.70 at 10 GB) |
| `standard-2x` (2 vCPU, 4 GiB) | $85 | `standard-1x` (1 vCPU, 2 GiB) | $40 ($47.20 at 25 GB) |
| `standard-4x` (4 vCPU, 8 GiB) | $175 | `standard-2x` (2 vCPU, 4 GiB) | $75 ($89.70 at 50 GB) |
| `highmem-4x` (4 vCPU, 16 GiB) | $225 | `standard-4x` (4 vCPU, 16 GiB) | $200 |
| `standard-8x` (8 vCPU, 16 GiB) | $300 | `standard-8x` (8 vCPU, 32 GiB) | $400 |
| `highmem-8x` (8 vCPU, 32 GiB) | $450 | `standard-16x` (16 vCPU, 64 GiB) | $800 |
| `dedicated-1x` (1 vCPU of its own, 2 GiB) | $94 | `standard-32x` (32 vCPU, 128 GiB) | $1,700 |
| `dedicated-2x` (2 vCPU of its own, 4 GiB) | $182 | `dedicated-1x` (1 vCPU of its own, 4 GiB) | $93.80 ($101 at 25 GB) |
| | | `dedicated-2x` (2 vCPU of its own, 8 GiB) | $178.30 ($193 at 50 GB) |

## What compute costs past its free quota

What machines, databases and sites use past each item's free quota is billed on Pay as you go at these prices; on Free the item stops, sleeps or slows as [What a free project gets](#what-a-free-project-gets) says. The whole price table is at [Billing](/legal/billing).

Each item's free quota is the project's, its environments together.

| Item | Free each month | Past it, on Pay as you go |
|---|---|---|
| Build minutes: machines' and sites' builds, test and migration runs | 500 minutes | $0.021 a minute |
| Workflows' jobs on `linux`: 2 vCPU, 8 GB | 500 minutes | $0.006 a minute |
| Workflows' jobs on `linux-4`: 4 vCPU, 16 GB | — | $0.012 a minute |
| Workflows' jobs on `linux-8`: 8 vCPU, 24 GB | — | $0.022 a minute |
| Workflows' jobs on `linux-16`: 16 vCPU, 56 GB | — | $0.042 a minute |
| Workflows' jobs on `linux-kvm`: 4 vCPU with KVM, 16 GB | — | $0.012 a minute |
| Workflows' jobs on `linux-arm`: 4 vCPU of an ARM64 processor, 8 GB | — | $0.008 a minute |
| Workflows' jobs on `mac`: 6 cores of an M4 Pro, 12 GB | 100 minutes | $0.062 a minute |
| Traffic out: machines, workflows' jobs, responses, database clients and sites together | 5 GB | $0.126 a GiB |
| Videos made ready to play, by how long they play | 60 minutes | $0.0315 a minute |
| Machine images and sites' build caches | 1 GiB | $0.2625 a GiB-month |
| Machine logs | 1 GiB | $0.525 a GiB |
| `shared-256` machine hours, each copy counted | 750 hours | $0.0096 an hour ($7 a month) |
| `free` and preview database hours | 400 hours, between them | $0.0151 an hour ($11 a month, as `hobby`) |
| A database's storage while awake, past its first GB (the sizes that never sleep) | — | $0.30 a GB-month |
| A database's disk while asleep, or deleted and kept | — | $0.25 a GiB-month |
| Disk traffic of the `free`, preview and `hobby` sizes | 100 GB | $0.02 a GB |
| Site files | 10 GiB | $0.0315 a GiB-month, 100 GiB at most |
| Custom domains | 20 | $0.25 a domain a month (the month's most), 100 at most |
| Tasks put on the queues | 1 million | $0.40 a million |

## Each module's own limits

| Module | Limits |
|---|---|
| Storage | 5 GiB a file unless the bucket says otherwise, 256 GiB at most; 10,000 unfinished uploads at once, 100 of them one user's; a signed URL lives 7 days at most ([Storage](https://palbase.studio/docs/backend/storage)) |
| Cache | 25 MiB of entries, the ones nearest their end dropped to make room; 512 KiB a value ([Cache](https://palbase.studio/docs/backend/cache)) |
| Tasks | 100,000 tasks not yet done, or 256 MiB of what they carry ([Tasks](https://palbase.studio/docs/backend/tasks)) |
| Machines | As many as you need: on Free they share the project's free hours and run one copy each, on Pay as you go up to 100 copies each (against abuse, a project on Free is held to 50 machines, and 3.5 vCPU and 22.5 GiB between them and its databases); builds held by the minute, logs kept 7 days; 20 custom domains a project on Free, 100 on Pay as you go ([Machines](https://palbase.studio/docs/machines/overview#limits)) |
| Sites | 50 in each environment; 10 GiB of files a project on Free, 100 GiB on Pay as you go, past 10 billed ([Hosting](https://palbase.studio/docs/machines/hosting)) |
| Databases | As many as you need: on Free they share the project's free hours (against abuse, 20 in each environment); a database full to its storage turns read-only, or grows by itself with storage autoscaling on, to 4,000 GB ([Databases](https://palbase.studio/docs/machines/databases#storage)) |
| Analytics | Events kept 90 days unless changed, 365 at most ([Analytics](https://palbase.studio/docs/analytics/overview#how-long-it-is-kept)) |
| Calls | 100 people a call, agents included; a person starts 10 calls a minute, and 60 an hour unless the project says otherwise; ended calls kept 400 days ([Calls](https://palbase.studio/docs/calls/overview#the-projects-settings)) |

## Related

- [Billing](https://palbase.studio/docs/getting-started/billing) — each project's plan, the payment account, and what is charged
- [Logs](https://palbase.studio/docs/getting-started/logs) — every request, with its status
- [Organizations](https://palbase.studio/docs/getting-started/organizations) — who sees the usage page, and who is mailed
- [Machines](https://palbase.studio/docs/machines/overview) — sizes, sleep, and traffic to the internet
- [Databases](https://palbase.studio/docs/machines/databases) — sizes, sleep and storage
