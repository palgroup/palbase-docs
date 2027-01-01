> The full documentation index: https://palbase.studio/llms.txt

# Pipelines

A repository says what to run in its **workflows**, the `.yml` files in its `.palbase/workflows` folder. Every push, pull request or schedule that a workflow names starts a **run** of it: its **jobs** each get a clean machine of their own, your commands run there, and the machine is gone when they end. What the commands do is up to you: test, build, package, sign, upload, deploy.

## Quick example

```yaml
# .palbase/workflows/ship.yml
version: 1
name: Ship

on:
  push: { branches: [main] }
  pull_request:

jobs:
  test:
    runner: linux
    cache:
      paths: [~/.npm]
      key: [package-lock.json]
    steps:
      - npm ci
      - npm test

  release:
    runner: linux
    needs: [test]
    only:
      push: { branches: [main] }
    secrets: [NPM_TOKEN]
    steps:
      - npm ci
      - name: Publish
        run: |
          echo "//registry.npmjs.org/:_authToken=$NPM_TOKEN" > ~/.npmrc
          npm publish
```

Connect the repository to an environment, and give the environment the secret the workflow names:

```sh
palbase github:connect                                          # once: the project's link to GitHub
palbase workflows:connect acme/shop                             # listen to this repository
printf %s "$NPM_TOKEN" | palbase secrets:set NPM_TOKEN --pipelines
```

From then on a push runs the workflows **as that commit has them**. Each job shows on the commit in GitHub as a check, `Ship / test`, and a file that cannot be read shows there too, with every problem at its line.

## Start from one of these

`palbase workflows:init` puts a workflow in your repository for you to change. Studio shows the same ones under **Cloud › Pipelines › Workflows to start from**.

| | What it does |
|---|---|
| `palbase workflows:init test` | Tests every pull request, and `main` at every push |
| `palbase workflows:init site` | Tests and builds a site, and puts it live at every push to `main` |
| `palbase workflows:init backend` | Tests a backend against a Postgres of its own before its machine deploys it |
| `palbase workflows:init iphone` | Builds an iPhone app and sends it to TestFlight |
| `palbase workflows:init android` | Builds an Android app and sends it to Google Play's internal testers |
| `palbase workflows:init mac-app` | Builds a Mac app for each version tag, has Apple notarize it and puts it up for download |

The comment each one opens with says what it needs before its first run. None of them asks for a secret: what they deliver goes out with [a key to the project](#a-key-to-the-project) that is the job's alone, and Palbase signs the apps.

## More than one workflow

Each file is a workflow with triggers, inputs and jobs of its own, such as `test.yml`, `release.yml` and `nightly.yml`. An event starts one run for each workflow that names it, and they run side by side. A file with a mistake in it stops nothing but itself.

A workflow is known by its file's name. `name` is what Studio and GitHub show, and without it that is the file's name without its ending. Where a repository has more than one, a command names the one it is about:

```sh
palbase workflows:run release.yml
palbase workflows:runs --workflow test.yml
```

Runs are numbered across the repository. `newest_only` stops the older runs of its own workflow alone, and a `lock` holds across all of them.

## Try it before you push

```sh
palbase workflows:try --follow          # every job that has no `only`
palbase workflows:try test --follow     # this job, and those it needs
```

With more than one workflow, its file comes first: `palbase workflows:try test.yml`.

`workflows:try` runs what is on your computer: the newest commit GitHub has, with your unpushed commits, your uncommitted changes and your new files on top of it. It commits, stages and pushes nothing, and it sends no file that `.gitignore` leaves out. What differs may be 1 MiB once compressed.

A trial takes `--input` as a run does. It is given **none of the project's secrets**, because its steps are whatever is on that computer. It reads the branch's cache and does not change it, and it writes nothing on the commit. `PALBASE_TRIAL` is `true` in its steps, for a step that should stay quiet:

```yaml
- '[ "$PALBASE_TRIAL" = true ] || ./scripts/notify.sh'
```

## What starts a run

| `on` | What it means |
|---|---|
| `push` | A push to a branch. `branches`, `tags` and `paths` narrow it; without any of them it is every branch and no tag. |
| `pull_request` | A pull request opened, pushed to, or marked as ready. `branches` are the ones it asks to be merged into; `paths` are the files it changes. `drafts: false` waits until it is no longer a draft. |
| `merge_group` | GitHub's merge queue asks whether a change may go in: [The merge queue](#the-merge-queue). |
| `comment` | A comment on a pull request that begins with one of `commands`: [A command in a pull request](#a-command-in-a-pull-request). |
| `schedule` | Cron expressions in UTC, read from the default branch's workflows: `schedule: ["0 6 * * *"]`. |
| `workflow_run` | The end of another workflow's run: [One workflow after another](#one-workflow-after-another). |

`*` in a name is anything within one part of it, and `**` is anything at all: `release/*`, `src/**`. A push whose newest commit has `[skip ci]` in its message starts nothing. Every workflow can also be [started by hand](#starting-a-run-by-hand), and one without `on` is started no other way.

`only` keeps one job to some of the runs, and a job whose `only` does not match is left out, together with the jobs that need it. It takes the same `push`, `pull_request`, `merge_group` and `comment`, and two more:

| `only` | When the job runs |
|---|---|
| `push`, `pull_request`, `merge_group`, `comment` | On those events, narrowed as under `on`. A run started by hand or by the clock counts as a push to its branch. |
| `schedule` | In the runs a schedule starts, and in no push's. |
| `manual` | When it is named in a run started by hand, and never by itself. `branches` narrow where: `manual: { branches: [main] }`. |

`newest_only: pull_request` stops a pull request's older runs when it is pushed to again. `push` does the same for each branch; name both as a list.

`lock` beside `jobs` lets a workflow's runs go **one at a time**, each from its first job to its last. A release that has begun is finished, and never stopped halfway:

```yaml
on:
  push: { branches: [main] }

lock: release

jobs:
  build:
    runner: mac
    steps: [./scripts/build.sh]
    artifacts: [build/Notes.dmg]
  publish:
    runner: linux
    needs: [build]
    steps: [./scripts/publish.sh]
```

The runs of every workflow of the repository that names the same lock take turns, in their order. Of the pushes that wait only the newest is run: a later push to the branch takes the place of the one that has not begun. A run of a tag or one started by hand waits its turn and gives it up to nobody.

With `lock: { name: release, newest_only: true }` they do too: of all this workflow's runs that wait for the lock, however each was started, the newest alone is left. It is for work whose last word is the only one that counts, such as a sync a program asks for many times an hour. What has begun is finished here as well.

### The merge queue

A repository with GitHub's merge queue tests each change on the branch as it will be, before it goes in. A workflow that names `merge_group` runs for that, and its checks are the ones the queue waits for:

```yaml
on:
  pull_request:
  merge_group: { branches: [main] }      # the branch the queue is for
```

A run of the queue is of what is not merged yet. It is not a release, so in a production environment its jobs with a [key to the project](#a-key-to-the-project) are held, and no `workflow_run` follows it. Keep releases to `push`, which comes once the change is in. When GitHub takes a change out of the queue, its runs that go on are cancelled.

### A command in a pull request

```yaml
# .palbase/workflows/preview.yml
on:
  comment: { commands: [/preview] }

jobs:
  preview:
    runner: linux
    steps:
      - ./scripts/preview.sh "$PALBASE_PULL_REQUEST" "$PALBASE_COMMENT"
```

`/preview` at the start of a comment runs this at the pull request's newest commit, and the whole comment is in `PALBASE_COMMENT`, up to 8 KiB. Only the comments of those who may push to the repository are commands. On a pull request from a fork such a comment also lets its code run, without secrets as ever.

### Starting a run by hand

```sh
palbase workflows:run --branch main           # what a push to main would run
palbase workflows:run undo --branch main      # this job, and those it needs
palbase workflows:run release.yml undo        # the same, where there is more than one workflow
```

In Studio it is **Cloud › Pipelines › Run**, with the workflows, jobs and values of the branch you choose.

While machines are short, a run that has begun is finished before another begins. Of those that have not, one somebody started, a pull request's and a merge queue's go before a push's, and a push's before a scheduled one. `--background` says that nobody waits for this one either. None is passed over for long: an hour's wait makes up for all of it.

A run can ask for values. The workflow names them under `inputs`, and a job takes the ones it lists, as variables of its steps:

```yaml
on:
  push: { branches: [main] }

inputs:
  COMMIT:
    about: What to go back to.
  TARGET:
    default: staging
  PASSWORD:
    secret: true

jobs:
  test:
    runner: linux
    steps: [npm ci, npm test]

  undo:
    runner: linux
    only: manual
    inputs: [COMMIT, TARGET, PASSWORD]
    steps:
      - ./scripts/undo.sh "$TARGET" "$COMMIT"
```

```sh
printf %s "$PASSWORD" | palbase workflows:run undo --input COMMIT=4f1c2ab --input PASSWORD
```

- A push gives no values, so an input without a `default` is for jobs that start by hand alone (`only: manual`). A run that leaves one out is refused before it starts, and the refusal names it.
- A `secret` input has no default. The command reads it from its standard input, because the shell keeps what is typed on its line. It is masked in the log, shown to nobody, and forgotten once the run ends: a job that took one is not run again with `workflows:retry`, but started anew.
- An input's name is written as a variable's, in capitals. A workflow has 32 at most, a value is 8 KiB at most, and all of a run's are 64 KiB.

### A workflow you send

A workflow need not be in a repository. A program that makes workflows for its users sends one with the request, and the run is like any other:

```sh
jq -n --rawfile text build.yml '{workflow: "build.yml", text: $text, inputs: {WORKSPACE: "ws_1a2b"}}' |
  curl -fsS "https://<ref>.palbase.studio/pipelines/repositories/project/runs" \
    -H "apikey: $PALBASE_SECRET_KEY" -H "content-type: application/json" --data-binary @-
```

`workflow` is what the run is listed by. `project` stands where a repository's id does, for the runs that are of none. Such a project needs no repository connected. Its runs are listed, followed, cancelled and run again at the same address.

A job of such a run starts in an empty folder and brings its own files, with [a key to the project](#a-key-to-the-project). Here they come from a [workspace](https://palbase.studio/docs/backend/workspaces):

```yaml
version: 1
name: Build

inputs:
  WORKSPACE:
    about: The id of the workspace the code is in.

jobs:
  build:
    runner: linux
    inputs: [WORKSPACE]
    permissions: { palbase: [workspaces:read] }
    steps:
      - |
        curl -fsSL https://get.palbase.studio/agent/install.sh | sh
        workspace="$PALBASE_URL/workspaces/$WORKSPACE" key="Authorization: Bearer $PALBASE_TOKEN"
        seq=$(curl -fsS "$workspace" -H "$key" | jq .seq)
        curl -fsS "$workspace/tokens" -H "$key" -d '{"access":"ro"}' > "$HOME/key.json"
        jq -j .token "$HOME/key.json" > "$HOME/key" && chmod 600 "$HOME/key"
        ~/.local/bin/palbase-agent workspace sync --url "$(jq -r .sync_url "$HOME/key.json")" --token-file "$HOME/key" --wait "$seq" .
      - npm ci
      - npm run build
    artifacts: [dist]
```

Sent to a connected repository's id instead, with `branch`, the workflow runs on that branch's code (`sha` for one commit of it). In both:

- Whoever sends it is the project's admin or holds its secret key, and has let its jobs go to production by sending it. Run again with `workflows:retry`, such a job is held until somebody lets it.
- It names no `secrets`, because a secret is never read back: give a job what it needs as a `secret` input. It is given no token that writes to the repository either.
- It has the repository's caches to read and leaves them as they are. A run of no repository keeps the project's own, under `cache` without a `key`.
- A workflow it [calls](#a-workflow-another-one-calls) is sent beside it, `"called": {"build.yml": "…"}`. With a repository, one that is not sent is read from the commit.
- Nothing is written on a commit, and no [`workflow_run`](#one-workflow-after-another) follows it.

### One workflow after another

A workflow can start when a run of another ends:

```yaml
# .palbase/workflows/release.yml
on:
  workflow_run:
    workflows: [test.yml]
    branches: [main]

jobs:
  release:
    runner: linux
    steps:
      - ./scripts/release.sh "$PALBASE_SHA"
```

| Under `workflow_run` | What it is |
|---|---|
| `workflows` | The workflows it follows, by their files or their names. |
| `when` | How the run ended: `success` (the default), `failure` or `always`. |
| `branches`, `tags` | The branches and tags whose runs it follows. Without either it is every branch and no tag, as under `push`. |
| `pull_requests` | `true` follows the runs of pull requests too. Without it they start nothing. |

The run that starts has the **commit, branch and tag of the one that ended**, so it releases what was tested and not what main has by then. A stranger's pull request leads to runs without secrets here too. Its steps read what they follow in `PALBASE_AFTER_WORKFLOW`, `PALBASE_AFTER_RESULT`, `PALBASE_AFTER_RUN_NUMBER` and `PALBASE_AFTER_RUN_ID`.

At most three runs follow one another, and a trial is not followed. A workflow that names one the repository does not have shows as a problem on the push.

### A workflow another one calls

What several workflows do the same way is written once, in a file of its own, and a job calls it:

```yaml
# .palbase/workflows/build-app.yml
version: 1

inputs:
  APP:
  CHANNEL: { default: beta }

jobs:
  build:
    runner: mac
    inputs: [APP, CHANNEL]
    steps: ['./scripts/build.sh "$APP" "$CHANNEL"']
    artifacts: [build]
    outputs: [VERSION]
  check:
    runner: linux
    needs: [build]
    steps: [./scripts/check.sh build]
```

```yaml
# .palbase/workflows/release.yml
jobs:
  plan:
    runner: linux
    outputs: [CHANNEL]
    steps: ['./scripts/plan.sh >> "$PALBASE_OUTPUT"']
  notes:
    workflow: build-app.yml
    needs: [plan]
    with:
      APP: notes
      CHANNEL: { from: needs.plan.outputs.CHANNEL }
  tell:
    runner: linux
    needs: [notes]
    steps: ['./scripts/tell.sh "$NEEDS_NOTES_VERSION"']
```

The jobs of the called workflow are jobs of this run, `notes / build` and `notes / check`, each on a machine of its own.

- A job that calls has `workflow`, `with`, `needs`, `when`, `if` and `only`, and nothing of a machine. The called workflow's first jobs wait for what it needs and start with its artifacts.
- `with` gives the called workflow's `inputs`: a text, or `from` an input (`inputs.CHANNEL`) or what a job before it left. An input without a `default` has to be given. A `secret` input takes a secret input of the same name, `{ from: inputs.PASSWORD }`. Nothing else of the calling workflow reaches it, its `env` among that.
- To the jobs that need it the call is one job. It fails when a job in it does, and its outputs are those of all its jobs, so no two of them leave the same name.
- The called file is the commit's own, as the calling one is. Its `on` and `newest_only` say nothing here, and a `lock` beside its `jobs` is refused: give it to the jobs that need it.
- A called workflow may call others, and all their jobs count towards the run's 64. `palbase workflows:run release.yml notes/build` names one of them.

## A job

| Field | What it is |
|---|---|
| `runner` | The machine, by its size: `linux`, `linux-4`, `linux-8`, `linux-16`, `linux-kvm`, `linux-arm` or `mac`. [The machine](#the-machine) says what each has and costs. |
| `steps` | What runs, in order. A step is a command, or `run` with `name`, `dir`, `env`, `secrets` and `when`. |
| `needs` | The jobs that come before it. Jobs that do not need each other run side by side. |
| `when` | What the jobs it needs came to: `success` (the default), `failure` or `always`. |
| `if` | A [condition](#a-job-that-depends-on-what-came-before) on their values, the inputs and the event. |
| `only` | The runs this job is in: [What starts a run](#what-starts-a-run). |
| `env` | Variables of its steps. The workflow has an `env` of its own, for every job. |
| `secrets` | The names of the secrets its steps are given. [A step can have its own](#a-secret-for-one-step). |
| `inputs` | The names of the values it takes from a [run started by hand](#starting-a-run-by-hand). |
| `permissions` | What its steps may do in the project, in another cloud and in the repository: [A key to the project](#a-key-to-the-project), [Another cloud](#another-cloud-without-a-secret), [A token for the repository](#a-token-for-the-repository). |
| `image` | A container image its steps run in, in place of the machine itself. On Linux only. |
| `services` | Databases and the like, started before the first step. On Linux only. |
| `matrix` | Runs the job once for each combination of values, written here or [left by a job](#a-matrix). |
| `approval` | `true` holds the job in every run until [one of you lets it go](#a-job-that-waits-for-one-of-you). |
| `cache` | Folders kept between runs. |
| `outputs` | The names of the values it leaves to the jobs that need it. |
| `artifacts` | Files kept when the job ends, and given to the jobs that need it. |
| `timeout` | From `1m` to `6h`; an hour when left out. |
| `lock` | A name shared by jobs that must never run at the same time, in any run. For whole runs, name it [beside `jobs`](#what-starts-a-run). |
| `workflow`, `with` | [Another workflow](#a-workflow-another-one-calls) in the place of a machine and steps. |
| `history` | `true` checks out every commit, branch and tag, and not the run's commit alone. |

### The machine

Each job has a virtual machine of its own, made for it and gone with it. It reaches the internet, and neither another job nor anything of ours. Your user may use `sudo`.

| `runner` | CPUs | Memory | Disk | A minute | Free each month |
|---|---|---|---|---|---|
| `linux` | 2 | 8 GiB | 20 GiB | $0.006 | 500 minutes |
| `linux-4` | 4 | 16 GiB | 100 GiB | $0.012 | |
| `linux-8` | 8 | 24 GiB | 200 GiB | $0.022 | |
| `linux-16` | 16 | 56 GiB | 300 GiB | $0.042 | |
| `linux-kvm` | 4 | 16 GiB | 100 GiB | $0.012 | |
| `linux-arm` | 4 of an ARM64 processor | 8 GiB | about 23 GB free | $0.008 | |
| `mac` | 6 of an M4 Pro | 12 GiB | about 20 GB free | $0.062 | 100 minutes |

What a job on `linux`, `linux-4`, `linux-8` or `linux-16` sends to the internet is part of [the project's traffic](https://palbase.studio/docs/machines/overview#reaching-the-internet): on Free 5 GB a month go at full speed and what is past them at about 256 kbit/s, and on Pay as you go it is $0.126 a GiB past the 5 GB. What a job fetches is not counted.

The `mac`, `linux-arm` and `linux-kvm` machines are few, and not open to every organization yet: where they are not, a job that asks for one fails and says so. [Tell us](https://palbase.studio/docs/support/overview) that you need one.

A job is counted to the second, from when its machine begins it until it ends. Waiting for a machine costs nothing. The free minutes are the project's, all its environments together. On Free, a runner whose minutes are used up starts no job until the month turns, and the Linux machines without free minutes are for Pay as you go. A job that may not start ends at once and says why; one that is running goes on to its end.

A **Linux** machine runs Ubuntu 24.04. Docker, with Buildx and Compose, is running. It takes a public image of Docker Hub from Google's copy of the Hub where that has it, which leaves the Hub's own limit on pulls to the rest. A job can run a command shut off from the rest of the machine too, with `bubblewrap`, which `apt-get` installs. Git is there in its newest release, with a C toolchain, `jq`, `shellcheck`, and the Postgres, MySQL, Redis and SQLite clients. `linux-arm` is the same machine on an ARM64 processor, for images and programs that are to run on one: what it builds is `linux/arm64` without emulation. `linux-kvm` is `linux-4` with `/dev/kvm`: a job there runs virtual machines of its own at the processor's speed, an Android emulator among them. It takes about a minute to start.

An **Android app** is built on Linux, on any machine but `linux-arm`: Google has no build tools for that one. `ANDROID_HOME` is set and the SDK's licence is accepted, so `./gradlew bundleRelease` fetches the platform and the build tools your project names, and the NDK if it names one. A step that needs another package takes it with `$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager`. [This workflow](https://palbase.studio/docs/distribution/overview#in-pipelines) builds an iPhone app and an Android app and sends both to their testers.

A **Mac** runs macOS 27 on Apple silicon, logged in, with Xcode 27, Metal's compiler and the iPhone and iPad simulators, Homebrew, CocoaPods, fastlane, SwiftLint, SwiftFormat, XcodeGen and xcbeautify. A Mac app's own UI tests run there as an iPhone app's do, and AppleScript may drive another app, such as Finder. It runs no containers.

Both have Git, Node, npm, pnpm, Yarn, Go, Java, Bun and `uv`. Another version of one is fetched when the repository names it: `.nvmrc`, the `packageManager` of `package.json`, `go.mod`, `.python-version`, `.tool-versions` and `mise.toml` are read. A step adds what neither has, `mise use --global rust@stable` for one.

```yaml
app:
  runner: mac
  secrets: [CERTIFICATE_P12, CERTIFICATE_PASSWORD, NOTARY_KEY, NOTARY_KEY_ID, NOTARY_ISSUER]
  steps:
    - xcodebuild test -scheme Notes -destination 'platform=iOS Simulator,name=iPhone 18 Pro'
    - ./scripts/import-certificate.sh
    - ./scripts/build-mac-app.sh
    - ./scripts/notarize.sh
  artifacts: [build/Notes.dmg]
```

A Mac has no certificate until a step puts yours in a keychain, and that keychain goes with the machine. A Mac app you give out from the web needs none: [App Distribution](https://palbase.studio/docs/distribution/mac-apps) signs it, has Apple notarize it, and keeps the address it is downloaded from.

Xcode 26.6 is there beside Xcode 27, for a release that has to be built with it. A job chooses it by its path:

```yaml
release:
  runner: mac
  env: { DEVELOPER_DIR: /Applications/Xcode_26.6.app/Contents/Developer }
  steps: [./scripts/archive.sh]
```

It builds and archives for the iPhone and the Mac, and runs a Mac's tests. Tests in a simulator run with Xcode 27, which has the phones of iOS 26.5 and iOS 27 both: `name=iPhone 17,OS=26.5`.

### Steps

Each step is a script of its own, run by `bash` and stopped at its first command that fails. A step that fails ends the job, except for the steps after it that say otherwise:

```yaml
steps:
  - npm test
  - name: Keep what the browser saw
    when: failure          # success (the default), failure or always
    run: ./scripts/collect-screenshots.sh
```

A step leaves a variable to the ones after it by writing `NAME=value` to the file `$PALBASE_ENV`, and a folder for their `PATH` by writing it to `$PALBASE_PATH`:

```sh
echo "VERSION=$(git describe --tags)" >> "$PALBASE_ENV"
```

A name that begins with `PALBASE_` is the platform's and fails the step. Your own program that reads such a name takes it in the command: `PALBASE_NODES=/usr/bin/node node smoke.js`.

Every step is also told what it runs for:

| Variable | What it holds |
|---|---|
| `CI`, `PALBASE_PIPELINES` | `true` |
| `PALBASE_URL` | The project's address in this environment, `https://<ref>.palbase.studio` |
| `PALBASE_REPOSITORY`, `PALBASE_SHA` | `acme/shop`, and the commit |
| `PALBASE_BASE_SHA` | The commit the change is on: the branch's before the push, the pull request's base, or the one before it in the merge queue. A new branch, a tag, a schedule and a run that is asked for have none. |
| `PALBASE_WORKFLOW` | The workflow's name |
| `PALBASE_EVENT` | `push`, `pull_request`, `merge_group`, `comment`, `schedule`, `manual` or `workflow_run` |
| `PALBASE_BRANCH`, `PALBASE_TAG` | The branch or the tag. A pull request's branch is the one it goes into. |
| `PALBASE_PULL_REQUEST` | The pull request's number |
| `PALBASE_COMMENT` | The comment that started the run |
| `PALBASE_RUN_NUMBER`, `PALBASE_RUN_ID`, `PALBASE_JOB` | The run and the job |
| `PALBASE_TRIAL` | `true` in a trial |

### Services

```yaml
test:
  runner: linux
  services:
    postgres:
      image: postgres:16
      env: { POSTGRES_PASSWORD: test }
      ready: pg_isready -U postgres
  env:
    DATABASE_URL: postgres://postgres:test@localhost:5432/postgres
  steps:
    - npm ci
    - npm test
```

A service answers at `localhost` and at its own name. The first step waits until `ready` succeeds, or without it until the image's own health check does.

### A matrix

```yaml
test:
  runner: linux
  matrix:
    node: [22, 24]
    database: [postgres, mysql]
  steps:
    - mise use --global node@$MATRIX_NODE
    - npm ci
    - npm test
```

This is four jobs. Each value reaches the steps as `MATRIX_<NAME>`, in capitals. A run takes 64 jobs at most, each of a matrix's counted.

The values may come from a job before it, which knows them only as it runs, such as the packages a push changed:

```yaml
jobs:
  plan:
    runner: linux
    history: true
    outputs: [PACKAGES]
    steps:
      - echo "PACKAGES=$(./scripts/changed.sh "$PALBASE_BASE_SHA" | jq -Rnc '[inputs]')" >> "$PALBASE_OUTPUT"   # ["api","web"]
  test:
    runner: linux
    needs: [plan]
    matrix:
      package: { from: needs.plan.outputs.PACKAGES }
    steps:
      - npm test --workspace "$MATRIX_PACKAGE"
```

The value is a JSON list of texts, numbers or `true` and `false`. Of an empty list there is nothing to run, and the job is skipped. The job is one in the run until its values are there.

### A job that depends on what came before

A step leaves a value to later jobs by writing `NAME=value` to the file `$PALBASE_OUTPUT`. The job names the values it leaves under `outputs`, and a job that needs it can ask for them in its `if`:

```yaml
jobs:
  plan:
    runner: linux
    history: true
    outputs: [RELEASE, VERSION]
    steps:
      - ./scripts/plan.sh >> "$PALBASE_OUTPUT"     # RELEASE=yes and VERSION=1.4.0

  release:
    runner: mac
    needs: [plan]
    if: needs.plan.outputs.RELEASE == 'yes'
    steps:
      - ./scripts/release.sh "$NEEDS_PLAN_VERSION"

  tell:
    runner: linux
    needs: [release]
    when: always
    steps:
      - ./scripts/tell.sh "$NEEDS_RELEASE_RESULT"
```

A job's steps find each value of the jobs it needs in `NEEDS_<JOB>_<NAME>`, and how each ended in `NEEDS_<JOB>_RESULT`: `success`, `failure`, `cancelled` or `skipped`.

An `if` compares with `==` and `!=`, joins with `&&` and `||`, and takes `!` and parentheses. It can ask for these:

| Name | What it is |
|---|---|
| `needs.<job>.outputs.<NAME>` | A value that job left |
| `needs.<job>.result` | How that job ended |
| `inputs.<NAME>` | An input the job takes, if it is not a secret |
| `event`, `branch`, `tag` | What the run is for |

- A job whose `if` does not hold is **skipped**, and so are the jobs that need it, unless they have `when: always`. A skipped job does not fail the run.
- When a job fails, the ones that need it are skipped at once. `when: failure` runs a job only then, for an undo or a report, and `when: always` runs it either way.
- A cancelled run starts no more jobs, those with `when: always` included.
- A name the workflow does not have is a problem of the file, at its line, and not a condition that never holds.
- A value that holds a secret fails the step that writes it. A job leaves 32 values at most, 64 KiB together, and a job with a matrix leaves none.

### A job that waits for one of you

```yaml
  publish:
    runner: linux
    needs: [test]
    approval: true
    steps: [./scripts/publish.sh]
```

Once `test` has succeeded, `publish` is `held` until a member of the project lets it go, in Studio or with `palbase workflows:allow <run>`. The rest of the run goes on without it. It is so in every run, one you started yourself among them, and again when the job runs again. The run says who let it go. A job nobody lets go is cancelled after 30 days.

### Artifacts and caches

`artifacts` are the files a job is for: the package it built, a report. They are kept when it ends, a failed job's too, and a job that needs it starts with them at the same paths:

```yaml
build:
  runner: linux
  steps: [npm ci, npm run build]
  artifacts: [dist]
upload:
  runner: linux
  needs: [build]
  steps:
    - ls dist
```

Download them with `palbase workflows:artifacts <run> --job build --to dist.tar.gz`. In the archive, the repository's files are under `repository/` and those of the home folder (`~/`) under `home/`. They are kept for 13 days.

The job that needs them takes what is named under `artifacts` and nothing else: an archive that holds another file is refused, and so is one whose files are reached through a link: name them by the folder it leads to. A job that builds with other people's code can therefore not write over the scripts or the settings of the one that has your keys.

A `cache` only saves time, and a run never depends on it. Its `key` names the files that decide what it holds, such as a lockfile. While they are unchanged the cache is used as it is; once they change, the newest one is brought and a new one is kept when the job succeeds. A branch reads its own caches and the default branch's. Without a `key`, every run keeps a new one.

`read_only: true` brings the newest cache of the same `paths` and keeps none. One job can then fill what many read, such as a nightly build of the whole project for the tests of every push.

One archive holds 4 GiB at most, compressed. A project keeps 50 GB of artifacts and caches, and the oldest go first.

## Secrets

The jobs read a set of their own, `pipelines`, apart from the ones your machines start with. A job is given the secrets it names and no others, and one that names a secret the set does not have ends there and says which.

- **They are never read back.** Not by a person, nor by a key: a value is changed by setting it again.
- **They are masked in the log**, wherever a step prints one.
- **A stranger's pull request is given none.** A pull request from a fork waits until one of you reads it and lets it go with `palbase workflows:allow <run>`. It then runs without secrets and without the repository's caches.

### A secret for one step

A build runs other people's code: its packages, and their scripts. Name a secret on the step that needs it, and no other step has it:

```yaml
release:
  runner: mac
  steps:
    - ./scripts/build-mac-app.sh
    - name: Notarize
      secrets: [NOTARY_KEY, NOTARY_KEY_ID, NOTARY_ISSUER]
      run: ./scripts/notarize.sh
```

It is masked in the whole job's log. The steps share one machine all the same, so what must never meet the build belongs in a job of its own, which takes the build's `artifacts`.

### A key a step comes by itself

A step can ask another service for a key that lasts an hour. Have it hidden too, by writing it to the file `$PALBASE_MASK`, a line each, before anything prints it:

```sh
key=$(curl -fsS https://keys.example.com/hour -H "Authorization: Bearer $KEYS_TOKEN" | jq -r .key)
echo "$key" >> "$PALBASE_MASK"
echo "UPLOAD_KEY=$key" >> "$PALBASE_ENV"     # for the steps after this one
```

From there on it is masked in the job's log, and no output of the job may hold it.

Palbase takes each line out of the file as it reads it, within a second. A step that goes on to run code you don't trust with the key waits until it is gone:

```sh
while grep -q . "$PALBASE_MASK"; do sleep 0.1; done
```

### A secret for some branches alone

Whoever can push a branch can write a job there that names a secret and does with it what they like. Keep the ones that matter, such as a signing key or a deploy key, to the branches and tags that need them:

```sh
printf %s "$SIGNING_KEY" | palbase secrets:set SIGNING_KEY --pipelines --branch main --tag 'v*'
palbase secrets:only SIGNING_KEY --branch main --branch 'release/*'   # another choice, the same value
palbase secrets:only SIGNING_KEY --every-run                          # every run again
```

A job of any other run that names it fails before its first step, and says which runs are given it. A pull request's run is never one of them, whichever branch it asks to go into. In Studio it is **Settings › Secrets › Pipelines**, in the **Given to** column.

This is as strong as the branch: protect `main` and the tag's pattern in the repository's rules on GitHub, so that nobody pushes to them without a review.

See [Secrets](https://palbase.studio/docs/backend/secrets).

### A key to the project

A job that deploys names what it does in `permissions`, and needs no secret for it. Its steps then find a key in `PALBASE_TOKEN`, and the CLI uses it by itself:

```yaml
  release:
    runner: linux
    needs: [test]
    permissions: { palbase: [storage:write, machines:deploy] }
    steps:
      - npx palbase storage:cp -r dist downloads:latest --yes
      - npx palbase machines:deploy api --wait --yes
```

The names are the [scopes of an environment's token](https://palbase.studio/docs/getting-started/access-tokens#narrowing-it): every module has `:read` and `:write`, and some calls a narrower one. `stores:deploy` sends an app to its testers, `storage:write` puts files in a bucket, `workspaces:read` brings a workspace's. A step that asks for more is refused with the name of the missing permission. The project answers at `$PALBASE_URL`, for a step that calls it by itself (`Authorization: Bearer $PALBASE_TOKEN`). The key does what they name in this environment and nothing else, is taken out of every line a step prints, and stops working when the job ends. The organization's audit log keeps what it changed under the job's id.

**In a production environment** such a job starts by itself on the repository's default branch alone. On any other branch, on a tag, and in a pull request it is `held` until one of you looks at it and lets it go with `palbase workflows:allow <run>`. The run says who did. The jobs that need no key go on meanwhile, and a job nobody lets go is cancelled after 30 days. In a development environment nothing is held.

The runs of a fork's pull request and trials are given no key, as they are given no secret.

### Another cloud, without a secret

AWS, Azure, Google Cloud and others take a job at its word when Palbase vouches for it (OpenID Connect). You tell the cloud once which jobs it trusts, and no key of that cloud is kept anywhere:

```yaml
  upload:
    runner: linux
    permissions: { id-token: write }
    env: { AWS_REGION: eu-central-1, AWS_ROLE_ARN: arn:aws:iam::111122223333:role/releases }
    steps:
      - |
        mise use --global aws-cli@2
        curl -fsS -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
          "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com" | jq -r .value > "$HOME/id-token"
        export AWS_WEB_IDENTITY_TOKEN_FILE="$HOME/id-token"
        aws s3 sync dist s3://acme-releases
```

The step asks for a token as it uses it: each lasts 5 minutes. The two variables have the names they have on GitHub's runners, so a tool that finds them there finds them here.

What the cloud is told, once:

| | |
|---|---|
| Issuer (AWS: provider URL) | `https://pipelines-jobs.palbase.studio` |
| Audience | `sts.amazonaws.com` for AWS, `api://AzureADTokenExchange` for Azure; what you set for others |
| Subject | `environment:<ref>:repository:<owner>/<name>@<number>:ref:refs/heads/<branch>` |

`<ref>` is the environment's, as in its address, and `<number>` is GitHub's for the repository (`gh api repos/<owner>/<name> --jq .id`): neither ever becomes another's. For a tag the subject ends in `ref:refs/tags/<tag>`, for a pull request in `pull_request`, for the merge queue in `merge_group`, for [a workflow you sent](#a-workflow-you-send) in `request`, and where that is of no repository it is `environment:<ref>:request`. Compare the whole of it. A rule that ends in `*` trusts every branch, also one anybody on the team can push.

The token says more for a cloud that reads it: `environment`, `production`, `repository`, `ref`, `sha`, `event_name`, `workflow`, `job`, `run_id`, `run_number` and, where one of you let the job go, `allowed_by`.

In a production environment a job with `id-token` is held as one with a key to the project is, and the runs of a fork's pull request and trials are given none.

### A token for the repository

A job that tags a release or commits a file it generated asks for `permissions`. Its steps then find a token in `GITHUB_TOKEN`, and `git` uses it for GitHub by itself:

```yaml
  tag:
    runner: linux
    permissions: { contents: write }
    steps:
      - git tag "v$(cat VERSION)"
      - git push origin "v$(cat VERSION)"
```

`contents` is `read` or `write`, and a job without `permissions` has no token. The token reaches this repository alone, is replaced before it runs out however long the job takes, is taken out of every line a step prints, and stops working when the job ends. `gh` finds it too, and with `write` it makes releases.

A commit needs a name: `git config user.name` and `user.email` in a step before it, and before an annotated tag.

What a job pushes with this token starts no workflow, so that one cannot start itself without end. To go on after it, use [`workflow_run`](#one-workflow-after-another).

The runs of a fork's pull request and trials are given no token, as they are given no secret. If the job says that Palbase's GitHub App may not write to the repository yet, an owner of the GitHub account accepts the App's new permission on GitHub: **Settings**, **Applications** (an organization's **GitHub Apps**), **Palbase Cloud**, **Review request**.

## Following a run

```sh
palbase workflows:runs                 # newest first
palbase workflows:show 42              # its jobs, and the step that failed
palbase workflows:logs 42 --follow     # what they print, as they print it
palbase workflows:retry 42 --failed    # the failed jobs again, and those that need them
palbase workflows:cancel 42            # a running step has a short time to clean up
```

A log is kept for 90 days and holds up to 64 MiB of a job. The repository is the one the directory's `origin` names; `--repo owner/name` names another. Every command is in the [CLI reference](https://palbase.studio/docs/cli/reference#workflows).

### Where it went

A run that succeeded has sent something on its way, and that takes its own time: a backend comes up, a store reviews an app. One command shows where all of it is:

```sh
palbase workflows:deliveries 42        # of run 42's commit
palbase workflows:deliveries           # what is live now, on its way, or failed last
```

```text
state    what          version   where            commit   run      why
live     backend api                              3f9c1e2
live     site web                                 3f9c1e2
waiting  ios Shop      1.4 (12)  testflight       3f9c1e2  42 ios   until the question about encryption is answered
waiting  android Shop  1.4 (40)  play_production  3f9c1e2  42 play  until the store reviews it
live     mac Shop      1.4 (7)   download         3f9c1e2  42 mac
```

A run shows everything made of its commit, also what another run of it sent, and what a push built without a workflow. Each line is in one of these states:

| State | What it means |
|---|---|
| `under_way` | It is being made or sent |
| `waiting` | It goes on once something is there: a member's approval, the answer about encryption, a registered phone, the store's review, or somebody who releases it |
| `live` | Whoever that place is for has it |
| `replaced` | Another version took its place |
| `failed` | It did not get there, and the line says why |
| `cancelled` | It was stopped or withdrawn |

An app's build says which commit it is of when a job sent it, with [a key to the project](#a-key-to-the-project). One you uploaded yourself is among what is live, without a commit.

### Hearing of it

Your own server hears of runs from two [webhooks](https://palbase.studio/docs/server/webhooks): `pipelines.run.started` when a run's first job has its machine, and `pipelines.run.ended` when the run succeeded, failed or was cancelled. Each carries the repository and the run, with its workflow, its commit and how it ended.

You also hear of a failure nobody was there to see. When a workflow starts to fail on a branch or a tag the repository [releases from](#a-key-to-the-project), the organization's owners get an email with a link to the run, and your webhooks hear `pipelines.run.failing`. This is about the runs of a push, of a schedule and of a workflow that follows another. You are told once until the workflow works there again. A pull request shows its own failures, and a run you started shows them where you started it.

## Limits

| What | Limit |
|---|---|
| Jobs of a project at a time | 20, and 2 on Free |
| Waiting for a machine | Each project's first job goes before any other project's second. Free projects share a few of the machines, so theirs may wait while a paid project's begin |
| Jobs of a run | 64, those of a matrix and of the workflows it calls among them |
| Steps of a job | 100 |
| Services of a job | 8 |
| Inputs of a workflow | 32 |
| Values a job leaves | 32, and 64 KiB together |
| Runs that follow one another | 3 |
| Time of a job | 6 hours |
| Workflows of a repository | 100, and 1 MiB together |
| A workflow | 256 KiB |

GitHub's Marketplace actions (`uses:`) are not run: a step is a command. Git LFS files are not fetched with the repository: a job with `permissions: { contents: read }` brings them with `git lfs install --local && git lfs pull`.

## Related

- [Connecting GitHub](https://palbase.studio/docs/machines/github), the project's link to your repositories
- [Builds, Logs & Rollback](https://palbase.studio/docs/machines/builds), how a push reaches a machine without a pipeline
- [Secrets](https://palbase.studio/docs/backend/secrets), the three sets and who reads each
