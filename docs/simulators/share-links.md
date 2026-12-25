> The full documentation index: https://palbase.studio/llms.txt

# Share links

A share link opens a [device](https://palbase.studio/docs/simulators/overview) to someone with no account of yours: a tester, a client, a journalist. They open it in a browser, on a computer or a phone, and use the app or the site there. Nothing is installed.

In Studio, **Simulators → Share links** makes one in a few clicks. Your server makes the same links:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const link = await palbase.sim.shares.create({
  package: "pkg_1",
  name: "Press preview",
  maxDevices: 5,
  maxMinutes: 30,
  expiresInHours: 24 * 7,
});
console.log(link.url);
```

Whoever has the address can use it: send it only to the people it is for.

## A build, or one device

| Link to | Its visitors |
|---|---|
| `package` | Each opens the build on a device of their own, alone |
| `device` | All watch the one device you have open. With `control: true` they use it too |

A link to a device ends when the device closes. A browser is shared while it is on one of your project's sites; one opened at another `address` is not, since its visitors would take that address for the real one.

| Left out | What you get |
|---|---|
| `name` | The page is called by the app's name |
| `model`, `os` | The visitor chooses the device |
| `maxDevices` | 3 devices open at once through the link, 20 at most |
| `maxMinutes` | 30 minutes for each visitor's device, 8 hours at most |
| `expiresInHours` | A week. 90 days at most |
| `owner` | The visitors' devices count for the package's customer, if it has one |

## Take a link back

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

for await (const link of palbase.sim.shares.list({ package: "pkg_1" })) {
  console.log(link.name, link.state, link.opened);
  if (link.state === "active") await palbase.sim.shares.revoke(link.id);
}
```

Nobody comes in through a revoked link. Within seconds the devices its visitors opened close, and their screens on a device it shared. `opened` counts how often a link was used.

One visitor of a device's link cannot be cut off alone, because they have no name: `device.revoke` refuses it with `viewer_through_share`. Revoke the link.
