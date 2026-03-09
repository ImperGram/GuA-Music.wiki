
## GuA SoundCloud Wiki for Android

Welcome everyone to the first page of the GuA SoundCloud library wiki for Android. This page describes the following functions:

- [auth() (AuthSoundCloud)](https://github.com/ImperGram/GuA-Music/wiki/GuA-SoundCloud#auth-authsoundcloud),
- [exchangeCodeForToken() (AuthSoundCloud)](https://github.com/ImperGram/GuA-Music/wiki/GuA-SoundCloud#exchangecodefortoken-authsoundcloud),
- [SoundCloudTokenResponse (Data Class)](https://github.com/ImperGram/GuA-Music/wiki/GuA-SoundCloud#soundcloudtokenresponse-data-class),
- [refreshToken() (AuthSoundCloud)](https://github.com/ImperGram/GuA-Music/wiki/GuA-SoundCloud#refreshToken-authsoundcloud),
- [signOut() (AuthSoundCloud)](https://github.com/ImperGram/GuA-Music/wiki/GuA-SoundCloud#signOut-authsoundcloud)

### auth() (AuthSoundCloud)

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

scAuth.auth(context, 
            "you_client_ID", 
            "you _redirect_uri")
)
```

### exchangeCodeForToken() (AuthSoundCloud)

The function accepts: context, clientID, clientSecret, redirectURI, code.

<details>
<summary>Detailed description of each passed value:</summary>

* Read about context [here](https://developer.android.com/reference/android/content/Context)
* clientID - this is your client ID value, you can see it in [your app list](https://soundcloud.com/you/apps)
* clientSecret - this is your client secret value, you can see it in [your app list](https://soundcloud.com/you/apps)
* redirectURI - this is your redirect URI value, you can see it in [your app list](https://soundcloud.com/you/apps)
* code - the temporary authorization code received from the SoundCloud redirect Intent.

</details>

The exchangeCodeForToken() method is the final step of the OAuth 2.0 process. It exchanges the temporary authorization code for a permanent access token.

<details>
<summary>What the function does:</summary>

1. Retrieve State:

* The function retrieves the previously saved `code_verifier` from SharedPreferences.

2. Verify PKCE:

* It includes the `code_verifier` in the request to prove that the exchange request comes from the same app instance that started the authorization.

3. Secure POST Request:

* It sends a POST request to `https://secure.soundcloud.com/oauth/token` containing the `grant_type`, `client_id`, `client_secret`, `code`, and `redirect_uri`.

4. Handle Response:

* The function parses the JSON response from SoundCloud. If successful, it returns a `SoundCloudTokenResponse` object containing the `access_token`.
* If the server returns an error (e.g., 401 or invalid_client), it passes the error through the callback.

</details>

Usage example:

```kotlin
val scAuth = AuthSoundCloud()

scAuth.exchangeCodeForToken(
    context = context,
    clientID = "your_client_ID",
    clientSecret = "your_client_secret",
    redirectURI = "your_redirect_uri",
    code = receivedCode
) { tokenResponse, error ->
    if (tokenResponse != null) {
        // Success: access your token via tokenResponse.accessToken
    } else {
        // Handle error
    }
}

```

### SoundCloudTokenResponse (Data Class)

This is the model returned by the `exchangeCodeForToken` function. It contains the essential data needed to make authorized requests to the SoundCloud API.

<details>
<summary>Detailed description of each value in the response:</summary>

* **accessToken** (String) - The main token used for authorization. You must include this in the header of your API requests as `Authorization: OAuth <token>`.
* **tokenType** (String) - Typically "Bearer". It indicates the type of token provided by the server.
* **scope** (String) - Defines the permissions granted by the user (e.g., "non-expiring" or "standard").
* **refreshToken** (String?) - Optional. A token used to obtain a new access token when the current one expires.

</details>

The `SoundCloudTokenResponse` object is automatically parsed from the JSON response received from the SoundCloud OAuth server.

<details>
<summary>What the data class does:</summary>

1. **Mapping JSON Data**:

* It maps the raw server response (keys like `access_token`, `refresh_token`) to Kotlin-friendly camelCase properties.

2. **Persistence Ready**:

* The values provided here are designed to be saved in `SharedPreferences` or a database for long-term session management.

3. **Error Abstraction**:

* If the server response is missing a required field, the parsing logic within the library will trigger an error before it reaches your UI code.

</details>

Usage example:

```kotlin
// Inside the exchangeCodeForToken callback
if (tokenResponse != null) {
    val token = tokenResponse.accessToken
    val type = tokenResponse.tokenType
    
    // Example: Save to SharedPreferences
    saveToPrefs(token, type)
}

```

### refreshToken() (AuthSoundCloud)

The function accepts: clientID, clientSecret, refreshToken.

<details>
<summary>Detailed description of each passed value:</summary>

* clientID - this is your client ID value, you can see it in [your app list](https://soundcloud.com/you/apps)
* clientSecret - this is your client secret value, you can see it in [your app list](https://soundcloud.com/you/apps)
* refreshToken - this is the refresh token value you received and saved during the previous token exchange or refresh.

</details>

The refreshToken() method is used to obtain a new access token when the current one expires, without forcing the user to go through the full authorization flow again.

<details>
<summary>What the function does:</summary>

1. Create a refresh request:

* The function prepares a POST request to the SoundCloud OAuth server with `grant_type=refresh_token`.

2. Authentication:

* It sends your `client_id` and `client_secret` along with the `refresh_token` to prove the request is authorized.

3. Update tokens:

* Upon a successful response, the function receives a new `access_token` and potentially a new `refresh_token`.

4. Callback:

* The result is passed back via a callback, providing a new `SoundCloudTokenResponse` object.

</details>

Usage example:

```kotlin
val scAuth = AuthSoundCloud()

scAuth.refreshToken(
    clientID = "your_client_ID",
    clientSecret = "your_client_secret",
    refreshToken = "your_saved_refresh_token"
) { tokenResponse, error ->
    if (tokenResponse != null) {
        // Success: Update your saved tokens in SharedPreferences
        saveTokenData(
            tokenResponse.accessToken,
            tokenResponse.tokenType,
            tokenResponse.refreshToken
        )
    } else if (error != null) {
        // Handle error: usually means the user needs to log in again
    }
}

```

### signOut() (AuthSoundCloud)

The function accepts: accessToken.

<details>
<summary>Detailed description of each passed value:</summary>

* accessToken - the current access token of the user you want to sign out. This token will be invalidated on the SoundCloud server.

</details>

The `signOut()` method is used to securely terminate the user's session. It informs SoundCloud that the specific access token should no longer be valid.

<details>
<summary>What the function does:</summary>

1. **Prepare JSON body**:

* The function wraps the `access_token` into a JSON object.
* It uses the `.toMediaTypeOrNull()` extension to safely define the request as `application/json`.

2. **Revoke session**:

* It sends a POST request to `https://secure.soundcloud.com/sign-out`.

3. **Status Handling**:

* **200/204 Success**: The session was successfully closed on the server.
* **401 Unauthorized**: The token is already invalid or expired (treated as a successful sign-out for the application).

4. **Local Cleanup**:

* Regardless of the server response, you should clear your local storage (SharedPreferences) after calling this function to complete the logout.

</details>

**Usage example:**

```kotlin
val scAuth = AuthSoundCloud()

scAuth.signOut(currentAccessToken) { success, error ->
    if (success) {
        // Clear your SharedPreferences here
        clearTokenData()
    } else {
        // error
    }
}

```