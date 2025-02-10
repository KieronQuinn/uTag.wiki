uTag has an option to use Passive Mode, which disables most Tag functionality but allows tracking to continue working. Crucially, in this state, other Samsung devices can also submit location updates for your Tag, which may be useful to you if you wish to disable location updates from your device.

> **Note**: You can disable Passive Mode for a Tag at any time, without needing to be in range of your Tag. 

## Functionality Disabled in Passive Mode

|Functionality|Alternative|
|----|----|
|Search Nearby|Tempoarily disable passive mode|
|Ring Tag|Tempoarily disable passive mode|
|Find my Device|None|
|Custom Automations|Use regular automations (requires a nearby Samsung device)|
|Custom Lost Mode URL|Use regular lost mode (tempoarily disable passive mode to reset Lost Mode URL)|


## Prevent Overmature Offline

In the advanced settings of uTag, there is an option to prevent overmature offline. When enabled, uTag will periodically connect to your Tag when it is in range, before immediately disconnecting again. **This prevents it appearing on Unknown Tag Scans for other people**, but may reduce the number of location updates from other Samsung devices (since it may show as connected) and use more battery. 