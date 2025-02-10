The SmartThings API has two authentication methods:

- Web-based auth, which provides a token which can be refreshed (this is used by SmartThings on non-Samsung devices)
- App-based auth, which requires a "user auth token", basically a master token for the Samsung Account which allows authenticating to various scopes (if you've used unofficial Google APIs, this is the equivalent of the AAS token). This is used on Samsung devices.
  Samsung Find's API has two authentication methods:
- Web-based auth, which provides a token which cannot be refreshed and expires after 24 hours. After this time the user must log back in again (not useful for our purposes).
- App-based auth, same as above.

Since we'll be using *both* the SmartThings and Samsung Find APIs, we'll be using the app-based auth approach. The same user auth token can then be used to authenticate to both as required, and also means that we can get new refresh tokens as required, bypassing the 90 day limit that's normally in place before login is required once again.

> Due to the normal app-based auth system on Samsung phones being entirely app based, this documentation and uTag uses some information from the *Windows* version of the Samsung Account app - which uses a ready made web-based login but provides a user auth token for further authentication.

## Sign in

The sign in URL contains an encrypted payload, which we need to generate.

### Entry Point

#### Request

`GET https://account.samsung.com/accounts/ANDROIDSDK/getEntryPoint`

#### Query Parameters

None

#### Response

| Key            | Type    | Value                                          |
| -------------- | ------- | ---------------------------------------------- |
| `signInURI`    | String  | Base URL used later to generate sign in URL    |
| `signOutURI`   | String  | Base URL used later to generate sign out URL   |
| `pkiPublicKey` | String  | Public key used in payload generation          |
| `chkDoNum`     | Integer | Used later in generation, always seems to be 1 |

### SVC Param

This is the payload which is sent, encrypted, in the sign in URL

| Key                                    | Type   | Value                                                                                                                                                                        |
| -------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `clientId`                             | String | `yfrtglt53o`                                                                                                                                                                 |
| `codeChallenge`                        | String | See below                                                                                                                                                                    |
| `codeChallengeMethod`                  | String | `S256`                                                                                                                                                                       |
| `competitorDeviceYNFlag`               | String | `Y` if Samsung device, `N` if not                                                                                                                                            |
| `countryCode`                          | String | Locale country code, lowercase (eg. `us`)                                                                                                                                    |
| `deviceInfo`                           | String | `Build.MANUFACTURER\|browser`, eg. `Google\|com.android.chrome`. The browser must be allowed by Samsung, other browsers will work but must be spoofed to one such as Chrome. |
| `deviceModelId`                        | String | Device model, eg. `Pixel 8 Pro`                                                                                                                                              |
| `deviceName`                           | String | Friendly name for device, eg. `Google Pixel 8 Pro`                                                                                                                           |
| `deviceOSVersion`                      | String | Android SDK version, eg. `35`                                                                                                                                                |
| `devicePhysicalAddressText`            | String | `ANID:<android ID>`, Android ID can be random hex string                                                                                                                     |
| `deviceType`                           | String | `APP`                                                                                                                                                                        |
| `deviceUniqueId`                       | String | Same Android ID as above (without `ANID`)                                                                                                                                    |
| `redirectUri`                          | String | `ms-app://s-1-15-2-4027708247-2189610-1983755848-2937435718-1578786913-2158692839-1974417358`                                                                                |
| `replaceableClientConnectYN`           | String | `N`                                                                                                                                                                          |
| `replaceableClientId`                  | String | Empty                                                                                                                                                                        |
| `replaceableDevicePhysicalAddressText` | String | Empty                                                                                                                                                                        |
| `responseEncryptionType`               | String | `1`                                                                                                                                                                          |
| `responseEncryptionYNFlag`             | String | `Y`                                                                                                                                                                          |
| `scope`                                | String | Empty                                                                                                                                                                        |
| `state`                                | String | See below                                                                                                                                                                    |
| `svcIptLgnID`                          | String | Empty                                                                                                                                                                        |
| `iosYNFlag`                            | String | `Y`                                                                                                                                                                          |

### Code Challenge

The code challenge is a random string of 43 characters. In the SVC param, provide a Base64 encoded SHA-256 hash of the string, and where required later in the authentication process, provide the original string.

### State

The state is a random string of 20 characters which is required later for decryption.

### Payload Encryption

- Take the SHA-256 hash of the string of `chkDoNum` and Base64 encode it
- Generate a random key of 16 bytes
- Use PBKDF2 to encrypt it, using the hash as the password, the key as the salt and `chkDoNum` as the number of iterations 
- Further encrypt this with the `pkiPublicKey`, which is a base64 encoded public key with the transformation `RSA/ECB/PKCS1Padding`
- Base64 encode this, which will become `svcEncKY`
- Generate a 16 byte IV, and use it with the PKBDF2 key from above to encrypt the SVC param with the transformation `AES/CBC/PKCS5Padding`
- Base64 encode this, which will become `svcEncParam`
- Convert the IV to a hex string, which will become `svcEncIv`

### URL Payload

Generated from the data above, URL encoded (escaped)

| Key           | Type   | Value                                  |
| ------------- | ------ | -------------------------------------- |
| `chkDoNum`    | String | From entry point response, as a string |
| `svcEncParam` | String | Encrypted SVC param from above         |
| `svcEncKY`    | String | Encrypted generated key from above     |
| `svcKeyIV`    | String | Hex encoded IV from above              |

### URL

Finally, we can now construct the login URL:

#### Base URL

From entry point response, eg. `https://account.samsung.com/accounts/ANDROIDSDK/signInGate`

#### Query Parameters

| Key        | Type   | Value                         |
| ---------- | ------ | ----------------------------- |
| `locale`   | String | Locale language tag, eg. `en` |
| `svcParam` | String | URL payload from above        |
| `mode`     | String | `C`                           |

### Login Response

After logging in, you will be redirected to the redirect URI (`ms-app://s-1-15-2-4027708247-2189610-1983755848-2937435718-1578786913-2158692839-1974417358`) with some query parameters:

| Key               | Type   | Value                                        |
| ----------------- | ------ | -------------------------------------------- |
| `code`            | String | Encrypted authorisation code                 |
| `api_server_url`  | String | Unused                                       |
| `auth_server_url` | String | Encrypted base URL to use for token requests |
| `state`           | String | Encrypted response data                      |
| `retValue`        | String | Encrypted user email address                 |

> **Note**: If you are using a desktop browser, the redirect will fail and you will need to retrieve the URI from the console

### Decrypt Login Response

- Decrypt the `state` from the response using the randomly generated `state` from your earlier generated SVC Param, using the `AES` algorithm.
- Use this decrypted state to decrypt the authorisation code, auth server URL and user email address with the same algorithm

## Obtaining User Auth Token

With this authorisation code and auth server URL, make a request to the authentication endpoint to get the user auth token.

#### Request

`POST <auth server URL>/auth/oauth2/v2/authorize`

#### Request Body

`application/x-www-form-urlencoded`

| Key                     | Type   | Value                                           |
| ----------------------- | ------ | ----------------------------------------------- |
| `grant_type`            | String | `authorization_code`                            |
| `client_id`             | String | `yfrtglt53o`                                    |
| `code`                  | String | Authorisation code from above                   |
| `code_verifier`         | String | Unhashed code challenge generated for SVC Param |
| `serviceType`           | String | `M`                                             |
| `username`              | String | User email address                              |
| `physical_address_text` | String | Android ID without `ANID:`                      |

#### Response

| Key              | Type   | Value                                      |
| ---------------- | ------ | ------------------------------------------ |
| `userauth_token` | String | User auth token for further authentication |
| `userId`         | String | The user's ID                              |

> Note the lack of refresh token - the user auth token cannot be refreshed, but never expires. It will only become invalid if the user logs out.

## Getting an API token

The process for getting a token for the Find API and SmartThings API is the same, but with different client IDs and scopes. These are:

| API                                                                                                                            | Client ID    | Scope            |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------ | ---------------- |
| Find                                                                                                                           | `27zmg0v1oo` | `offline.access` |
| SmartThings                                                                                                                    | `6iado3s6jc` | `iot.client`     |
| You will also need the user auth token from above, and the auth server URL. Once again, getting a token is a two-step process. |              |                  |

### Authorisation

Make a request to the authorisation endpoint, using the user auth token, client ID for the API you wish to use and scope.

#### Request

`GET <auth server URL>/auth/oauth2/v2/authorize`

#### Query Parameters

| Key                     | Type   | Value                             |
| ----------------------- | ------ | --------------------------------- |
| `response_type`         | String | `code`                            |
| `serviceType`           | String | `M`                               |
| `client_id`             | String | Client ID for the API (see above) |
| `code_challenge_method` | String | `S256`                            |
| `childAccountSupported` | String | `Y`                               |
| `userauth_token`        | String | User Auth Token from above        |
| `code_challenge`        | String | See below                         |
| `physical_address_text` | String | Android ID without `ANID:`        |
| `scope`                 | String | Scope for the API (see above)     |
| `login_id`              | String | The user's email                  |

#### Code Challenge

The code challenge is a random string of 43 characters. In the authorisation request, provide a Base64 encoded SHA-256 hash of the string, and in the token request provide the original string.

#### Response

| Key    | Type   | Value              |
| ------ | ------ | ------------------ |
| `code` | String | Authorisation code |

### Token

Using this code, we can make a request to the token endpoint to get the access token and refresh token.
`POST <auth server URL>/auth/oauth2/token`

#### Request Body

`application/x-www-form-urlencoded`

| Key                     | Type   | Value                                                       |
| ----------------------- | ------ | ----------------------------------------------------------- |
| `grant_type`            | String | `authorization_code`                                        |
| `client_id`             | String | Client ID for the API (see above)                           |
| `code`                  | String | Authorisation code from above                               |
| `code_verifier`         | String | Unhashed code challenge generated for authorisation request |
| `physical_address_text` | String | Android ID without `ANID:`                                  |

#### Response

| Key             | Type   | Value         |
| --------------- | ------ | ------------- |
| `access_token`  | String | Access token  |
| `refresh_token` | String | Refresh token |

## Refreshing Token

After a token has expired, you can use the refresh token to obtain a new one. This works for 90 days, until the refresh token expires. At that time, you can repeat the steps to get a new token using the user auth token.

#### Request

`POST <auth server URL>/auth/oauth2/token`

#### Request Body

`application/x-www-form-urlencoded`

| Key             | Type   | Value                             |
| --------------- | ------ | --------------------------------- |
| `grant_type`    | String | `refresh_token`                   |
| `client_id`     | String | Client ID for the API (see above) |
| `refresh_token` | String | The refresh token from above      |

#### Response

| Key             | Type   | Value                  |
| --------------- | ------ | ---------------------- |
| `access_token`  | String | Your new access token  |
| `refresh_token` | String | Your new refresh token |

> **Note**: A refresh token can only be used once, and is replaced with the new one in this response. Losing this token will mean you need to get new tokens using the user auth token.

## Sign Out

To properly revoke the user auth token, you should try to use the sign out process where possible. Repeat the process used to generate the sign in URL, but rather than using `signInURI`, use `signOutURI`. When the process is complete, the user will be redirected to the same redirect URI, with `result=true` as a query parameter.