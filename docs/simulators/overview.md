> The full documentation index: https://palbase.studio/llms.txt

# Simulators

Your product can open a live iPhone, iPad or Android device, or a browser on one of your sites, and show it to a person: in a web page, an iOS app or an Android app. The person touches it, types into it and tries a build on it. The devices run on Palbase's machines. Your code opens one, says who may see it, and closes it.

Simulators are open to selected projects for now: write to us to have them opened for yours.

| You write | Palbase does |
|---|---|
| A route that opens a device, and one that lets a person in | The line, the machine, installing and starting the app, the live picture, cleaning up after |
| Who may see which device, and how much each customer may use | Holding every customer to it and keeping their devices apart |
| Where the screen stands in your product | The screen itself, on the [web](https://palbase.studio/docs/web/simulators), [iOS](https://palbase.studio/docs/ios/simulators) and [Android](https://palbase.studio/docs/android/simulators) |

## The backend

One controller serves all three platforms. `owner` is your own name for the customer whose device it is: here, the signed-in user.

```ts
// src/modules/simulators/simulators.controller.ts
import { Body, Controller, Forbidden, Get, Palbase, Param, Post, User, z, type UserT } from "palbase/backend";
import type { Simulator, SimulatorScreen } from "palbase/server";

const Open = z.object({
  package_id: z.string().optional(),
  platform: z.enum(["ios", "android", "web"]).optional(),
  model: z.string().optional(),
  os: z.string().optional(),
});
type Open = z.infer<typeof Open>;

const Ask = z.object({ version: z.number().int().optional(), viewer: z.string().optional() });
type Ask = z.infer<typeof Ask>;

@Controller("/simulators")
export class SimulatorsController {
  @Get("/models")
  async models() {
    return (await Palbase.sim.listModels()).data.models;
  }

  @Post("")
  async open(@Body(Open) body: Open, @User() user: UserT): Promise<{ id: string }> {
    const { package_id, ...device } = body;
    const { id } = await Palbase.sim.open({ ...device, package: package_id, owner: user.id });
    return { id };
  }

  /** What the ready-made screens ask, again and again while they are open. */
  @Post("/{id}/screen")
  async screen(@Param("id") id: string, @Body(Ask) ask: Ask, @User() user: UserT): Promise<SimulatorScreen> {
    return (await this.theirs(id, user)).screen(ask, { person: user.id, control: true });
  }

  @Post("/{id}/close")
  async close(@Param("id") id: string, @User() user: UserT): Promise<void> {
    await (await this.theirs(id, user)).close();
  }

  /** Whether this person may use this device is decided here, at every call. */
  private async theirs(id: string, user: UserT): Promise<Simulator> {
    const device = await Palbase.sim.device(id);
    if (device.now.owner !== user.id) throw new Forbidden("This device is someone else's");
    return device;
  }
}
```

A server that is not a Palbase machine makes the same calls on `createServer(…).sim` of [`palbase/server`](https://palbase.studio/docs/server/overview).

`screen` answers everything a screen needs: how far the device is, a way in for this person once it runs, and why it ended. Pass its answer on as it is. The secret key stays on your server: a browser or an app holds only a way in to one device, for a few minutes, and the screen has it renewed through the same route.

## Open and wait

```ts
import { createServer, SimulatorOver } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const device = await palbase.sim.open({
  package: "pkg_1",
  model: "iPhone 18 Pro",
  owner: "acme",
  request: "job-481", // opened again under this name, it is the same device
  appearance: { theme: "dark", locale: "tr_TR" },
  idleMinutes: 5,
  maxMinutes: 30,
});

try {
  await device.ready();
} catch (e) {
  if (e instanceof SimulatorOver) console.log(e.device.failure ?? e.device.end_reason);
  throw e;
}
```

`open` answers at once, with the device `queued` while a machine is looked for. When none is free it waits in the line, and `queue_position` says its place there. Then it is `preparing` while it starts and the app is installed, and `ready`. `for await (const now of device.watch())` follows each change to its end.

| Left out | What you get |
|---|---|
| `package` | A device on its home screen, or a browser on your site. Say `platform` then |
| `model`, `os` | The newest phone. For a site, a browser of a desktop's size |
| `idleMinutes` | 10 minutes without use, then it closes |
| `maxMinutes` | 60 minutes at most |

A device ends when you close it, nobody uses it, or its longest time passes: `end_reason` says which. One that went wrong is `failed`, and `failure` says why. Nothing a person did on it is kept: the next device starts clean.

## Open a web site

A web device is a browser of a phone's, a tablet's or a desktop's size, on one of your project's [sites](https://palbase.studio/docs/machines/hosting).

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

const live = await palbase.sim.open({ site: "web", model: "Phone", owner: "acme" });
const preview = await palbase.sim.open({ site: "web", pullRequest: 418, owner: "acme" });
console.log(live.id, preview.id);
```

`branch` opens a branch's preview the same way. A preview kept to your project's members opens too, so let your own people ask for one, not your customers.

The browser starts with nothing in it: no cookies, nobody signed in. Its address is held to the site: no other can be typed into it. To try a web build that no site serves yet, add it as [a package](https://palbase.studio/docs/simulators/packages).

A `Desktop` is a window, and its size can change while the page runs: `device.call("device.act", { kind: "resize", window: { w: 1024, h: 768 } })`. The person who holds the control can resize it from their screen too. A `Phone` and a `Tablet` keep their size.

## Limit a customer

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

await palbase.sim.setOwnerLimits({ path: { owner: "acme" }, body: { max_devices: 2, minutes_per_month: 600 } });
const { data: used } = await palbase.sim.getUsage({ query: { owner: "acme" } });
console.log(used.devices, used.seconds);
```

`listOwners` answers all of your customers at once, each with their limits, the devices they have open and what they used this month.

An open past a limit is refused with a `429`: `owner_devices_reached` or `owner_minutes_used`. A customer with fewer minutes left than the device may last gets those. `getUsage` counts this calendar month (UTC) unless `from` and `to` say otherwise.

## Cut a person off

`await device.revoke(person)` closes the person's screens and lets them in no more for as long as that device lives, a page loaded again included. Another device is a new decision of yours.

A person let in without `control: true` watches: they see the screen, and touch nothing.

## Drive it from code

`device.call` asks the device for one thing by its name, each one typed: a tap, the screen as a list of elements, a picture, a recording, a push message, a place.

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });
const device = await palbase.sim.device("dev_1");

const { elements } = await device.call("device.observe", {});
console.log(elements);
await device.call("device.act", { kind: "tap", target: { label: "Pay" } });
```

An element is reached by its `ref` in that reading, its `label` or its `identifier`. A dialog over the app or the page is in `systemDialog`: its words, and its buttons and fields as `elements` with a `ref` each. Answer it before anything under it.

| A refusal's `code` | What to do |
|---|---|
| `target_not_found` | Read the screen again: that element is gone |
| `ownership_changed` | A person is using it. Ask again when they are done, or take it over with `control.request` |
| `outcome_uncertain`, `timeout` | It may have been done. Read the screen before you do it again |
| `unsupported_capability` | This device cannot do it. `device.call("capabilities.get", {})` says what it can |
| `device_over` | The device is closed |

## Give it to an AI agent

`simulatorTools` are the tools an agent drives a device with, ready for any model that calls tools. Hand what the model calls to the device:

```ts
import { createServer, simulatorTools } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

/** What your model is offered. */
export const tools = simulatorTools.map(({ name, description, inputSchema }) => ({ name, description, input_schema: inputSchema }));

/** What it is answered. */
export async function answer(deviceId: string, name: string, input: Record<string, unknown>) {
  const device = await palbase.sim.device(deviceId);
  return device.call("tools.call", { name, input });
}
```

`device.call("tools.list", {})` lists one device's own, without what it cannot do.

When people watch the device your agent drives, say that it starts and that it is done:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });
const device = await palbase.sim.device("dev_1");

await device.call("control.request", {});
// … what the agent does
await device.call("control.release", {});
```

In between, their screens say that an agent is using the device, with a button to take over. Whoever takes over holds it until they give it back or leave the page; the agent's touches are refused meanwhile, with `ownership_changed`.

## Record it

An iPhone and an Android device record their screen. A web device does not.

```ts
import { writeFile } from "node:fs/promises";
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });
const device = await palbase.sim.device("dev_1");

const { recording } = await device.call("recording.start", {});
// … what is worth seeing …
await device.call("recording.stop", { recording });

const { segments } = await device.call("recording.get", { recording });
for (const [i, { piece }] of segments.entries()) await writeFile(`part-${i + 1}.mp4`, await device.read(recording, piece));
await device.close();
```

A recording is a row of short MP4 files. Read them before you close the device: they go with it.

## Events

| Event | When |
|---|---|
| `sim.device.queued`, `sim.device.preparing`, `sim.device.ready` | The device moved on |
| `sim.device.ended`, `sim.device.failed` | It is over. Its `end_reason` or `failure` says why |
| `sim.package.checking`, `sim.package.ready`, `sim.package.refused` | A build is made one a device opens, can be opened, or cannot |

They arrive at [your webhooks](https://palbase.studio/docs/server/webhooks) and at `@On` handlers of [a backend](https://palbase.studio/docs/backend/hooks).

## A customer's own Mac

A customer can add their own Mac, and you open devices there for that customer alone. `palbase.sim.inviteMachine({ body: { owner: "acme" } })` answers a code one machine joins with, once. The program that joins is part of your own Mac app: write to us for it. Those devices are not counted in the customer's minutes.

That Mac fetches no package. Your Mac app hands it the build, it answers a digest, and your server opens the device with that digest:

```ts
import { createServer } from "palbase/server";

const palbase = createServer({ url: process.env.PALBASE_URL!, secretKey: process.env.PALBASE_SECRET_KEY! });

export async function openOnTheirMac(owner: string, machine: string, sha256: string) {
  return palbase.sim.open({ platform: "ios", owner, machine, build: { sha256 } });
}
```

A browser there opens a web build the same way, at the `site` or the `address` you name. It also opens a server the customer runs on that Mac, once your Mac app has allowed it: `open({ platform: "web", owner, machine, address: "http://localhost:5173" })`. That page is the customer's: what your server asks of the device is refused unless your Mac app let agents in.

`palbase.sim.listModels({ query: { machine, owner } })` lists what that Mac can open, and `requires: ["camera.image"]` keeps the ones that can do what you need.

With a `profile` name a device is kept there: opened again under it, what was on it is still there. `getProfileScope()` answers what your Mac app names that device by, so it can hand over a build for it alone; open that one with `build: { sha256, bound: true }`. Ask for it before each open.

`deleteProfile()` erases a kept device, and `removeMachine()` takes the Mac out with all it kept. Both answer at once. A Mac that is away does its part when it is back.

## Next

- [Packages](https://palbase.studio/docs/simulators/packages): the builds your devices open
- [Share links](https://palbase.studio/docs/simulators/share-links): a build or a device opened to someone with no account
- [On the web](https://palbase.studio/docs/web/simulators), [in an iOS app](https://palbase.studio/docs/ios/simulators), [in an Android app](https://palbase.studio/docs/android/simulators)
