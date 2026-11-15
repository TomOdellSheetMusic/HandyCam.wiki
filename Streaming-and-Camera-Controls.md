# Streaming and Camera Controls

## Configure a stream

On the main screen choose **Camera** or **Screen**, a resolution (720p, 1080p, 4K, or custom), frame rate (15, 30, or 60 fps), and codec. Select a camera when using the camera source. The available camera, encoder and screen-capture configurations depend on the phone; a requested resolution or frame rate may not be supported or achieved.

* **H.264/AVC (default)** uses a video encoder and is the default codec. The optional bitrate is entered in Mbps; leave it blank for automatic selection. Stop the stream before changing codec.
* **MJPEG** sends JPEG frames. Its quality setting is 10–100 in the app; higher quality usually needs more bandwidth.

Tap **Start Streaming** and connect from OBS. Tap **Stop Streaming** or use the foreground-service notification to stop. Streaming is intended to continue in the background or with the screen off, subject to device behavior and Android battery management.

## Camera and audio

The app requests camera and microphone permission. Camera mode captures microphone audio. For screen capture, HandyCam requests Android screen-sharing consent and attempts to capture eligible device playback audio; Android or individual apps may restrict capture, so not all playback will be audible.

When streaming a camera, open **Preview & Controls** to access the preview and available controls. The web control page can also list and switch cameras and adjust settings. Lens labels and availability are based on information reported by Android; some devices expose logical cameras, individual physical cameras, or multiple cropped views of one sensor. Results differ by device and codec.

Camera controls such as torch, focus, exposure and zoom depend on hardware support. Some changes can be applied while streaming; configuration changes such as codec require a restart. A requested setting or success response is not proof that a particular camera supports it.

## Screen capture

Select **Screen** and start the stream. Confirm the Android sharing dialog and select the screen or app offered by Android. Stop sharing from Android's screen-sharing controls or stop the stream in HandyCam. A new sharing session requires Android's consent; it cannot be started silently through the REST API.

See [Known Issues](Known-Issues) and [Troubleshooting](Troubleshooting) for preview, focus, and device-specific limitations.
