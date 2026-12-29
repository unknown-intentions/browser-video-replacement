# Remote 3D Camera Stream

A low-latency remote video source for Android browser-based testing, powered by a live Blender viewport running on a desktop PC.

## Overview

Remote 3D Camera Stream is a system designed to transmit a live, interactive 3D viewport from a desktop computer to an Android device over a local network.

The desktop computer handles all 3D rendering and scene manipulation. The Android device acts as a lightweight receiver, using a browser extension and media integration layer to access the incoming video stream.

The project aims to provide a flexible alternative to physical camera input for authorized browser testing, development, and media pipeline experimentation.

Unlike prerecorded video playback, the source is a continuously rendered Blender scene that can be manipulated in real time from the desktop.

## Project Goals

- Stream a live Blender viewport to an Android device.
- Keep all 3D rendering on the desktop computer.
- Minimize end-to-end video latency.
- Support real-time scene manipulation.
- Establish connections automatically over a local network.
- Provide configurable connection settings.
- Integrate with browser media APIs for authorized testing.
- Support configurable video resolution and frame rate.
- Keep the architecture modular so that additional video sources can be supported later.

## Architecture

The project consists of four primary components.

### 1. Desktop Rendering Source

**Technology: Blender**

Blender runs on the desktop computer and provides the live 3D environment.

Responsibilities:

- Render the interactive 3D scene.
- Capture the active viewport.
- Support real-time camera and object manipulation.
- Provide a continuous sequence of rendered frames.
- Supply frames to the streaming subsystem.

The desktop GPU performs all rendering. The Android device does not need to run Blender or any 3D rendering workload.

### 2. Streaming Service

**Technology: GStreamer / WebRTC / supporting backend**

A desktop-side service receives the viewport frames, encodes them, and makes them available to connected devices.

Responsibilities:

- Capture or receive frames from Blender.
- Encode video using an appropriate codec.
- Maintain a low-latency streaming connection.
- Manage connected clients.
- Expose connection information for local discovery.
- Report connection and streaming status.

WebRTC is a preferred candidate for the transport layer because it supports real-time media transmission.

The streaming subsystem should remain independent of Blender wherever possible, allowing other frame sources to be introduced later.

### 3. Android Browser Extension

**Technology: JavaScript / WebExtensions**

The Android extension provides the user-facing interface for configuring and managing the connection to the desktop computer.

Responsibilities:

- Configure the desktop computer's IP address or hostname.
- Support automatic discovery through mDNS.
- Establish and maintain the streaming connection.
- Display connection status.
- Provide a video preview.
- Expose configurable streaming parameters.
- Manage the authorized testing integration.

The extension should not perform 3D rendering or computationally expensive video processing.

Browser compatibility must be considered, particularly differences between Firefox for Android and Chromium-based Android browsers.

### 4. Browser Media Integration

**Technology: Web APIs / MediaStream / WebRTC**

This component connects the received video stream to an authorized browser testing environment.

Responsibilities:

- Convert or expose received video as browser-compatible media.
- Manage video tracks and stream lifecycle.
- Handle resolution and frame-rate configuration.
- Provide a test interface for applications using browser media APIs.
- Support testing of video processing and transmission pipelines.

The implementation should distinguish between supplying a generated MediaStream to a controlled test application and providing an actual camera device to the browser. These are separate integration requirements.

## System Architecture Diagram

```text
\u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510
\u2502             DESKTOP COMPUTER            \u2502
\u2502                                         \u2502
\u2502  \u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510  \u2502
\u2502  \u2502              Blender              \u2502  \u2502
\u2502  \u2502                                   \u2502  \u2502
\u2502  \u2502       Live 3D Viewport            \u2502  \u2502
\u2502  \u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u252c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518  \u2502
\u2502                    \u2502                    \u2502
\u2502                    \u25bc                    \u2502
\u2502  \u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510  \u2502
\u2502  \u2502         Frame Capture             \u2502  \u2502
\u2502  \u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u252c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518  \u2502
\u2502                    \u2502                    \u2502
\u2502                    \u25bc                    \u2502
\u2502  \u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510  \u2502
\u2502  \u2502       Encoding / Streaming        \u2502  \u2502
\u2502  \u2502                                   \u2502  \u2502
\u2502  \u2502          WebRTC / GStreamer       \u2502  \u2502
\u2502  \u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u252c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518  \u2502
\u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u253c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518
                     \u2502
                     \u2502 Local Network
                     \u2502 Wi-Fi / Ethernet
                     \u2502
                     \u25bc
\u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510
\u2502               ANDROID DEVICE            \u2502
\u2502                                         \u2502
\u2502  \u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510  \u2502
\u2502  \u2502       Browser Extension           \u2502  \u2502
\u2502  \u2502                                   \u2502  \u2502
\u2502  \u2502  Connection / Configuration       \u2502  \u2502
\u2502  \u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u252c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518  \u2502
\u2502                    \u2502                    \u2502
\u2502                    \u25bc                    \u2502
\u2502  \u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510  \u2502
\u2502  \u2502       Stream Receiver             \u2502  \u2502
\u2502  \u2502                                   \u2502  \u2502
\u2502  \u2502       MediaStream Integration     \u2502  \u2502
\u2502  \u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u252c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518  \u2502
\u2502                    \u2502                    \u2502
\u2502                    \u25bc                    \u2502
\u2502  \u250c\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2510  \u2502
\u2502  \u2502       Authorized Test Harness     \u2502  \u2502
\u2502  \u2502                                   \u2502  \u2502
\u2502  \u2502       Browser Media APIs          \u2502  \u2502
\u2502  \u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518  \u2502
\u2514\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2518
```

## Network Communication

The system is intended primarily for local network use.

The Android device should be able to locate the desktop streaming service through:

1. Manual IP address and port configuration.
2. Hostname-based connections.
3. Automatic mDNS service discovery.

The connection should use an authenticated session rather than trusting any device on the local network.

CORS and browser origin restrictions must be handled through appropriate extension permissions and application integration. The project should not depend on disabling browser security protections globally.

## Performance Requirements

Initial development targets:

| Parameter | Initial target |
|---|---|
| Resolution | 1280 × 720 |
| Frame rate | 30 FPS |
| Network | Local Wi-Fi / Ethernet |
| Video source | Live Blender viewport |
| Rendering | Desktop GPU |
| Receiver | Android browser |
| Transport | WebRTC candidate |

These are starting targets rather than guaranteed performance figures.

Latency, frame drops, encoding overhead, and network stability should be measured during development.

## Configuration

The Android extension should eventually expose:

- Desktop IP address or hostname.
- Streaming port or service endpoint.
- Automatic discovery toggle.
- Video resolution.
- Target frame rate.
- Connection status.
- Video preview.
- Reconnection behavior.

The desktop service should expose corresponding streaming and encoding settings.

## Security Considerations

- Authenticate desktop-to-device connections.
- Avoid exposing the streaming service to public networks by default.
- Validate incoming connection requests.
- Restrict extension host permissions to required destinations.
- Avoid storing credentials in plaintext.
- Use encrypted transport where appropriate.
- Restrict media integration to authorized testing environments.

## Development Roadmap

### Phase 1 \u2014 Desktop Video Capture

- Establish reliable live viewport capture from Blender.
- Produce a continuous video frame source.
- Measure capture performance.
- Validate output independently of Android.

### Phase 2 \u2014 Streaming Backend

- Implement the desktop streaming service.
- Integrate video encoding.
- Establish a WebRTC connection.
- Test streaming to a desktop browser.

### Phase 3 \u2014 Android Receiver

- Develop the Android browser extension.
- Implement manual connection configuration.
- Add mDNS discovery.
- Establish the media connection.
- Add connection status and video preview.

### Phase 4 \u2014 Browser Media Integration

- Implement MediaStream handling.
- Build a controlled browser test harness.
- Validate video-track behavior.
- Test compatibility across supported browsers.

### Phase 5 \u2014 Optimization

- Optimize encoding and transmission latency.
- Add adjustable frame rates and resolutions.
- Improve reconnection handling.
- Test different Android devices and network conditions.

## Future Possibilities

The architecture should allow future expansion to include:

- Alternative desktop rendering applications.
- Multiple Blender scenes.
- Multiple simultaneous receivers.
- Remote scene control.
- Interactive scene switching.
- Additional video processing effects.
- Different video codecs.
- Recording and playback for debugging.
- Additional authorized browser testing integrations.

## Design Philosophy

The central architectural principle is separation of concerns:

- Blender is responsible for producing visual content.
- The desktop streaming service is responsible for transporting video.
- The Android extension is responsible for connection management.
- The browser integration layer is responsible for media consumption and testing.

Keeping these components independent makes the project easier to debug, extend, and maintain.

**The desktop is the renderer. The Android device is the receiver. The browser is the integration environment.**
