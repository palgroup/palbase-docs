> The full documentation index: https://palbase.studio/llms.txt

# Buying a Domain

Palbase sells domain names: a `.com` name, for a year at a time, connected to a site or a machine of yours with its DNS and its certificate written for you. A name you have elsewhere needs none of this: [add it to its site or machine](https://palbase.studio/docs/machines/hosting#your-own-domain).

> Sales open organization by organization. Where **Domains** in Studio shows no **Buy a domain**, they have not opened for yours yet.

## Look a name up

```sh
palbase domains:search getkora.com
```

It says whether the name is free, what its first year costs and what each year after it costs, before tax. When it is taken, a few names near it are offered. In Studio: the organization's **Domains › Buy a domain**.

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

What the order still needs is done on its page in Studio: the registrant's details, a card, your bank's approval. The terminal opens that page, waits, and goes on by itself.

A name bought for a site or a machine moves its project to Pay as you go, whose terms are on the offer. A name bought for the organization alone changes no plan.

### What happens with the money

The card is charged first, then the name is registered. When the registry refuses the name, all of the payment is given back to the same card. When the registry does not answer, the order is looked up and never sent twice. A registered name cannot be cancelled or refunded: that is the registry's rule for every `.com`.

### A purchase goes on without the terminal

```sh
palbase domains:orders                    # the organization's purchases
palbase domains:resume <order>            # from any computer
palbase domains:status getkora.com        # payment, registration, address check, DNS and HTTPS, each by itself
palbase domains:status --order <order> --wait
```

## The registrant

A name belongs to its registrant, the person or company it is registered to. Their details have to be true. The registrar mails them a link to confirm their address, and a name whose address is not confirmed within 14 days is suspended until it is. **Domains** in Studio says so, and sends the mail again.

The details are kept once for the organization, by an owner or an admin, and used for the names it buys next. They are not published with the name.

A mistake in the details of a name you have is corrected on its own page: **Domains › the name › Correct details**. The registrar takes the new details, and a new address is mailed a link to confirm. Whom your next names are registered to does not change with it. Another person or company cannot be put in their place there; write to support for that.

## DNS

A name bought here has its DNS here. Palbase writes the records its site or machine needs, and changes them when you connect the name elsewhere. Add your own beside them, for mail or for a check another service asks for: **Domains › the name › Add record**. A record Palbase wrote cannot be removed by hand; a `CAA` record that would keep our certificate from being issued is refused while the name answers for something here.

## Renewal

A name is bought for a year and is not renewed unless you say so, at the purchase or later: **Domains › the name › Renew every year**. You agree to the most a year may cost, and more than that is never charged. Without renewal the name ends on its day, and its site stops answering there.

## Who may do what

| | Owner, admin | Member | Access token |
|---|---|---|---|
| Look a name up, see the names and orders | yes | yes | yes |
| Buy, turn renewal on or off | yes | no | no |
| DNS, where it leads, the registrant | yes | no | an admin's |

Where another organization pays for yours, its owners and admins approve the purchase. A script or an agent never buys: with `--yes`, `--non-interactive` or an access token the command makes the offer, charges nothing and ends with `approval_required` and the page a person approves it on.

## From your server

`palbase/cloud` reads and manages the names of an organization:

```ts
// domains.ts
import { PalbaseCloud } from "palbase/cloud";

const cloud = new PalbaseCloud({ token: process.env.PALBASE_ORG_TOKEN! });
const id = process.env.PALBASE_ORG_ID!;

const { data: found } = await cloud.domains.search({ path: { id }, query: { q: "getkora" } });
for (const one of found.names) console.log(one.name, one.status, one.registration_minor);

// The names the organization has, and a record of your own beside Palbase's.
const { data: mine } = await cloud.domains.list({ path: { id } });
const domain = mine.domains[0].registration_id;
const { data: dns } = await cloud.domains.dns({ path: { id, domain } });
await cloud.domains.changeDns({
  path: { id, domain },
  body: { version: dns.version, add: [{ type: "TXT", host: "getkora.com", value: "v=spf1 -all", ttl: 3600 }], remove: [] },
});
```
