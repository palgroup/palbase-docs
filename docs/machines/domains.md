> The full documentation index: https://palbase.studio/llms.txt

# Buying a Domain

Palbase sells domain names, under `.com` and more than 1,600 other endings, connected to a site or a machine of yours. It sets itself up: its DNS records, its certificates and an address of your environment's own under it. A name you have elsewhere needs none of this: [add it to its site or machine](https://palbase.studio/docs/machines/hosting#your-own-domain).

> Sales open organization by organization. Where **Domains** in Studio shows no **Buy a domain**, they have not opened for yours yet.

## Look a name up

```sh
palbase domains:search getkora.com
palbase domains:search getkora              # a word: .com first, then the best-known endings
palbase domains:search getkora --page 2     # the endings after those
```

It says whether the name is free, and what registering and renewing it cost, before tax. When it is taken, a few names near it are offered. The free names of the same word under other endings follow. In Studio: the organization's **Domains › Buy a domain**.

Most endings are sold for a year; a few are for two or more, and the price says for how long.

**Letters of its own.** Many registries take letters beyond a–z: `çiçek.com` is looked up, bought and connected as you write it. DNS knows it as `xn--iek-1lab.com`, which is what a DNS tool or a certificate shows. Which letters a name may have is its registry's to say, and all of them are of one alphabet.

Not sold here yet: names a registry prices one by one (premium names), and endings that take only members of a trade or a place we cannot check, like `.gov` or `.edu`.

## Buy it

```sh
palbase domains:buy getkora.com                       # the project's only site or machine
palbase domains:buy getkora.com --site web            # a site of the environment
palbase domains:buy getkora.com --machine api
palbase domains:buy getkora.com --primary apex        # getkora.com answers, www.getkora.com redirects to it
palbase domains:buy getkora.com --only                # getkora.com alone
palbase domains:buy getkora.com --org "Kora"          # kept for later, connected to nothing
palbase domains:buy getkora.com --dry-run             # the offer alone, nothing is ordered
```

The whole offer is shown before anything is charged: whom the name is registered to, which account and card pay, the price with its tax, what a year after costs, and what the project's plan becomes. Each consent is asked for by itself. An offer holds for 15 minutes.

**What the registry asks.** Some endings take only people or companies of their own countries, as `.eu` does, and some want to know more of the registrant: a date of birth, an identity or tax number, a company's registration number. The order asks for exactly what its registry wants of your registrant, and says so when they cannot have the name. The answers go to the registry with the purchase.

What the order still needs is done on its page in Studio: the registrant's details, a card, your bank's approval. The terminal opens that page, waits, and goes on by itself.

A name bought for a site or a machine moves its project to Pay as you go, whose terms are on the offer. A name bought for the organization alone changes no plan.

### What happens with the money

The card is charged first, then the name is registered. When the registry refuses the name, all of the payment is given back to the same card. When the registry does not answer, the order is looked up and never sent twice. A registered name cannot be cancelled or refunded: that is the registries' rule.

Most names are registered within minutes. A few registries look at each one themselves, which takes days: the order says so, and the money is given back if they say no.

### A purchase goes on without the terminal

```sh
palbase domains:orders                    # the organization's purchases
palbase domains:resume <order>            # from any computer
palbase domains:status getkora.com        # payment, registration, address check, DNS and HTTPS, each by itself
palbase domains:status --order <order> --wait
```

## What sets itself up

Connected to a site or a machine, a name answers at three addresses, with nothing left for you to do in DNS:

| Address | What answers |
|---|---|
| `getkora.com`, `www.getkora.com` | The site or the machine: one of them answers, the other sends its visitors there |
| `api.getkora.com` | The environment itself: its whole API, and its sign-in |

The environment's own address, `<ref>.palbase.studio`, keeps answering, so nothing you have already released changes.

**Sign-in.** An environment nobody has signed in to yet signs its people in at `api.getkora.com` from the start: Google's and Apple's screens and the passkey sheet show your name. In an environment people already sign in to, sign-in stays where it is, since your social providers have to know its new callback first. [Tell the providers](https://palbase.studio/docs/auth/providers#your-own-sign-in-domain), then move it: **Auth › Providers › Sign-in domain › Sign in here**, or

```sh
palbase auth:domains:use api.getkora.com
```

## Connect any address under it

Every other address under the name leads wherever you say, to any project and environment of the organization, one that already runs or one you open later. Palbase writes its DNS record and issues its certificate.

```sh
palbase domains:connect app.getkora.com --site web                    # a site of the environment
palbase domains:connect jobs.getkora.com --machine api                # a machine
palbase domains:connect staging.getkora.com --site web -E staging     # another environment's site
palbase domains:connect api.staging.getkora.com --api -E staging      # that environment itself, API and sign-in
palbase domains:connect getkora.com --site shop                       # the name itself, with its www
palbase domains:disconnect app.getkora.com
```

In Studio: **Domains › the name › Connect a subdomain**. An address that leads somewhere already is moved only once you confirm it. Disconnecting the name itself leaves the other addresses as they are.

Adding such an address where it answers does the same: [at its site or machine](https://palbase.studio/docs/machines/hosting#your-own-domain), or at the environment with `palbase auth:domains:add`. Under a name you bought here, no record is asked of you.

An address counts among the project's domains, whoever sold its name: 20 on Free, 100 on Pay as you go.

## The registrant

A name belongs to its registrant, the person or company it is registered to. Their details have to be true. The registrar mails them a link to confirm their address, and a name whose address is not confirmed within 14 days is suspended until it is. A few countries' endings send no such mail. **Domains** in Studio says so, and sends the mail again.

The details are kept once for the organization, by an owner or an admin, and used for the names it buys next. A name's public record shows its registrant's company, state or province, and country. Their own name, address, phone and e-mail address are not published.

A mistake in the details of a name you have is corrected on its own page: **Domains › the name › Correct details**. The registrar takes the new details, and a new address is mailed a link to confirm. Whom your next names are registered to does not change with it. Another person or company cannot be put in their place there; write to support for that.

## DNS

A name bought here has its DNS here. Palbase writes the records that what it leads to needs, and changes them when you connect it elsewhere. Add your own beside them, for a check another service asks for: **Domains › the name › Add record**, or from the terminal:

```sh
palbase domains:dns getkora.com                                              # every record, and which are Palbase's
palbase domains:dns:add getkora.com @ TXT "stripe-verification=abc123"
palbase domains:dns:remove getkora.com @ TXT
```

A record Palbase wrote cannot be removed by hand; a `CAA` record that would keep our certificate from being issued is refused while the name answers for something here.

### Mail at Google Workspace

```sh
palbase domains:dns:add getkora.com --google-workspace
```

adds the records its mail takes in one step: Google's mail server, and that Google may send as your name. When Google gives you a text to prove the name with, pass it with `--verification`. The mailboxes themselves are opened in Google's console. In Studio: **Domains › the name › Google Workspace**. When the name's mail already goes somewhere else, nothing is changed: remove its `MX` records first.

Mail your app sends goes out through [the email provider you connect](https://palbase.studio/docs/backend/notifications#every-channel-but-one-needs-a-provider-of-yours), whose records you add here.

## Renewal

A name is bought for its ending's term, a year for most, and is not renewed unless you say so.

**By itself.** Turn it on at the purchase or later: **Domains › the name › Renew every year**. You agree to the most a renewal may cost, and more than that is never charged. The card of the account that pays is charged about 25 days before the name's last day, and the owners and admins are mailed about two weeks before that. If the card is declined they are mailed again, and it is tried again until the last day: a new card is charged as soon as it is there.

**Once, now.** **Renew now** on the same page shows what it costs and until when the name is kept. Most registries take a renewal at any time. Some, such as those of `.de` and `.it`, take one in the last weeks alone, and the page says from which day.

A renewal cannot be cancelled or refunded. One the registrar refuses is given back in full. Without renewal the owners and admins are mailed a month and a week before the name ends. On its last day its site stops answering there, and somebody else can register it later.

## Who may do what

| | Owner, admin | Member | Access token |
|---|---|---|---|
| Look a name up, see the names and orders | yes | yes | yes |
| Buy, renew, turn renewal on or off | yes | no | no |
| DNS, where the name and its subdomains lead, the registrant | yes | no | an admin's |

A name is connected by an owner or an admin of the organization, wherever they do it: at the name, or by adding a domain to a site, a machine or an environment. A domain under it that anybody else adds there — someone who is an environment's Developer alone, a call with the environment's own key — has no DNS written: it says that an owner or an admin connects it, and waits.

Where another organization pays for yours, its owners and admins approve the purchase. A script or an agent never buys: with `--yes`, `--non-interactive` or an access token the command makes the offer, charges nothing and ends with `approval_required` and the page a person approves it on.

## From your server

`palbase/cloud` reads and manages the names of an organization:

```ts
// domains.ts
import { PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_ORG_TOKEN! });
const id = process.env.PALBASE_ORG_ID!;

// found.next_page is the page with the endings after these, null after the last: query { q, page } asks for it.
const { data: found } = await cloud.domains.search({ path: { id }, query: { q: "getkora" } });
for (const one of found.names) console.log(one.unicode_name, one.status, one.registration_minor, one.years);

// The names the organization has, and a record of your own beside Palbase's.
const { data: mine } = await cloud.domains.list({ path: { id } });
const domain = mine.domains[0].registration_id;
const { data: dns } = await cloud.domains.dns({ path: { id, domain } });
await cloud.domains.changeDns({
  path: { id, domain },
  body: { version: dns.version, add: [{ type: "TXT", host: "getkora.com", value: "stripe-verification=abc123", ttl: 3600 }], remove: [] },
});

// An environment opened from a script answers under the name at once, its whole API and its sign-in.
await cloud.domains.bindHost({
  path: { id, domain, host: "api.staging.getkora.com" },
  body: { environment_ref: process.env.PALBASE_ENV_REF!, kind: "environment" },
});
```
