# HandyCam

HandyCam turns an Android phone into a camera or screen source for OBS Studio using the [DroidCam OBS plugin](https://github.com/dev47apps/droidcam-obs-plugin). It supports Wi-Fi and USB connections, audio, and optional browser controls.

## Get started

1. [Install HandyCam and the OBS plugin](Installation).
2. [Connect to OBS over Wi-Fi or USB](Connecting-to-OBS).
3. [Choose a camera or screen source and adjust streaming settings](Streaming-and-Camera-Controls).

For remote operation, see [Web Control and REST API](Web-Control-and-REST-API). If something is not working, check [Troubleshooting](Troubleshooting) and [Known Issues](Known-Issues). Developers can find setup and test instructions in [Building and Contributing](Building-and-Contributing).

> **Privacy:** The video/audio stream and optional HTTP control server have no authentication or encryption. Anyone who can reach their ports can receive the stream or control the camera. Use a trusted network, and stop the stream and web server when finished. USB use does not disable the Wi-Fi listener.

This wiki describes the current source; a released APK may have different features. HandyCam is GPL-3.0 licensed. The project and downloads are at [github.com/TomOdellSheetMusic/HandyCam](https://github.com/TomOdellSheetMusic/HandyCam).
