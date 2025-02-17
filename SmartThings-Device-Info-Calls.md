Unlike those which require the Installed Apps Proxy, device info calls are made directly to the endpoint.

> **Note**: Some responses may contain extra info which is not documented here, this document only contains what uTag is aware of and uses.

## Device Info
Gets info about a device for a user
### Request
`GET https://client.smartthings.com/device/<device id>`
### Headers
| Key | Type | Value |
| ---- | ---- | ---- |
| Authorization | String | `Bearer <access token> ` |
### Response
| Key | Type | Value |
| ---- | ---- | ---- |
| `ownerId` | String | The ID of the owner of this device |
| `deviceId` | String | The ID of this device |
| `name` | String | Static name of the device |
| `label` | String | User-set name of the device |
| `icons` | Icons | Icons for various states of this device |
| `bleD2D` | BleD2D | BLE related info for this device (if it's a BLE device) |
| `components` | JSON Array | List of Components this device supports |
| `ocfDeviceType` | String | Open Connectivity Foundation device type |
#### Icons
| Key | Type | Value |
| ---- | ---- | ---- |
| `coloredIcon` | String | Icon used when connected |
| `disconnectedIcon` | String | Icon used when disconnected |
#### BleD2D
| Key | Type | Value |
| ---- | ---- | ---- |
| `encryptionKey` | String | Base64 encoded encryption key |
| `metadata` | Metadata | BLE related metadata |
#### Metadata
| Key | Type | Value |
| ---- | ---- | ---- |
| `privacyIdPoolSize` | Integer | Size of pool of generated [Privacy IDs](https://github.com/KieronQuinn/uTag/wiki/BLE-Privacy-ID) |
| `privacyIdSeed` | String | Base64 encoded seed used to generate Privacy IDs |
| `privacyIdInitialVector` | String | Base64 encoded IV used to generate Privacy IDs |
| `battery` | Battery | Battery information |
| `shareable` | Shareable | Whether the Tag is shared and which members have access |
| `searchingStatus` | String | The current searching state of the Tag, either `searching` or `stop` |
| `e2eEncryption` | Boolean Object | Whether E2E encryption is enabled |
| `remoteRing` | Boolean Object | Whether the Tag is marked as ringing on the network |
| `petWalking` | Boolean Object | Whether the Tag is marked as having pet walking when double pressed enabled on the network |
| `onboardedBy` | Onboarded By | Info on who set this Tag up (the owner) |
| `vendor` | Vendor | Vendor information |
#### Battery
| Key | Type | Value |
| ---- | ---- | ---- |
| `level` | String | Battery level, either `VERY_LOW`, `LOW`, `MEDIUM` or `FULL` |
| `updated` | Long | Timestamp of last update
#### Shareable
| Key | Type | Value |
| ---- | ---- | ---- |
| `enabled` | Boolean | Whether sharing with any member is enabled |
| `members` | JSON Array | List of Members shared with |
#### Shareable Member
| Key | Type | Value |
| ---- | ---- | ---- |
| `saGuid` | String | ID of member |
| `agreementVersion` | String | Version of the agreement they agreed to (currently `1.0.0`) |
#### Boolean Object
| Key | Type | Value |
| ---- | ---- | ---- |
| `enabled` | Boolean | The actual state |
#### Onboarded By
| Key | Type | Value |
| ---- | ---- | ---- |
| `saGuid` | String | ID of user who set the Tag up |
#### Vendor
| Key | Type | Value |
| ---- | ---- | ---- |
| `mnId` | String | ID of vendor |
| `setupId` | String | ID of device from setup |
| `modelName` | String | Model name of device |
#### Component
| Key | Type | Value |
| ---- | ---- | ---- |
| `capabilities` | JSON Array | List of Capabilities this device supports |
#### Capability
| Key | Type | Value |
| ---- | ---- | ---- |
| `id` | String | ID of capability |
| `version` | Integer | Version of this capability, if applicable |


## Device List
Gets all devices for a user
### Request
`GET https://client.smartthings.com/devices/`
### Headers
| Key | Type | Value |
| ---- | ---- | ---- |
| Authorization | String | `Bearer <access token> ` |
### Response
| Key | Type | Value |
| ---- | ---- | ---- |
| `items` | JSON Array | List of devices, as above |