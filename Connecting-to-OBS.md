# Connecting to OBS

HandyCam works with the DroidCam OBS plugin, not as an automatic replacement for every webcam application. Install the plugin before following these steps.

## Wi-Fi

1. Connect the phone and computer to a trusted network that allows them to reach each other. Guest networks and client isolation can prevent connections.
2. Open HandyCam. In **Connection**, note the phone's IP address and streaming port (default **4747**).
3. Choose the source and settings, then tap **Start Streaming**. Allow requested permissions.
4. In OBS, add a **DroidCam OBS** source. Refresh the device list to discover the phone, or select **Use WiFi** and enter its IP and streaming port in the source properties. Select a video format matching HandyCam's codec, then activate the source. The plugin interface can vary by version.
5. Verify both video and audio in OBS. See [the plugin's setup instructions](https://droidcam.app/obs/) for its controls.

Discovery uses local-network discovery and may be blocked by the network or firewall; a missing discovery entry does not necessarily mean a manual connection will fail. If HandyCam shows `0.0.0.0`, check the phone's network connection and IP address.

## USB

1. Enable Android developer options and USB debugging on the phone. Connect it to the computer with a data-capable USB cable and approve the debugging authorization prompt.
2. Start streaming in HandyCam. In the OBS source properties, refresh the device list, select the phone, and activate the source. See the [DroidCam OBS setup guide](https://droidcam.app/obs/usage/) for your computer and plugin version.
3. If the device is not detected, check the cable, USB authorization, drivers and debugging setup. With Android platform tools installed, `adb devices` can help confirm that the computer sees an authorized device.

USB debugging gives an authorized computer powerful access to the phone. Revoke authorizations when appropriate. **The HandyCam stream remains reachable over Wi-Fi while USB is in use**; use a trusted network.

The stream and the optional web server use separate ports. See [Web Control and REST API](Web-Control-and-REST-API) for browser access and [Troubleshooting](Troubleshooting) for connection problems.
