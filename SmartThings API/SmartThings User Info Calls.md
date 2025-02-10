Unlike those which require the Installed Apps Proxy, user info calls are made directly to the endpoint.

> **Note**: Some responses may contain extra info which is not documented here, this document only contains what uTag is aware of and uses.

## User Info
Gets info about the current user
### Request
`GET https://auth.api.smartthings.com/users/me`
### Headers
| Key | Type | Value |
| ---- | ---- | ---- |
| Authorization | String | `Bearer <access token> ` |
### Response
| Key           | Type   | Value                    |
| ------------- | ------ | ------------------------ |
| `uuid`        | String | The user's UUID          |
| `username`    | String | The user's username      |
| `email`       | String | The user's email address |
| `fullName`    | String | The user's full name     |
| `givenName`   | String | The user's forename      |
| `familyName`  | String | The user's surname       |
| `countryCode` | String | The user's country code  |

