Location updates can either be encrypted or unencrypted. A Tag's service data contains a flag which decides this.

## Location Updates
The actual call to the server for location updates is the same whether encrypted or not. The only difference is whether the latitude and longitude are encrypted. Multiple Tag locations can be sent in one call.

### Request
`POST https://<base URL>/geolocations`
### Headers
| Key | Type | Value |
| ---- | ---- | ---- |
| `Authorization` | String | `Bearer <token>` |
### Body
| Key        | Type       | Value                                                |
| ---------- | ---------- | ---------------------------------------------------- |
| `items`    | JSON Array | Array of Tag locations                               |
| `findNode` | Find Node  | Configuration information which was received earlier |

#### Tag Location
| Key | Type | Value |
| ---- | ---- | ---- |
| `geolocation` | Geolocation | Location information |
| `tagAdvertisement` | Tag Advertisement | Tag information |

#### Geolocation
| Key | Type | Value |
| ---- | ---- | ---- |
| `accuracy` | String | Accuracy of location |
| `battery` | String | Battery level of Tag, either `FULL`, `MEDIUM`, `LOW` or `VERY_LOW` |
| `latitude` | String | Latitude of location (encrypted if required) |
| `longitude` | String | Longitude of location (encrypted if required) |
| `method` | String | Method of location retreival |
| `rssi` | String | RSSI of Tag when the location was retrieved |
| `speed` | String | Speed of device when the location was retreived |
| `timeStamp` | Long | Unix timestamp when the location was retreived |
| `valid` | Boolean | `true` |

#### Tag Advertisement
| Key | Type | Value |
| ---- | ---- | ---- |
| `serviceData` | String | Base64 encoded service data |

> **Important**: Tag locations can only be sent when the Tag has been disconnected from another device for at least 15 minutes (the service data will show it in at least `OFFLINE` state). If the Tag does not meet this criteria, the location update will be rejected. To save on network calls, you should check the state of the Tag from the service data and only send when the Tag is in the required state.

## Location Encryption
There are several layers to sending an encrypted location. **It is vitally important that all of them are working**, since the server will **not** return an error for an incorrectly encrypted location, it will just fail to decrypt for the Tag's owner. **You should thoroughly test on your own Tags** before sending any locations for other Tags.

### Public Keys
#### Request
`GET https://<base URL>/v2/pubkeys"`
#### Headers
| Key | Type | Value |
| ---- | ---- | ---- |
| `Authorization` | String | `Bearer <token>` |
#### Query Parameters
| Key | Type | Value |
| ---- | ---- | ---- |
| `pid` | String | Base64, URL safe encoded privacy ID for Tag |
#### Response
| Key | Type | Value |
| ---- | ---- | ---- |
| `encryptedData` | String | Base64 encoded, encrypted data to decrypt with key & IV |
| `encryptedSecretKey` | String | Base64 encoded, encrypted key to use when decrypting data |
| `encryptedIv` | String | Base64 encoded, encrypted IV to use when decrypting data |

### Decrypting Keys
The above call returns data which needs to be decrypted with the keypair we generated earlier. Load the keypair, and use it to decrypt the secret key and IV from the response using the `RSA/ECB/PKCS1Padding` transformation.

Next, use the decrypted secret key and IV to create a cipher with the `AES/CBC/PKCS5Padding` transformation, and use it to decrypt the encrypted data from the response. You should be left with a JSON object:

| Key | Type | Value |
| ---- | ---- | ---- |
| `items` | JSON Array | List of responses |

#### Response Item

| Key | Type | Value |
| ---- | ---- | ---- |
| `pid` | String | Base64 encoded privacy ID for Tag |
| `result` | String | **Check this equals** `OK` |
| `encryptionEnabled` | Boolean | Whether the server is expecting encryption for this Tag |
| `pubKey` | String | Base64 encoded public key for Tag |

> **Important**: If the server's encryption flag does not match the Tag's, you should reject the location update since it could leak the user's location to the server if they have E2E encryption enabled but you send it unencrypted.

### Encrypting Locations
Finally, we can construct a cipher for each Tag and encrypt its location. This cipher uses the `EC` algorithm, and the `ECIES` transformation. On Android, it's constructed as follows:

```
val spec = X509EncodedKeySpec(encryptionKey)
val publicKey = KeyFactory.getInstance("EC", BouncyCastleProvider())
    .generatePublic(spec)
Cipher.getInstance("ECIES", BouncyCastleProvider()).apply {
    init(Cipher.ENCRYPT_MODE, publicKey)
}
```

Where `encryptionKey` is the public key for the Tag received above.

Use this to encrypt the latitude & longitude, encode them as Base64, and send them using the same request as above.