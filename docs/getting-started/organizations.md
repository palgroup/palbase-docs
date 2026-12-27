> The full documentation index: https://palbase.studio/llms.txt

# Organizations

Studio has three levels. An **organization** is a team: its people and their roles, its access tokens and its audit log. A **project** is an app, in one organization. An **environment** is what runs: each one a Palbase project of its own, with its own address, keys, users, files, machines and databases, and nothing shared with another.

```text
Organization      its members and their roles, access tokens, the audit log
└── Project       an app
    └── Environment   main, staging, a developer's own: address, keys,
                      users, files, flags, machines, databases
```

Everyone in an organization reaches every project and environment of it, at their role in the organization. There is no role per project or per environment.

## Organizations

Before your first project, Studio asks you to create your organization, and you are its **owner**. Any account makes more:

```sh
palbase orgs:create "Acme"
palbase orgs:list                 # your organizations and your role in each
```

An organization's **Projects** page lists its projects, and an admin renames it under **General**.

## Projects and environments

An admin creates a project, in Studio (**New project**) or from the CLI; it opens with its first environment:

```sh
palbase projects:create shop --org acme            # its first environment, main, and its keys
palbase envs:create staging -P shop                # a second environment
palbase envs:create staging -P shop --from main    # opened with main's module settings
```

- **The first environment's slug is `main`**, whatever it is called on screen: it is the project's production one, and a CLI change to it asks for confirmation.
- **Another environment's slug** starts with a letter and continues with up to 38 letters, digits or hyphens; `local` is not one. An environment's name on screen can change; its slug never does.
- **`--from`** opens the new environment with another's module settings: secrets by name, not by value. Machines, databases and sites are not copied: they are the project's, each bound to one environment ([Machines](https://palbase.studio/docs/machines/overview#the-projects-machines-and-the-environment-each-is-bound-to)). Make one bound to the new environment (`palbase machines:create -E staging`), or move one there (`palbase machines:move api --to staging`).

Each environment has its own address and keys ([Introduction](https://palbase.studio/docs/getting-started/introduction#the-keys)); what it uses is part of its project's month, whose plan and free quota its environments share ([Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits)).

### Maintenance and allowed origins

Two settings of an environment decide who its address answers. An owner or an admin of the organization sets them with Studio's API: `GET /v1/environments/{ref}/traffic` reads them (any member), `PATCH /v1/environments/{ref}/traffic` changes what it is given (an admin, in person or with an admin access token). Palbase's own environment has neither.

```sh
curl -X PATCH "https://palbase.studio/v1/environments/$REF/traffic" \
  -H "Authorization: Bearer $PALBASE_TOKEN" -H "Content-Type: application/json" \
  -d '{"maintenance": true, "cors_origins": ["https://app.example.com", "http://localhost:5173"]}'
# {"maintenance":true,"cors_origins":["https://app.example.com","http://localhost:5173"]}
```

- **Maintenance** is off until you turn it on. While it is on, the environment answers its app's own calls `503` with `{"error": "maintenance"}` and `Retry-After: 60`: calls with its keys, with its users' access tokens, and the pages and files a browser opens without a key. Your own calls go on, so you can work on it: Studio's pages and **Try it**, the CLI, environment tokens and organization access tokens. So do the reports of what already happened elsewhere: payment and store webhooks, message delivery reports, a payer coming back from their bank. A trigger's webhook (`POST /ai/triggers/{id}/hook`) waits with the app. It takes effect within seconds of the change, and ends the same way.
- **Allowed origins** (`cors_origins`) are the websites a browser may call the environment from. None, the default, is any website ([Calling the project from a browser](https://palbase.studio/docs/web/overview#calling-the-project-from-a-browser)). Each is an origin as a browser sends it: `https://` and a host, with a port when it is not 443, and no path; `http://` only for `localhost` or a loopback address; no wildcard; up to 20. Studio's own origin is always allowed, so its pages keep working. `[]` allows any website again.

Both are written to the organization's audit log.

An admin deletes an environment under its **Settings › Danger zone**, or with `palbase envs:delete <slug>`; deleting a project, under its **Settings › Delete project** or with `palbase projects:delete <project>`, deletes every environment of it. An environment's users, files, flags, keys and secrets go with it, and its machines and databases are deleted too. Subscriptions you sell through your own Stripe or iyzico account go on charging: [end them first](https://palbase.studio/docs/palpay/overview#a-customers-own-data).

## Members and invitations

An organization's **Members** page lists its people, each with their role and when they joined; its admins also see the invitations still open.

An admin invites someone by email, as an **admin** or a **member** (member unless said), with **Add member** or from the CLI:

```sh
palbase orgs:members:invite ada@example.com --role admin --org acme
palbase orgs:members:list --org acme
palbase orgs:members:remove ada@example.com --org acme   # a member, or an invitation still open
```

- **Accepting.** The invited person signs in to Studio with the email the invitation names, and accepts it there. The email must be verified: an account whose address is not is refused (`403 email_not_verified`). An invitation does not expire; it waits until it is taken or withdrawn.
- **Inviting again** keeps the invitation, with the new role and the new inviter.
- **The mail.** An invitation is mailed from Palbase when the inviter's own email is verified. An address gets one invitation mail a day from an organization and five a day from all of them together; past that the invitation still waits for it in Studio, unmailed.
- **How many.** An inviter makes 20 invitations an hour and 100 a day, and an organization 20 an hour, however many admins it has (`429` with `Retry-After`).

A member leaves an organization with `palbase orgs:members:remove` and their own email. An admin takes away a member or an admin; only an owner takes away an owner. The organization's last owner stays: make another owner first (`409 last_owner`).

A person who leaves, or is taken away, takes with them what they held at the organization's environments: the CLI's keys they were given, and the access tokens they made.

- **Owners hear of every new role.** When someone — or an access token — is given a role in one of the organization's environments, or a higher one, each owner is mailed: who, which role, which environments, when. An owner whose own owner role is taken is mailed too. The same person and role is mailed to an owner once a day for an environment, the environments it came in named in one mail. The mail comes from Palbase's platform itself, not from Studio, to the address the owner signs in with: if you did not expect it, take the person away under **Members** and write to security@pallasite.net.

## Roles

| | Member | Admin | Owner |
|---|:---:|:---:|:---:|
| Open every project and environment, and read its screens: users, files, flags, logs, usage, machines and their builds | ✓ | ✓ | ✓ |
| See which secrets there are and their versions, and the API keys by their last characters | ✓ | ✓ | ✓ |
| Read with a module's questions that change nothing: a funnel, a retention table, the database's read-only SQL console, a machine's `GET` from **Try it** | ✓ | ✓ | ✓ |
| Change anything in an environment: settings, users, flags, files, templates, machines, databases, secrets | | ✓ | ✓ |
| Read a secret's value, a task's payload, a coupon's one-time codes | | ✓ | ✓ |
| Make and revoke API keys; take a CLI key (`palbase env:pull`, `palbase run`); mint environment tokens | | ✓ | ✓ |
| Create, rename and delete projects and environments | | ✓ | ✓ |
| Invite and take away members and admins; withdraw invitations; rename the organization | | ✓ | ✓ |
| Manage access tokens; read the audit log | | ✓ | ✓ |
| Make or unmake an owner; take away an owner | | | ✓ |

A member's change to an environment is refused with `403 console_role_required`, and the refusal is kept in the audit log. In Studio, an owner changes a member's role from the **Members** list.

A role is read on every request: a member made less than an admin keeps none of the CLI keys they had at the organization's environments, and the admin tokens they made stop working at once. An access token acts at its role, member or admin and never owner, and no more than its maker's role now ([Access Tokens](https://palbase.studio/docs/getting-started/access-tokens)).

## Your Studio account

**Account security**, in the account menu at the top right, is your own account's:

- **Two-factor authentication**: a second step when you sign in, with an authenticator app or by SMS, and **recovery codes** for when you have neither. They are shown once: keep them where you keep passwords.
- **Passkeys**: sign in with this device's fingerprint, face or screen lock, or a security key, instead of a password. Add one, rename it, or remove it.
- **Connected accounts**: sign in with Google or GitHub, when Studio offers them. The last way you sign in cannot be removed: add a password or a passkey first.

A change to how you sign in needs a sign-in from the last five minutes; an older one is asked to sign in again first. Turning off a second factor asks for your current password.

The CLI signs in as you, and holds a session of yours ([CLI](https://palbase.studio/docs/cli/overview#signing-in)).

## The audit log

An organization's **Audit log** says who changed what at its environments, newest first: the change, the environment, who made it — a member by their email, an access token or an environment token by its name — the method and path, and the status it was answered. It holds every change made through Studio, the CLI and tokens; a change refused for its role; and every read of a secret's value. The path is kept without its query and the body not at all, since what was sent can hold a secret. Plain reads are not kept.

Its admins read it in Studio, or from the CLI:

```sh
palbase orgs:audit --org acme --limit 100
```

A module keeps a change made through Studio as Studio's: the audit log is where whose it was is kept. See [`palbase orgs:audit`](https://palbase.studio/docs/cli/reference#palbase-orgsaudit).

## Related

- [Access Tokens](https://palbase.studio/docs/getting-started/access-tokens) — for CI and agents, at a role of the organization
- [Usage & Limits](https://palbase.studio/docs/getting-started/usage-and-limits) — what each project, and each environment of it, uses
- [CLI](https://palbase.studio/docs/cli/overview) — signing in, and choosing an environment
- [CLI reference](https://palbase.studio/docs/cli/reference#orgs) — `orgs`, `projects` and `envs`
