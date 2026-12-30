> The full documentation index: https://palbase.studio/llms.txt

# Calling Your Backend

Your own backend runs on a machine, and an iOS app calls it through a typed client that `palbase apps:sync` generates from the backend's contract: every route is a Swift method with its own request, response and error types, and every call carries the signed-in user's session. The client is compiled into the app with the environment's configuration (`palbase/<app>.palbase`, see [Overview](https://palbase.studio/docs/ios/overview#connect-the-app-to-the-project)), and it compiles against the `Palbe` product: link `Palbe` in each target that compiles the file.

## Quick example

The backend, a `palbase/backend` app on the machine named `backend`:

```ts
// src/modules/notes/notes.controller.ts
import { Body, Controller, Get, Param, Post, User, z, type UserT } from "palbase/backend";

const CreateNote = z.object({ title: z.string().min(1).max(200) });
type CreateNote = z.infer<typeof CreateNote>;

interface Note {
  id: string;
  owner: string;
  title: string;
}

@Controller("/notes")
export class NotesController {
  private readonly notes: Note[] = [];

  @Post("")
  create(@Body(CreateNote) body: CreateNote, @User() user: UserT): Note {
    const note = { id: crypto.randomUUID(), owner: user.id, title: body.title };
    this.notes.push(note);
    return note;
  }

  @Get("/{id}")
  read(@Param("id") id: string, @User() user: UserT): Note | null {
    return this.notes.find((n) => n.id === id && n.owner === user.id) ?? null;
  }
}
```

The app, after `palbase apps:sync`:

```swift
import Palbase
import Palbe

func addNote(title: String) async {
    do {
        let note = try await pb.backend.notes.create(.init(title: title))
        print("saved", note.id)
    } catch .other(let failure) {
        print("refused:", failure.code, failure.errorDescription ?? "")
    } catch {
        print(error)
    }
}
```

`pb.backend` is the machine named `backend`; `notes.create` is `NotesController`'s `create`. The request is `NotesCreateRequest`, the answer the backend's own `Note`, and the call throws `NotesCreateError`, typed. A `GET` can also be [kept up to date on the screen](#live-answers).

## The generated client

`palbase apps:sync` reads each backend's contract, the OpenAPI document its machine serves, and writes the client into `palbase/<app>.palbase` for every environment the app is set in. Run it again when the backend's routes change: a route the backend no longer has, or a field it no longer takes, is then a compile error in the app.

| What the backend has | What the app calls |
|---|---|
| The machine `backend` | `pb.backend`. A machine's name is camelCased (`shop-api` is `pb.shopApi`), unless `palbase apps:sync --as shop-api=shop` names it, the same in every environment. |
| `NotesController` | `pb.backend.notes`: the class's name without `Controller`, its first letter lowercased. |
| Its method `create` | `pb.backend.notes.create(…)` |
| A path parameter `{id}` | An argument: `read(id: "n_1")` |
| A `@Body` | The request type, first and unlabelled: `create(.init(title: "Milk"))` |
| `@QueryParams` | A `query:` argument of its own type |
| The method's return | The response type, decoded. A route that answers `204` returns nothing. |

A type the backend names keeps its name: a route that answers `Note` or `Note[]` gives the app a `Note`, one for every route that has it. The rest are named by the route's operation: `NotesCreateRequest`, `NotesCreateError`. Everything is `Codable` and `Sendable`. The names the client gives backends never collide with the client's own (`auth`, `flags`, `storage`, …): `apps:sync` refuses one that would.

A backend the environment does not name is not a build error: each of its calls throws `.transport`, saying which backends the environment has.

## What a call carries

| | |
|---|---|
| The user | The signed-in user's access token, when there is one; nothing when no one is signed in, and the route says whether it needs one ([Authentication](https://palbase.studio/docs/backend/authentication)). A session bound to the device's key is sent with its proof. The publishable key is not sent: a machine asks for none. |
| A dead token | Refreshed once and the call sent again, only for the user whose session sent it. |
| "Not now" | A read (`GET`, `QUERY`) answered `429`, `502`, `503` or `504`, or never answered, is sent again after the server's `Retry-After`. A write is sent again only when the backend keeps its idempotency key (its contract declares the header); otherwise a write that reached the backend before its answer was lost could be done twice. |
| Languages | `Accept-Language`: the device's, or what `pb.setPreferredLanguages(_:)` named. A backend's `t()` reads it ([Translations](https://palbase.studio/docs/backend/translations)). |
| Redirects | Never followed: the user's token stays with the backend's own address. |
| Encrypted fields | A field the route marks `encrypted()` is sealed before the call leaves the device, and one it answers through `encrypt()` is opened when the answer arrives: the client `palbase apps:sync` wrote holds the project's id and signing key for it ([Encrypted Requests](https://palbase.studio/docs/backend/request-encryption)). A call sent again is the same sealed request. |

A path parameter is sent as exactly one path segment, percent-encoded. A value that would not stay one however a server reads it (empty, `.` or `..`, or one that hides them between slashes, `a/../b`) is refused before anything is sent, as `.encode`.

## Errors

A generated method throws its own error type, so a `do`/`catch` switches on named outcomes:

```swift
import Palbase
import Palbe

func read(_ id: String) async -> String {
    do {
        let note = try await pb.backend.notes.read(id: id)
        return note.title
    } catch .other(let failure) {
        switch failure {
        case .unauthorized: return "Sign in again"
        case .validation(let v): return v.fields.map { "\($0.field): \($0.message)" }.joined(separator: "\n")
        case .rateLimited(let r): return "Try again in \(r.retryAfter ?? 1) s"
        case .network: return "You are offline"
        case .server(let s): return "\(s.code) (\(s.requestId ?? "no request id"))"
        default: return failure.errorDescription ?? "Something went wrong"
        }
    } catch {
        return "\(error)"
    }
}
```

A code the route's contract declares is a case of its own, carrying the backend's answer: `NotesCreateError.forbidden(ServerFailure)` for a route that declares `403 forbidden`, whose `message` is the backend's own sentence for the user, in their language, with its `status` and `requestId`. A declared error with a payload carries `Refusal<Data>`: `case .locked(let refusal)` reads the payload's fields on it (`refusal.retryAfter`) and the answer as `refusal.failure`. Every generated error type has `failure` too, the backend's answer whichever case it is (nil where none came, as with no network), so a screen that only says why reads `error.failure?.message` without a case for each code. Every other failure is `.other(BackendError)`. `BackendError` is the backend's error envelope, classified:

| Case | When |
|---|---|
| `.server(ServerFailure)` | The backend refused: `code`, `status`, `message`, `requestId`, `details` and `data`, the error's payload (`decodeData(_:)` reads it as a type of yours). |
| `.validation(ValidationFailure)` | `400`, the input failed the route's schema: `fields`, each a `field` and its `message`. |
| `.rateLimited(RateLimitInfo)` | `429`, the route's limit: `retryAfter` in seconds. |
| `.unauthorized(AuthFailure)` | `401`, after the client already refreshed the token once. |
| `.stepUpRequired(StepUpFailure)` | `401 insufficient_user_authentication`: the route asks for a stronger sign-in (`acrValues`, e.g. `["aal2"]`; `maxAge`). The session is fine and is not refreshed: step the user up with their second factor — `pb.auth.mfa.stepUp(code:)` with an authenticator code, `pb.auth.mfa.stepUp(smsCode:)` after `sendStepUpSmsCode()`, or `pb.auth.passkeys.stepUp()` with one of the account's passkeys — then call again (`maxAge` counts from the step-up); the session holds the aal2 token from then on, refreshes included. |
| `.appAttestRequired(AuthFailure)` | `401 app_attest_required` the device's proof could not settle: the SDK enrolled, proved and sent the call again, and the backend still refused ([Device attestation](#device-attestation)). |
| `.attestationUnavailable(AttestationFailure)` | The route asks for the device's proof and this device cannot give one now: `reason` says why (`unsupported_device`, a Simulator or hardware without App Attest; `enrolment_rate_limited` with `retryAfter`; `app_attest_not_configured`, no iOS app registered). Nothing more is sent. |
| `.network(TransportFailure)` | No answer: no network, the connection lost, a timeout. |
| `.transport(TransportFailure)` | Not sent: a backend the environment does not name. |
| `.decode(CodecFailure)`, `.encode(CodecFailure)` | The answer is not the type the contract declares; the input could not be encoded, or a path parameter is not one segment. |

`code`, `statusCode`, `requestId` and `failure` (the envelope, whichever case it is) are on every `BackendError`. The `requestId` is the line to look for in the machine's logs ([Builds, Logs & Rollback](https://palbase.studio/docs/machines/builds)).

## Live answers

Every `GET` of the backend has a `live()`: the same answer, kept up to date. When something the route read is written, by this person or another, from the app or from anywhere, the route runs again as this person and the view gets what changed. The backend adds nothing for it; what it is told of and when is in [Live Answers](https://palbase.studio/docs/backend/live), whose `TasksController` the samples here call.

```swift
import Palbase
import Palbe
import SwiftUI

struct TasksView: View {
    var body: some View {
        let tasks = pb.backend.tasks.list.live()
        List(tasks.data ?? []) { task in
            Text(task.title)
        }
        .overlay {
            if tasks.loading { ProgressView() }
            if tasks.data == nil, let error = tasks.error { Text(error.localizedDescription) }
        }
    }
}
```

Reading it in a view's `body` is what keeps it. There is nothing to start, stop or store: the first view that reads it asks the backend, and once no view reads it any more it is let go of. The same question is the same object however many views ask it, and all of an app's live answers share one connection, which comes back by itself.

| | |
|---|---|
| `data` | The last answer. It stays while a later try fails, and while there is no network. Where it is no longer this person's to have (`401`, `403`, `404`, `410`, or they signed out), it goes. |
| `loading` | Until the first answer or error. |
| `error` | Why there is no answer, or no newer one: the route's own typed error, as a call throws it. The SDK goes on asking where that may help. |
| `offline` | The backend is not reached: `data` is what was last seen. |
| `pending` | What waits to be added to the answer, for a route that works [without a network](#without-a-network). |

Outside a view, `changes` gives the state now and each time it changes, for as long as the loop runs:

```swift
import Palbase
import Palbe

func countOpenTasks() async {
    for await tasks in pb.backend.tasks.list.live().changes {
        print("open:", tasks.data?.filter { !$0.done }.count ?? 0)
    }
}
```

## Without a network

A route the backend marks [`offline: true`](https://palbase.studio/docs/backend/live#without-a-network-offline-true) works on the device when there is no network. A `GET`'s last answer is there when the app opens. A write returns at once with a `Write`, with nothing to `await`: it is shown in the live answers it changes, kept on the device, and sent when it can be, also after the app was closed.

```swift
import Foundation
import Palbase
import Palbe
import SwiftUI

struct OfflineTasksView: View {
    @State private var title = ""

    var body: some View {
        let tasks = pb.backend.tasks.list.live()
        List {
            TextField("New task", text: $title).onSubmit {
                pb.backend.tasks.create(.init(id: UUID().uuidString, title: title))
                title = ""
            }
            ForEach(tasks.data ?? []) { task in
                Button(task.title) { pb.backend.tasks.update(id: task.id, .init(done: !task.done)) }
            }
            ForEach(tasks.pending) { write in
                Text(write.input.title).foregroundStyle(write.error == nil ? Color.secondary : Color.red)
                    .swipeActions {
                        Button("Remove", role: .destructive) { write.discard() }
                        if write.error != nil { Button("Try again") { write.retry() } }
                    }
            }
        }
        .safeAreaInset(edge: .bottom) {
            if !pb.outbox.waiting.isEmpty { Text("\(pb.outbox.waiting.count) to be sent") }
        }
    }
}
```

| Of a `Write` | |
|---|---|
| `answer` | The backend's answer, whenever it comes: `let task = try await pb.backend.tasks.create(input).answer`. It throws where the backend refuses the write, or it is discarded. |
| `error` | Why the backend refused it; `nil` while it waits. |
| `retry()`, `discard()` | Sends a refused one again; takes it back. |
| `input`, `id`, `name` | What was given, its own id, and the call that made it (`backend.tasks.create`). |

`pb.outbox` has everything the device took and the backend has not, of every route: `waiting` and `refused`. Writes go in the order they were made. One the network or a busy backend kept from an answer is sent again, and done once. One the backend refuses is taken off the screen's answers and stays in `refused` until it is tried again or discarded.

What a person wrote is sent as that person only. Signing out deletes what they did not get to send, with the answers kept for them: ask first when `pb.outbox.waiting` is not empty. It is kept in the app's own files, which iOS encrypts until the device is unlocked after a restart, and is left out of backups. What waits is sent while the app is open: one made just before it was closed goes the next time it is opened.

## Device attestation

A route the backend marks `attest: true` is called only by your app on a genuine iPhone or iPad ([Device attestation](https://palbase.studio/docs/backend/authentication#device-attestation)). The SDK proves each call by itself with Apple's App Attest:

- once per install it makes an App Attest key and enrols it: auth checks Apple's attestation of it for your registered app (team and bundle);
- each call to such a route then carries an assertion over the call's method, path, body and a short-lived challenge, with the key's counter, so a captured call cannot be sent again or changed;
- the route's generated method knows it attests (`palbase apps:sync` writes it from the contract), so its first call is proved: the SDK enrols before it if needed and asks your backend for a fresh challenge (`GET /.well-known/palbase/attest-challenge`, once for calls made together), with no `401` round trip first. A route not marked carries no proof;
- a `401 app_attest_required` from a route its client does not know as attested — a client generated before the route was marked — is answered by itself: enrol if needed, prove, send once more; the route is proved from then on while the app runs. `palbase apps:sync` again marks it.

What only you set: Xcode's **App Attest** capability on the app target. It writes `com.apple.developer.devicecheck.appattest-environment` = `development`, Apple's sandbox, for a build run from Xcode; a TestFlight or App Store build uses Apple's production environment whatever the value says, so one entitlements file serves Debug and Release. `palbase apps:sync` reminds you when an environment's backend has an attested route. A Simulator cannot attest: under enforce its calls end in `.attestationUnavailable`.

## Files

When the backend declares an [`@Upload` route](https://palbase.studio/docs/backend/direct-uploads#upload-routes), its generated method takes a `PBFileSource`, the route's input and an optional `onProgress` closure. The app sends the input and the file straight to Storage, a file over 16 MiB [in parts](https://palbase.studio/docs/ios/storage#large-files). Storage keeps the bytes private until the handler accepts them. Await the method to get the handler's response.

```swift
import Foundation
import Palbase
import Palbe

func setAvatar(_ png: Data) async throws {
    // profile.avatar: ProfileController's @Upload("/avatar", …) route, with no body of its own.
    _ = try await pb.backend.profile.avatar(file: .data(png, contentType: "image/png")) { progress in
        switch progress.phase {
        case .authorizing: break // Reserved
        case .uploading: print("\(Int(progress.fraction * 100))%")
        case .processing: print("Waiting for confirmation")
        @unknown default: break   // a phase a later SDK adds
        }
    }
}
```

`control:` takes an `UploadControl` that pauses, resumes or cancels the upload, and `background: false` keeps a large file to the time the app is open. `compress: VideoCompression()` has a [video made smaller](https://palbase.studio/docs/ios/storage#smaller-videos) on the device first: the route gets the MP4. `coverAt: 2.5` chooses the moment a video's [cover](https://palbase.studio/docs/ios/storage#videos) shows.

Use `PBFileSource.url(_:filename:contentType:)` for a file on disk and `.data(_:filename:contentType:)` for bytes in memory. If you omit the type, the SDK checks the bytes. The bucket's type and size limits apply.

`BackendUploadProgress` starts in `.uploading`. The byte counts of a file of 16 MiB or less include part headers and any JSON input, so `totalBytes` can exceed the file size. Progress never goes back, whatever is sent again. At `.processing`, `fraction` is 1 and everything has been sent. Wait for the result before showing the new file.

To store a file the app has without a route of its own for it, see [Storage](https://palbase.studio/docs/ios/storage).

## Gateways

A backend's gateways, its realtime channels, are in the same client: `pb.backend.join(RoomGateway(roomId: "42"))`. See [Gateways](https://palbase.studio/docs/ios/gateways).

## Calls the contract does not type

`call(_:_:as:method:headers:)` calls a route by its path with an `Encodable` input and a `Decodable` answer, and `call(_:as:method:headers:)` one with no input; the method is `POST` unless `method:` says otherwise. It throws `BackendError`.

```swift
import Palbase
import Palbe

nonisolated struct Ping: Decodable, Sendable { let ok: Bool }   // nonisolated: decoded off the main actor

func ping() async throws -> Bool {
    let pong: Ping = try await pb.backend.call("health/ping", method: .get)
    return pong.ok
}
```

## A backend on your computer

`palbase apps:sync --backend ../server` generates the client from a backend checkout on this computer, before any machine serves its routes: its `palbase/backend` app writes its contract and exits, and nothing is connected to. `pb.palbe(url:)` is a client of a backend at an address of its own, such as `http://localhost:8080` in the simulator, for its untyped calls and its gateways. The address must be `https`; a build you run from Xcode may also use `http` to this machine, and a build that ships may not ([An address on this machine](https://palbase.studio/docs/ios/overview#an-address-on-this-machine)).

### A pull request's preview

A backend's pull request runs on a machine of its own, its preview, and Palbase keeps previews to the project's members. A build you run can call the preview in place of the backend it was built with: name it in the app's launch environment (Xcode's scheme, or `SIMCTL_CHILD_` before the variable's name with `simctl launch`). The build stays the same, and so does its code.

| Variable | Value |
| --- | --- |
| `PALBASE_BACKEND_PREVIEWS` | A JSON list with an entry for each backend: `backend` is the address the build names, `url` the preview's address, `pass` the token of a share link of the machine's previews. |

```json
[{"backend":"https://api-k27j2o1h6md6.app.palbase.studio","url":"https://api-pr12-k27j2o1h6md6.app.palbase.studio","pass":"<token>"}]
```

Every call `pb.<name>` makes goes to the preview with the pass. Sign-in, storage and the project's other services stay where they are. The preview must be a machine of the app's own environment, or each call fails and says so. Quit and opened again from the home screen, the app goes on with the preview until its pass ends or the preview closes, and calls the backend it was built with from then on. A build that ships never reads the variable. The pass opens the machine's previews to whoever holds it, so give it to a run and never write it in code.

## Related

- [Overview](https://palbase.studio/docs/ios/overview): setting up the app, `apps:sync` and the build
- [Gateways](https://palbase.studio/docs/ios/gateways): a backend's realtime channels, and chats
- [Live Answers](https://palbase.studio/docs/backend/live): when a live route runs again, and what works without a network
- [Controllers & Routing](https://palbase.studio/docs/backend/controllers): the routes the client is made from
- [Responses & Errors](https://palbase.studio/docs/backend/errors): the error envelope a refusal is read from
- [`apps:sync`](https://palbase.studio/docs/cli/reference#palbase-appssync): its flags
