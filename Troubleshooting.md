# Troubleshooting

## OBS cannot connect or discover the phone

* Confirm the stream is running in HandyCam and that OBS has the **DroidCam OBS** plugin installed. Restart OBS after installing the plugin.
* For Wi-Fi, check the phone's displayed IP and streaming port, and try entering them manually. The browser-control port is a different port. Both devices must be able to reach one another; guest Wi-Fi, VPNs, firewalls and client isolation can interfere.
* For USB, check the data cable, USB debugging, the phone's authorization prompt and OS drivers. `adb devices` should list an authorized device. See [Connecting to OBS](Connecting-to-OBS).
* If another app uses the stream port, choose another port while stopped and configure the plugin to match.

## No video, missing lens, or unexpected framing

Check camera permission, close other camera apps, and retry with a common resolution such as 720p and 30 fps. Try both MJPEG and AVC, stopping the stream before switching codec. Camera and encoder combinations are device-specific; a physical lens listed by Android may not support every requested stream configuration. Logical cameras and cropped views can produce different framing from the manufacturer's camera app.

For preview problems and focus limitations, see [Known Issues](Known-Issues). If the preview is missing, rotate the screen or reopen it; also check the actual OBS feed.

## No audio

Allow microphone permission and check that the OBS source has audio enabled and is not muted. Camera mode captures the microphone. Screen mode attempts device playback capture, but Android and source apps can restrict which audio may be captured. Check OBS's mixer and monitoring configuration as well.

## Stream stops in the background

Check the ongoing service notification, Android permissions, and any manufacturer battery restrictions. Test while charging and with the screen on to isolate power-management effects. Screen capture can also stop when Android or the user ends the sharing session. Restart screen capture from the phone and confirm the system consent dialog again.

## Browser control does not open

Start **Web Control Server** separately in the app and use the displayed `http://` URL and its port. Verify that the browser device can reach the phone, then check firewalls and network isolation. Do not forward the port to the internet: the server has no authentication or TLS. If a remote camera start returns a conflict, open HandyCam using its notification and allow the requested permissions.

## Report a problem

Open a [GitHub issue](https://github.com/TomOdellSheetMusic/HandyCam/issues) with the HandyCam version, phone model and Android version, OBS and plugin versions, Wi-Fi or USB, source, codec, resolution, frame rate, steps to reproduce, expected and observed behavior, and relevant logs. Remove private addresses or sensitive information from logs before posting. See also [Known Issues](Known-Issues).
