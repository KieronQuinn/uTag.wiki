Privacy IDs (sometimes called private IDs) are the IDs used by SmartTags in the service data. They identify the Tags on a short-term basis, and are known to both the Tags and the server. This means that Tag location updates can be anonymous, but as the ID changes often it cannot be used to track the owner long-term by other people.

How long a private ID is used for depends on the [Tag State](https://github.com/KieronQuinn/uTag/wiki/BLE-Service-Data#tag-state):

|Tag State|Privacy ID Duration|
|----|----|
|Premature Offline|15 minutes|
|Offline|15 minutes|
|Overmature offline|24 hours|

The reasoning here appears to be that a Tag that's in the Overmature Offline state is no longer with its owner, and thus using a privacy ID for a longer duration isn't detrimental to the owner's privacy.

Tags randomly pick a privacy ID from a "pool" of IDs, which are based on a hash of an encryption key generated during provisioning. The [Device Info](https://github.com/KieronQuinn/uTag/wiki/SmartThings-Device-Info-Calls#device-info) response contains all the information needed to re-generate this pool, as happens when SmartThings is signed into on a new device.

Once you have the pool of privacy IDs for a Tag, you can check if the pool contains the current privacy ID of a Tag to see if it's the same Tag as was used to generate the pool.

## Re-generating a Privacy ID pool

In order to re-generate a Privacy ID pool, you will need four fields from the [Device Info](https://github.com/KieronQuinn/uTag/wiki/SmartThings-Device-Info-Calls#device-info) call:

|Key|Path|Type|Value|
|----|----|----|----|
|`encryptionKey`|`bleD2D`|String|Base64 encoded encryption key|
|`privacyIdPoolSize`|`bleD2D` > `metadata`|Integer|Size of pool|
|`privacyIdSeed`|`bleD2D` > `metadata`|String|Base64 encoded seed|
|`privacyIdInitialVector`|`bleD2D` > `metadata`|String|Base64 IV|

### Usage

Kotlin code of using these fields:

<!---
//"bleAuthentication" for BLE, "signing" for signature verification
-->

```kotlin
@OptIn(ExperimentalStdlibApi::class)
private fun getPool(
	encryptionKey: String,
	privacyIdPoolSize: Int,
	privacyIdSeed: String,
	privacyIdInitialVector: String
): Set<String> {
	val iv = Base64.decode(privacyIdInitialVector, Base64.DEFAULT)
	val key = Base64.decode(encryptionKey, Base64.URL_SAFE)
	val privacyIdKey = generatePrivacyIdKey(key)
	val seed = Base64.decode(privacyIdSeed, Base64.DEFAULT)
	val keySpec = SecretKeySpec(privacyIdKey, "AES")
	val privacyCipher = Cipher.getInstance("AES/CBC/PKCS5Padding").apply {
		init(Cipher.ENCRYPT_MODE, keySpec, IvParameterSpec(iv))
	}
	val pool = HashSet<String>()
	val pid = ByteArray(seed.size + 4)
	for (index in 0 until privacyIdPoolSize) {
		val highByte = (index shr 8 and 0xFF).toByte()
		val lowByte = (index and 0xFF).toByte()
		pid[0] = highByte
		pid[1] = lowByte
		seed.copyInto(pid, destinationOffset = 2)
		pid[seed.size + 2] = highByte
		pid[seed.size + 3] = lowByte
		val privacyId = privacyCipher.doFinal(pid).toHexString()
		pool.add(privacyId.substring(0, 16))
	}
	return pool
}

private fun generatePrivacyIdKey(encryptionKey: ByteArray): ByteArray {
	return hash(encryptionKey.copyOf(16), "privacy".toByteArray(StandardCharsets.UTF_8))
}

private fun hash(encryptionKey: ByteArray, key: ByteArray): ByteArray {
	val padding = 1.toBigEndianByteArray()
	val concat = encryptionKey + padding + key
	return MessageDigest.getInstance("SHA-256").run {
		digest(concat)
	}.copyOf(16)
}

private fun Int.toBigEndianByteArray(): ByteArray {
	return ByteBuffer.allocate(Int.SIZE_BYTES)
		.order(ByteOrder.BIG_ENDIAN)
		.putInt(this).array()
}
