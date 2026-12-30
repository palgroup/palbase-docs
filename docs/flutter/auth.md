> The full documentation index: https://palbase.studio/llms.txt

# Auth

`pb.auth` signs a person in and keeps them signed in. Every flow that ends in a session starts the client's, and every call that acts for the person carries their token from then on. The session is kept in the iPhone's keychain or behind the Android keystore, and renewed by itself.

## Quick example

<!-- given: Future<String> askForCode() -->

```dart
// Create the account. When the project signs new people in at once, the session starts too.
await pb.auth.signUp(email: 'ada@example.com', password: 'correct-horse-battery-staple');

// Sign in. A second factor, when the account has one, comes back as a result.
switch (await pb.auth.signIn(email: 'ada@example.com', password: 'correct-horse-battery-staple')) {
  case SignInComplete(:final user):
    debugPrint('signed in as ${user.id}');
  case SignInNeedsSecondFactor(:final mfaToken):
    final code = await askForCode(); // the code from the authenticator app
    await pb.auth.mfa.challenge(mfaToken: mfaToken, type: AuthMFAChallengeRequestType.totp, code: code);
}
```

A wrong password is a `PalbaseException` with status 401. The password rules, and whether an address is confirmed before its first sign-in, are the project's auth settings.

## Who is signed in

`pb.auth.state` is a `ValueListenable<AuthState>`. It changes at a sign-in, a sign-out, and when Palbase ends the session: the account deleted, suspended, or signed out everywhere.

<!-- given: widget Splash, class SignIn extends StatelessWidget { const SignIn({super.key, this.endReason}); final String? endReason; @override Widget build(BuildContext context) => const Placeholder(); }, class Home extends StatelessWidget { const Home({super.key, required this.userId}); final String userId; @override Widget build(BuildContext context) => const Placeholder(); } -->

```dart
class Root extends StatelessWidget {
  const Root({super.key});

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
    valueListenable: pb.auth.state,
    builder: (context, state, _) => switch (state) {
      AuthLoading() => const Splash(), // the session kept on the device is being read
      AuthSignedOut(:final endReason) => SignIn(endReason: endReason),
      AuthSignedIn(:final userId) => Home(userId: userId),
    },
  );
}
```

| State | What it holds |
|---|---|
| `AuthLoading` | Nothing yet: the first moments after the app starts |
| `AuthSignedOut` | `endReason` when the session ended by itself: `expired`, `revoked`, `userDeleted` or `userBanned` |
| `AuthSignedIn` | `userId`, and `user`, their profile as Palbase last answered it (null until it was first read) |

`pb.auth.getUser()` reads the profile fresh. `pb.auth.session()` gives the access token, for a server that is not Palbase's; calls to your project and your backends carry it by themselves.

### What they may do

`pb.auth.permissions` holds the signed-in person's effective permissions, for deciding which controls to show. It is null while they are not known and when no one is signed in. Your backend decides again at every call.

<!-- given: widget EditButton -->

```dart
ValueListenableBuilder(
  valueListenable: pb.auth.permissions,
  builder: (context, permissions, _) => permissions?.contains('orders.write') ?? false ? const EditButton() : const SizedBox.shrink(),
)
```

## Apple and Google

```dart
Future<void> continueWithGoogle() async {
  try {
    await pb.auth.signInWithGoogle();
  } on PalbaseException catch (e) {
    if (!pb.auth.wasCancelled(e)) rethrow; // the person closed the sheet: nothing failed
  }
}
```

`signInWithApple()` runs Apple's sheet on iPhone and iPad. `signInWithGoogle()` runs the device's own on both platforms. `variant` names the build when Studio has more than one for the provider. Set the providers up first: [Sign-in providers](https://palbase.studio/docs/auth/providers).

## Passkeys

```dart
await pb.auth.passkeys.register(); // adds one to the signed-in account
final user = await pb.auth.passkeys.signIn();

switch (await pb.auth.passkeys.signUp(email: 'ada@example.com')) {
  case PasskeySignUpComplete(:final user):
    debugPrint('signed in as ${user.id}');
  case PasskeySignUpNeedsConfirmation():
    debugPrint('confirm the address, then sign in with the passkey');
}
```

On iPhone the app needs its **Associated Domains** entry, and on Android the certificates it is signed with registered in the environment ([Setting up the platforms](https://palbase.studio/docs/flutter/overview#setting-up-the-platforms)). A sheet the person closes is `passkey_cancelled`, which `pb.auth.wasCancelled` knows.

## Guests, links and phone codes

<!-- given: token: String -->

```dart
// An account with no address and no password. What it does stays theirs when they sign up.
await pb.auth.signInAnonymously();

// A link by email. The token comes from the link the app was opened with.
await pb.auth.magicLink.send('ada@example.com');
await pb.auth.magicLink.verify(token);

// A code by SMS.
await pb.auth.phone.sendCode('+905551234567');
await pb.auth.phone.verifyCode(phone: '+905551234567', code: '482913');
```

`verify` and `verifyCode` answer a `SignInResult`, as `signIn` does. Guests and phone sign-in are turned on in the project's auth settings. To know when a link opens the app, use Flutter's deep links.

## Passwords and addresses

<!-- given: token: String -->

```dart
await pb.auth.password.requestReset('ada@example.com');
await pb.auth.password.confirmReset(token: token, newPassword: 'a-new-long-passphrase');
await pb.auth.password.change(currentPassword: 'a-new-long-passphrase', newPassword: 'another-long-passphrase');

await pb.auth.email.resendVerification('ada@example.com');
await pb.auth.email.verify(email: 'ada@example.com', code: '482913');
```

## Second factors

<!-- given: void showQr(String url), void showOnce(List<String> codes) -->

```dart
final totp = await pb.auth.mfa.enrollTotp();
showQr(totp.otpUrl);
showOnce(totp.recoveryCodes);
await pb.auth.mfa.verifyTotp('123456'); // the app's first code confirms it
```

| Method | What it does |
|---|---|
| `mfa.challenge(mfaToken:, type:, code:)` | Finishes a sign-in with a code |
| `mfa.recovery(mfaToken:, code:)` | Finishes it with a recovery code |
| `mfa.sendSmsCode(mfaToken)`, `mfa.sendEmailCode(mfaToken)` | Sends the sign-in's code |
| `mfa.enrollSms(phone)`, `mfa.verifySms(code)`, `mfa.enrollEmail()` | Adds a phone, or the account's address |
| `mfa.factors()`, `mfa.removeFactor(id, currentPassword:)` | Lists and removes them |
| `mfa.stepUp(code)`, `mfa.stepUpWithSms(code)`, `passkeys.stepUp()` | Proves again that it is them, for a route that asks for a stronger or more recent sign-in |

## External sign-in

With [external sign-in](https://palbase.studio/docs/auth/external-sign-in) set up, your own backend's signed-in person, or an organization's identity provider, opens the session. Start with a signed-out client.

<!-- given: Future<String> requestCode(String challenge), Future<String> askForCode() -->

```dart
switch (await pb.auth.signInWithBackend('xcn_example', requestCode: requestCode)) {
  case ExternalSignInComplete(:final user):
    debugPrint('signed in as ${user.id}');
  case ExternalSignInNeedsApproval():
    debugPrint('someone in the project approves the account first');
  case ExternalSignInNeedsSecondFactor(:final challenge):
    final factor = challenge.factors.first;
    if (factor == ExternalFactor.sms) await challenge.sendSmsCode();
    await challenge.verify(factor, code: await askForCode());
}
```

`requestCode` posts the challenge to your backend's own authenticated route and gives back the one-use code it answers. For an OpenID Connect provider, call `signInWithOidc`: on iPhone the provider's page opens and closes by itself, and on Android the app opens it, in the `authorize` it is given.

## Signing out and deleting the account

<!-- given: Future<String> askForPassword() -->

```dart
await pb.auth.signOut();

final me = await pb.auth.getUser();
await pb.auth.deleteAccount(password: me.hasPassword ? await askForPassword() : null);
```

`pb.auth.sessions` lists the person's sessions on every device and ends one or all of them. `pb.auth.api` has every other call of the auth module, typed.

## Related

- [Calling Your Backend](https://palbase.studio/docs/flutter/backend-calls): the person's token on your own routes
- [Authentication in your backend](https://palbase.studio/docs/backend/authentication): how a machine checks it
- [Analytics & Consent](https://palbase.studio/docs/flutter/analytics): what the person allowed the app to collect
