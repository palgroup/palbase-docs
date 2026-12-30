> The full documentation index: https://palbase.studio/llms.txt

# Auth

`pb.auth` signs a person in and keeps them signed in. Every flow that ends in a session starts the client's, and every call that acts for the person carries their token from then on. Its calls are the web SDK's: [Auth](https://palbase.studio/docs/web/auth) has every one of them, and this page has what is a phone's.

## Quick example

```tsx
// src/account.tsx
import { createUseSession } from "palbase/react-native";
import { Button, Text, View } from "react-native";
import { pb } from "../palbase";

export const useSession = createUseSession(pb);

export function Account() {
  const session = useSession();
  if (!session) return null;
  return (
    <View>
      <Text>{session.userId}</Text>
      <Button title="Sign out" onPress={() => void pb.auth.signOut()} />
    </View>
  );
}
```

`createUseSession(pb)` is bound once beside the client. The hook answers the session, `null` when no one is signed in, and `undefined` in the app's first moments, while the kept session is being read. It changes at a sign-in, a sign-out, and when Palbase ends the session; `pb.auth.sessionEndReason` then says why (`expired`, `revoked`, `userDeleted`, `userBanned`).

## Where the session is kept

In the iPhone's keychain, or behind the Android keystore. The client renews it by itself.

An iPhone's keychain outlives the app: deleted and installed again, the app finds its person signed in. On Android deleting the app signs its person out.

## Apple, Google and passkeys

The sheets are the phone's own, so the app is built with Palbase's plugin, which needs no part named ([The phone's own parts](https://palbase.studio/docs/react-native/overview#the-phones-own-parts)):

```json
{
  "expo": {
    "plugins": ["palbase"],
    "ios": {
      "usesAppleSignIn": true,
      "associatedDomains": ["webcredentials:<ref>.palbase.studio"]
    }
  }
}
```

`usesAppleSignIn` is for Apple's sheet. `associatedDomains` is for passkeys on iPhone: the entry `auth.associated_domains` names in the environment's settings. On Android passkeys need the SHA-256 of every certificate the app is signed with, which `palbase apps:env:set` takes.

```tsx
// src/sign-in.tsx
import { Button, Platform, View } from "react-native";
import { pb } from "../palbase";

export function SignInButtons({ failed }: { failed: (error: unknown) => void }) {
  const run = (signIn: () => Promise<unknown>) => () =>
    void signIn().catch((error) => {
      if (!pb.auth.wasCancelled(error)) failed(error); // closing the sheet is no failure
    });

  return (
    <View>
      {Platform.OS === "ios" && <Button title="Continue with Apple" onPress={run(() => pb.auth.signInWithApple())} />}
      <Button title="Continue with Google" onPress={run(() => pb.auth.signInWithGoogle())} />
      <Button title="Use a passkey" onPress={run(() => pb.auth.passkey.signIn())} />
    </View>
  );
}
```

`signInWithApple` is for iPhone and iPad. Both answer what `signIn` does, with `mfaRequired` when the account has a second factor. `variant` names the build when Studio has more than one for the provider. Set the providers up first: [Sign-in providers](https://palbase.studio/docs/auth/providers).

| `pb.auth.passkey` | What it does |
|---|---|
| `signIn()` | Signs in with one of the passkeys the phone holds for the project |
| `signUp({ email, displayName })` | Makes an account with a passkey and no password. It answers `user`, or `confirmationRequired` when the address is to be confirmed first |
| `register(name?)` | Adds a passkey to the signed-in person |
| `stepUp()` | Proves again that it is them, for a route that asks for a stronger or more recent sign-in |
| `list()`, `remove(id)` | The person's passkeys |

## Links that open the app

A magic link and a password reset arrive by email and open the app with a token. Read it with Expo's links:

```tsx
// src/links.tsx
import { parse, useLinkingURL } from "expo-linking";
import { useEffect } from "react";
import { pb } from "../palbase";

/** Signs in whoever opens the app with a magic link. */
export function useMagicLink(failed: (error: unknown) => void) {
  const url = useLinkingURL();
  useEffect(() => {
    if (!url) return;
    const { path, queryParams } = parse(url);
    const token = queryParams?.token;
    if (path !== "auth/magic-link" || typeof token !== "string") return;
    pb.auth.magicLink.verify(token).catch(failed);
  }, [url]);
}
```

`verify` answers with `mfaRequired` when the account has a second factor ([Second factors](https://palbase.studio/docs/web/auth#second-factors)). Where a link lands is the project's setting ([Where email links land](https://palbase.studio/docs/web/auth#where-email-links-land)): give it an address your app opens.

## Related

- [Auth](https://palbase.studio/docs/web/auth): every sign-in, second factors, passwords and the person's sessions
- [Calling Your Backend](https://palbase.studio/docs/react-native/backend-calls): calls that carry the person's token
