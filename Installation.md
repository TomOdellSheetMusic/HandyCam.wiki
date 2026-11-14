# Installation

## Requirements

* An Android device running Android 10 (API 29) or newer. Camera features, screen capture, codecs, and supported resolutions depend on the device.
* OBS Studio and the [DroidCam OBS plugin](https://droidcam.app/obs/) on the computer. The plugin has its own OS and OBS version requirements; follow its installation instructions.
* A trusted local network for Wi-Fi, or a USB cable and Android USB debugging for USB. The app still listens on Wi-Fi when using USB.

## Install the app

1. Download a release APK from [HandyCam releases](https://github.com/TomOdellSheetMusic/HandyCam/releases). An APK is installed on the phone; an AAB is intended for app distribution and is not installed directly in the same way.
2. Open the APK on the phone and allow installation from the source if Android asks. Install and launch HandyCam.
3. Allow camera and microphone access when prompted. On Android 13 and later, allow notifications so service and remote-start notices are visible. Screen sharing requests separate consent when started.
4. Install the DroidCam OBS plugin for your OBS version and restart OBS if required. See the [plugin installation page](https://droidcam.app/obs/).

An APK signed with a different key cannot update an existing installation. Use releases signed by the same publisher for upgrades; locally built debug-signed APKs may not be compatible. See [Building and Contributing](Building-and-Contributing).

## Devices tested by the project

The repository lists Samsung S22 (Android 15), S20 (Android 12), and A50 (Android 11). This is not a guarantee for every resolution, lens, or codec. Reports for other devices are welcome.

Continue to [Connecting to OBS](Connecting-to-OBS).
