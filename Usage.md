## REST API

> The code will take a few seconds to finish initializing on boot. The built-in LED will flash a few times, then stay on for a while until it flashes again and then dims. You may then use the REST API to control the PINs.

- Read digital PIN 13: `/arduino/digital/13`
- Set digital PIN 13 to **HIGH**: `/arduino/digital/13/1`
- Read analog PIN 2: `/arduino/analog/2`
- Set PIN 13 mode to **INPUT**: `/arduino/mode/13/0`
- Set PIN 13 mode to **OUTPUT**: `/arduino/mode/13/1`
- Set PIN 13 mode to **INPUT_PULLUP**: `/arduino/mode/13/2`

#### You can also read/write **pre-mapped variables** via key name:

- Ping your device to see if it's ready: `/arduino/ping`
- Read value for key **MyAwesomeKey**: `/arduino/read/MyAwesomeKey`
- Update value for key **MyAwesomeKey**: `/arduino/update/MyAwesomeKey/123.45`
- List available keys **(disabled by default)**: `/arduino/list`
- Remove value for key **MyAwesomeKey** **(non-reversale, disabled by default)**: `/arduino/remove/MyAwesomeKey`

#### The feedback will be in **JSON** format, e.g.:

```
{"api":1,"status":"ok","pin":13,"value":0,"mode":1}
{"api":1,"status":"ok","key":"count","value":134.65}
```

## Code Example

#### Arduino:

- Arduino IDE 1.8.0 or above is required.
- Check out `File > Examples > DuoKit` in your Arduino IDE.

#### DuoKit Browser (iOS):

- An example that utilizes Apple's Bonjour service to look for available **DuoKit enabled** boards within LAN, then load the Basic-sketch-enabled ones with pre-defined UI settings.
- Xcode 8.0 or above is required.
- See `/src/Example/iOS/DuoKit Browser/DuoKit Browser.xcworkspace`.