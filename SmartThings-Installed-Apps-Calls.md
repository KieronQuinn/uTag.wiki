## Installed Apps Proxy

All requests to the SmartThings API go via the "installed apps" proxy, which is a single endpoint which proxies calls to the actual API. As a result, only some raw endpoints are known, and it's recommended that the proxy is used. Where the raw endpoint is known, it is noted as an "equivalent URL".

### Getting the proxy URL

#### Request

`GET https://api.smartthings.com/installedapps`

#### Query Parameters

| Key       | Type    | Value  |
| --------- | ------- | ------ |
| `allowed` | Boolean | `true` |

#### Headers

| Key           | Type   | Value                    |
| ------------- | ------ | ------------------------ |
| Authorization | String | `Bearer <access token> ` |

#### Response

`items` list with objects containing:

| Key              | Type   | Value            |
| ---------------- | ------ | ---------------- |
| `installedAppId` | String | Installed App ID |
| `ui`             | UI     | UI object        |
| `owner`          | Owner  | Owner object     |

The UI object has:

| Key        | Type   | Value     |
| ---------- | ------ | --------- |
| `pluginId` | String | Plugin ID |

And the owner object has:

| Key       | Type   | Value    |
| --------- | ------ | -------- |
| `ownerId` | String | Owner ID |
> **Note:** This response has several other fields and objects, which we don't need to use.

The plugin ID for FME is `com.samsung.android.plugin.fme`, so select the `installedAppId` for that plugin ID and the owner ID (UUID) of the user (you can get this by using the user info call)

### Making Proxy Requests

Now we have the installed app ID, requests are made to `https://api.smartthings.com/installedapps/<installed app ID>/execute`. The requests contain a body with a `client` and `body` object, the standard format is:

### Request

`POST https://api.smartthings.com/installedapps/<installed app ID>/execute`

### Headers

| Key           | Type   | Value                    |
| ------------- | ------ | ------------------------ |
| Authorization | String | `Bearer <access token> ` |

### Body

| Key      | Type        | Value        |
| -------- | ----------- | ------------ |
| `client` | JSON Object | Client info  |
| `body`   | JSON Object | Request body |

#### Client

| Key                  | Type       | Value                                                                                |
| -------------------- | ---------- | ------------------------------------------------------------------------------------ |
| `displayMode`        | String     | Either `LIGHT` or `DARK` for the device theme                                        |
| `language`           | String     | Locale language tag, eg. `en`                                                        |
| `mobileDeviceId`     | String     | Randomly generated Android ID, as was used during login                              |
| `os`                 | String     | `Android`                                                                            |
| `samsungAccountId`   | String     | The user's ID, which was returned during login                                       |
| `supportedTemplates` | JSON Array | `"BASIC_V1", "BASIC_V2", "BASIC_V3", "BASIC_V4", "BASIC_V5", "BASIC_V6", "BASIC_V7"` |
| `timeZoneOffset`     | String     | Offset from UTC in the format `UTC±HH:MM`. If UTC, use `UTC+00:00` **not** `Z`       |
| `version`            | String     | Version of SmartThings, eg. `1.8.21.28`                                              |

#### Body

| Key              | Type   | Value                                                     |
| ---------------- | ------ | --------------------------------------------------------- |
| `requester`      | String | User ID                                                   |
| `requesterToken` | String | Auth token **without** Bearer                             |
| `method`         | String | Actual request method, eg. `PUT`                          |
| `uri`            | String | Actual request URI, relative                              |
| `encodedHeaders` | String | Base64 encoded headers of the actual request, if provided |
| `encodedBody`    | String | Base64 encoded body of the actual request, if provided    |

> **Note**: Where specified, some requests also have additional parameters. These are simply included in the body object, as key value pairs.

### Response

| Key          | Type   | Value                       |
| ------------ | ------ | --------------------------- |
| `statusCode` | Int    | Actual response status code |
| `requestId`  | String | ID of request               |
| `message`    | String | Actual payload of call      |

> **Note**: All responses listed below are just the actual payload, so you must handle extracting it from the proxy response. Some responses may contain extra info which is not documented here, this document only contains what uTag is aware of and uses.

## Get User Options

Gets current user policy agreements

### Method

`GET`

### URI

`/user/options`

### Additional Parameters

| Key                | Type       | Value                                    |
| ------------------ | ---------- | ---------------------------------------- |
| `saCountryCode`    | String     | Locale country code, eg. `GB`            |
| `fmmAgreement`     | Boolean    | `true`                                   |
| ### Response       |            |                                          |
| Key                | Value      |                                          |
| ----               | ----       | ----                                     |
| `fmmAgreement`     | Boolean    | Whether the user has agreed to FMM terms |
| `fmmAgreementUrls` | JSON Array | List of agreement payloads               |

#### Agreement payload

| Key      | Type    | Value                                         |
| -------- | ------- | --------------------------------------------- |
| `type`   | String  | Agreement type, eg. `service.location`        |
| `agreed` | Boolean | Whether the user has agreed to this agreement |

## Set User Options

Sets current user policy agremeents

### Method

`POST`

### URI

`/user/options`

### Additional Parameters

| Key                | Type    | Value                                            |
| ------------------ | ------- | ------------------------------------------------ |
| `ppVersion`        | String  | Version of the privacy policy, currently `1.0.0` |
| `saCountryCode`    | String  | Locale country code, eg. `GB`                    |
| `fmmAgreement`     | Boolean | `true`                                           |
| `encodedAgreement` | String  | Base64 encoded list of Agreement payloads        |

## Set Sharable

Sets whether a Tag has its location shared with other household members

### Method

`PUT`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/shareable`

### Body

| Key       | Type    | Value                     |
| --------- | ------- | ------------------------- |
| `enabled` | Boolean | Whether to share location |

## Set Sharable Members

Allows a shared Tag to be accessible by another household member (this is basically an opt-in, despite the name)

### Method

`POST`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/sharable/members`

### Body

| Key                | Type   | Value                                |
| ------------------ | ------ | ------------------------------------ |
| `saGuid`           | String | The user's ID                        |
| `agreementVersion` | String | Version of policy, currently `1.0.0` |

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/shareable/members`

## Get Location

Gets a location and encryption keys for a given Tag

### Method

`GET`

### URI

`/trackers/geolocation`

### Additional Parameters

| Key      | Type   | Value         |
| -------- | ------ | ------------- |
| `stDids` | String | Tag device ID |

### Response

| Key        | Type       | Value                     |
| ---------- | ---------- | ------------------------- |
| `items`    | JSON Array | List of geolocation items |
| `keyPairs` | JSON Array | List of keypair items     |

#### Geolocation Items

| Key            | Type       | Value                             |
| -------------- | ---------- | --------------------------------- |
| `deviceId`     | String     | Tag device ID                     |
| `resultCode`   | Integer    | Result code for this specific Tag |
| `geoLocations` | JSON Array | List of tag geolocations          |

#### KeyPair

| Key          | Type   | Value                                              |
| ------------ | ------ | -------------------------------------------------- |
| `userId`     | String | The user's ID                                      |
| `privateKey` | String | Base64 encoded private key                         |
| `publicKey`  | String | Base64 encoded public key                          |
| `iv`         | String | Base64 encoded IV                                  |
| `regDate`    | String | Time the encryption PIN was set (`yyyyMMddHHmmss`) |

#### Tag Geolocation

| Key               | Type             | Value                                                                                                                    |
| ----------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `latitude`        | String           | The Tag's latitude, which may be encrypted                                                                               |
| `longitude`       | String           | The Tag's longitude, which may be encrypted                                                                              |
| `method`          | String           | The method of location retreival, usually taken from the provider                                                        |
| `accuracy`        | String           | The accuracy of the location                                                                                             |
| `speed`           | String           | The speed at the time the location was taken (not always provided)                                                       |
| `rssi`            | String           | The RSSI of the Tag when the location was sent (not always provided)                                                     |
| `batteryLevel`    | String           | The battery level of the Tag when the location was sent. One of `VERY_LOW`, `LOW`, `MEDIUM` or `FULL`                    |
| `lastUpdateTime`  | Long             | Timestamp of location update                                                                                             |
| `valid`           | Boolean          | Whether the location is valid                                                                                            |
| `nearby`          | Boolean          | Whether the Tag was nearby at the time of the update (not always provided)                                               |
| `onDemand`        | Boolean          | Whether the location update was in response to a manual refresh (not always provided)                                    |
| `d2dStatus`       | String           | The connection status at the time of the location update, one of `BLE_SCANNED` or `GATT_CONNECTED` (not always provided) |
| `findNode`        | Find Node        | Info about the node which sent this update (not always provided)                                                         |
| `connectedUser`   | Connected User   | Info about the user who sent this update (not always provided)                                                           |
| `connectedDevice` | Connected Device | Info about the device which sent this update (not always provided)                                                       |

#### Find Node

| Key    | Type        | Value                                                                               |
| ------ | ----------- | ----------------------------------------------------------------------------------- |
| `host` | Device Type | One of `GALAXY_PHONE`, `GALAXY_TABLET`, `NONE_GALAXY_PHONE` or `NONE_GALAXY_TABLET` |

#### Connected User

| Key  | Type   | Value   |
| ---- | ------ | ------- |
| `id` | String | User ID |

#### Connected Device

| Key  | Type   | Value     |
| ---- | ------ | --------- |
| `id` | String | Device ID |

### Decrypting location

If the location is encrypted, you can decrypt it using the keypair and PIN. 

- To get the decryption key, first you need to work out if it's a v1 or v2 key. If the private key base64 ends in `_v2`, it's a v2 key, otherwise it's v1. Subsequent uses of this base64 value will assume this suffix is removed.
- If the key is a v2 key, append the PIN to the user ID. Otherwise, make no changes
- Take the SHA-256 hash of this value and use it as an AES key, together with the decoded IV value and the `AES/CBC/PKCS5Padding` transformation to decrypt the encryption key.
- Take this decrypted key and use it as a EC private key, with the `ECIES` transformation to create the decryption cipher.
- This cipher can now decrypt both the latitude and the longitude.

## Send Location

Send a Tag's location to the server. The Tag must belong to the user.

### Method

`POST`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/geolocations`

### Body

| Key               | Type             | Value                                                                                              |
| ----------------- | ---------------- | -------------------------------------------------------------------------------------------------- |
| `nearby`          | Boolean          | Whether the Tag is currently nearby                                                                |
| `d2dStatus`       | String           | The connection status at the time of the location update, one of `BLE_SCANNED` or `GATT_CONNECTED` |
| `connectedUser`   | Connected User   | Info about the user who sent this update, same as above                                            |
| `connectedDevice` | Connected Device | Info about the device which sent this update, same as above                                        |
| `geolocation`     | Tag Geolocation  | Tag location information. **Note:** This is NOT the same object as above                           |

#### Tag Geolocation

| Key         | Type    | Value                                                                      |
| ----------- | ------- | -------------------------------------------------------------------------- |
| `latitude`  | String  | The Tag's latitude, never encrypted                                        |
| `longitude` | String  | The Tag's longitude, never encrypted                                       |
| `method`    | String  | The method of location retreival, usually taken from the provider          |
| `accuracy`  | String  | The accuracy of the location                                               |
| `battery`   | String  | The battery level of the Tag. One of `VERY_LOW`, `LOW`, `MEDIUM` or `FULL` |
| `timeStamp` | Long    | Timestamp of location update                                               |
| `valid`     | Boolean | Whether the location is valid                                              |

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/geolocations`

## Get Location History

Retreive a Tag's location history. History is stored for ~ 7 days.

### Method

`GET`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/geolocations`

### Query Parameters

| Key         | Type    | Value                                                       |
| ----------- | ------- | ----------------------------------------------------------- |
| `order`     | String  | `asc` or `dsc`                                              |
| `isSummary` | Boolean | Set to `true` to provide less information, `false` for more |
| `startTime` | Long    | Start time for history                                      |
| `endTime`   | Long    | End time for history                                        |
| `limit`     | Integer | Limit to number of history items, max 500                   |

> **Note**: If you have a day with over 500 items, you can effectively page requests by setting the start time to be 1ms after the last item from the previous response.

### Response

| Key            | Type       | Value                                |
| -------------- | ---------- | ------------------------------------ |
| `geolocations` | JSON Array | List of geolocation items (as above) |

> **Note**: This response does not include the encryption key pair, but the location(s) may be encrypted. You will need to make a request to the regular location endpoint to retreive the key pair, and decrypt each location as required.

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/geolocations`

## Delete Location History

Deletes a Tag's location history. It does not seem to be possible to delete just one item, only all of them.

### Method

`DELETE`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/geolocations`

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/geolocations`

## Set Tag Ringing

Marks a Tag to ring on the network. When the Tag is next pinged, it will update to this state.

### Method

`PUT`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/ring`

### Body

| Key       | Type   | Value                    |
| --------- | ------ | ------------------------ |
| `command` | String | Either `start` or `stop` |

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/ring`

## Set Searching

Marks a Tag as searching on the network. When the Tag is next pinged, the user will get a push notification to tell them it's been found.

### Method

`PUT`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/searchingstatus`

### Body

| Key               | Type   | Value                        |
| ----------------- | ------ | ---------------------------- |
| `searchingStatus` | String | Either `searching` or `stop` |

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/searchingstatus`

## Get Lost Mode

Gets whether a Tag is currently marked as "lost" with info on the owner and how to contact them. 

### Method

`GET`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/lostmode`

### Response

| Key           | Type    | Value                                        |
| ------------- | ------- | -------------------------------------------- |
| `enabled`     | Boolean | Whether lost mode is enabled                 |
| `messageType` | String  | Either `PREDFINED` or `CUSTOM` (unsupported) |
| `message`     | String  | One of the message keys listed below         |
| `phoneNumber` | String  | Contact info for the owner (optional)        |
| `email`       | String  | Email for the user                           |

### Messages

| Key                                                                                       | Message (English)                                                          |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `DREAM_SACP_BODY_THIS_SMARTTAG_HAS_BEEN_LOST`                                             | This SmartTag has been lost.                                               |
| `DREAM_SACP_BODY_THIS_IS_A_LOST_ITEM_THATS_IMPORTANT_TO_ME_SO_PLEASE_HELP_ME_GET_IT_BACK` | This is a lost item that's important to me, so please help me get it back. |
| `DREAM_SACP_BODY_IM_TRACKING_THIS_ITEM_AND_TRYING_TO_FIND_IT_SO_PLEASE_CONTACT_ME`        | I'm tracking this item and trying to find it, so please contact me.        |
| `DREAM_SACP_BODY_PLEASE_CONTACT_ME_AND_HELP_MY_LOST_PET_COME_BACK_HOME`                   | Please contact me and help my lost pet come back home.                     |

> **Note**: Although an option for a custom message type is provided, and sending a custom message in the message field works, it does not show up on the lost info page nor in the official Samsung apps, so is considered unsupported.

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/lostmode`

## Set Lost Mode

Sets whether a Tag is currently marked as "lost" with info on the owner and how to contact them.

### Method

`PUT`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/lostmode`

### Body

Same as Get Lost Mode response

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/lostmode`

## Set E2E Encryption

Sets whether end to end encryption is enabled for a Tag

### Method

`PUT`

### URI

`/trackerapi`

### Extra URI

`/trackers/<device id>/e2eencryption`

### Body

| Key       | Type    | Value                                    |
| --------- | ------- | ---------------------------------------- |
| `enabled` | Boolean | Whether E2E encryption should be enabled |

> **Important**: You must also set the E2E encryption flag on the Tag via BLE, or location updates from other Samsung devices will **not** work.

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/e2eencryption`

## Set Favourites

Sets the user's favourite Tags, which in uTag are used to know which Tags to always display on the map.

### Method

`POST`

### URI

`/devices/favourites`

### Additional Parameters

| Key                | Type   | Value                                  |
| ------------------ | ------ | -------------------------------------- |
| `encodedFavorites` | String | Base64 encoded list of favourite items |

#### Favourite Item

| Key     | Type    | Value     |
| ------- | ------- | --------- |
| `order` | Integer | Index     |
| `stDid` | String  | Device ID |

## Set Button Options

Sets what the double pressing the Tag button is currently set to do on the server. This is only used by the official Samsung apps, since it relies on FMM. uTag only uses it to disable these functions so the custom ones can work.

### Method

`PUT`

### URI

`/trackers/<device id>/button/options`

### Body

| Key          | Type    | Value                                                       |
| ------------ | ------- | ----------------------------------------------------------- |
| `petWalking` | Boolean | Whether double pressing the button should start pet walking |
| `remoteRing` | Boolean | Whether double pressing the button should start find device |

### Equivalent URL

`https://client.smartthings.com/chaser/trackers/<device id>/button/options`

## Get Devices

Get information on FMM devices. This is only used by uTag to get FMM-related info, for actual Tag info use the direct API calls.

### Method

`GET`

### URI

`/devices`

### Response

| Key                  | Type       | Value                                                                         |
| -------------------- | ---------- | ----------------------------------------------------------------------------- |
| `ownerId`            | String     | The ID of the current user                                                    |
| `devices`            | JSON Array | List of device objects                                                        |
| `favorites`          | JSON Array | List of favourite items (as above)                                            |
| `favoritesTimestamp` | String     | Timestamp of last change to favourites                                        |
| `members`            | JSON Array | List of other members with access to any Tag (not provided if there are none) |

### Device

| Key                | Type    | Value                                                                              |
| ------------------ | ------- | ---------------------------------------------------------------------------------- |
| `saGuid`           | String  | GUID of device (if applicable)                                                     |
| `fmmDevId`         | String  | FMM ID of device (if applicable)                                                   |
| `locationType`     | String  | Type of device (Tags are `TRACKER`)                                                |
| `stDevName`        | String  | Name of FMM device (if applicable)                                                 |
| `stOwnerId`        | String  | ID of owner of device                                                              |
| `stDid`            | String  | Device ID (if applicable)                                                          |
| `shareGeolocation` | Boolean | Whether this Tag has location sharing to the current user enabled (if applicable)  |
| `mutualAgreement`  | Boolean | Whether the current user has agreed to share location with the Tag (if applicable) |

> **Note**: FMM devices (phones & tablets) omit Tag related IDs fields, Tags do not have a FMM device ID.

### Member

| Key         | Type   | Value          |
| ----------- | ------ | -------------- |
| `saGuid`    | String | GUID of member |
| `stOwnerId` | String | ID of member   |
| `name`      | String | Name of member |
