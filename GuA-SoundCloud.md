
## GuA SoundCloud Wiki for Android

Welcome everyone to the first page of the GuA SoundCloud library wiki for Android. This page describes the following functions:

- [auth (AuthSoundCloud)](https://github.com/ImperGram/GuA-Music/wiki/GuA-SoundCloud#auth-authsoundcloud),
- exchangeCodeForToken (AuthSoundCloud)

### auth (AuthSoundCloud)

The function accepts: context, clientID, redirectURI.
<details>
<summary>Detailed description of each passed value:</summary>

- Read about context [here](https://developer.android.com/reference/android/content/Context)

- clientID - this is your client ID value, you can see it in [your app list](https://soundcloud.com/you/apps)

- redirectURI - this is your redirect URI value, you can see it in [your app list](https://soundcloud.com/you/apps)
</details>

The auth() method is the entry point to the authorization process. It is responsible for generating the correct URL for SoundCloud and securely launching the browser on the user's device.

<details>
<summary>What the function does:</summary>


1. Generate PKCE (Proof Key for Code Exchange):

- A unique code_verifier (a random string) and its derivative, code_challenge, are created within the function.
- This is a security standard that ensures that only your application, and not an attacker who intercepts the link, can obtain the token.

2. Save state:

- The code_verifier is temporarily saved in the library's SharedPreferences for later use when exchanging the code for a token.

3. Create a request (Authorize URL):

- The function assembles a link to the SoundCloud server, substituting your client_id, redirect_uri, and response_type=code parameters.

4. Launch an external browser:

- Using the passed context, the function creates an Intent and opens the system browser (or Chrome Custom Tabs), where the user enters their SoundCloud login and password. </details>

Usage example:

```kotlin
val scAuth = AuthSoundCloud()

scAuth.auth(
context = context,
clientID = "you_client_ID",
redirectURI = "you _redirect_uri"
)
```