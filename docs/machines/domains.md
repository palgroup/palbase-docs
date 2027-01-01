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

A mistake in the details of a name you have is corrected on its own page: **Domains › the name › Correct details**. The registrar takes the new details, and a new address is mailed a link to confirm. Whom your next names are registered to does not change with it. Another person or company takes their place by [handing the name over](#hand-the-name-over).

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

**When another account pays for the organization.** Your yes was to charge the account that paid then: no name is renewed by itself from there on, until you turn it on again. The names stay yours, and you are mailed before each one's last day.

A renewal cannot be cancelled or refunded. One the registrar refuses is given back in full. Without renewal the owners and admins are mailed a month and a week before the name's last day. On that day its site and mail stop being reached.

**After its last day.** Under most endings the name can be brought back for a while: **Bring it back** on its page, or `palbase domains:renew <name>`. That renews it as well. Where the registrar still keeps the name it costs what a renewal does. Once the registry has it, the registry takes a fee of its own, and the offer you buy a name by says how much that comes to. The page says until which day each holds, and the owners and admins are mailed. What the name leads to and its DNS records are kept until then, and answer again as they did. After that the name is gone, and anybody can register it.

## When its project moves to another organization

A name is the organization's that bought it, not the project's. When the project a name leads to is moved to another organization, the name stays, renewed and changed where it was, and goes on answering for the project. A connection that did not answer yet is taken off. To have the name go too, [hand it over](#hand-the-name-over).

## Move it to another registrar

The name is yours to take elsewhere: **Domains › the name › Move the name**. The name is unlocked and you see its transfer code, which the registrar you are moving to asks for. Whoever has the code can take the name, so Studio asks for a sign-in or your passkey from the last 5 minutes, and the owners and admins are mailed.

A name may go for 30 days, then it is locked again. **Show the code** shows it again until then. **Keep it here** locks the name at once and changes its code; where a registry does neither, the page says that the code you were shown is good still.

Some registries have another way, and the page says which: a few mail the code to the registrant, `.uk` names go to the registrar whose tag you give, and under some countries' endings Palbase's support sees to it. Under `.com` and most endings that are no country's, other registrars take a name only once it is 60 days old. A name that ran out is renewed first.

Nothing here stops when the name moves. What it leads to keeps answering, and Palbase's name servers answer for it for 30 days more: copy its DNS records to your new registrar by then. It is renewed there from then on, never here.

## Hand the name over

**Domains › the name › Hand it over** gives a name to somebody else, without it leaving Palbase. Studio asks for a sign-in or your passkey from the last 5 minutes, and the owners and admins are mailed. Everybody has 7 days to say yes, and until they have, nothing changes: **Take it back** ends the offer.

**To another organization.** Give the e-mail address of whoever takes it, or choose another organization of yours. They sign in with that address, say which of their organizations takes the name, and whom it is registered to. The name goes with the time it is paid for and the DNS records you added. Your sites and machines stop answering at it. It is not renewed until its new organization turns that on, and taking it costs them nothing.

**To another registrant.** The name stays in your organization with its connections and its renewal, and somebody else becomes its owner. Give their details; they are mailed a link and say yes there, without an account.

A name is not handed over while another registrar can take it with its transfer code: **Keep it here** comes first.

**What it costs.** Nothing, under most endings. Some registries take a fee for another registrant: the page shows it with the offer, whoever the name goes to, and asks for your yes. The default card that pays for your organization is charged once everybody has said yes, and not at all if the registrant stays the same. If the bank wants the payment approved, there are 3 days for that; without it nothing is charged, and the name stays as it is. If the change is not made, all of it is given back.

A few registries want papers for another registrant. The page says so, and support has the change made there. The registrar may mail the new registrant one more link, to confirm their address.

## Who may do what

| | Owner, admin | Member | Access token |
|---|---|---|---|
| Look a name up, see the names and orders | yes | yes | yes |
| Buy, renew, turn renewal on or off, move the name to another registrar, hand it over | yes | no | no |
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
