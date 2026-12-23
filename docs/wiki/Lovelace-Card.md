# Live View + PTZ Lovelace card

The integration exposes a standard HA `camera` entity. Native live view is possible without a custom card:

```yaml
type: picture-entity
entity: camera.YOUR_CAMERA_LIVE
camera_view: live
show_name: false
show_state: false
```

## Register the bundled card

Under **Settings → Dashboards → Resources**, add/edit **one** JavaScript module:

```text
/matter_camera_ptz/matter-camera-ptz-card.js?v=0.3.1
```

Refresh or reopen your browser. Then add a **Manual** card:

```yaml
type: custom:matter-camera-ptz-card
title: Aqara G350
native_camera_entity: camera.YOUR_CAMERA_LIVE
ptz_entity: button.YOUR_PAN_LEFT_BUTTON
privacy_switch_entity: switch.YOUR_PRIVACY_MODE
privacy_status_entity: binary_sensor.YOUR_LIVE_VIEW_BLOCKED
privacy_resume_delay_ms: 1000
button_size: 62
gap: 8
pan_per_second: 30
pan_max: 90
tilt_per_second: 12
tilt_max: 24
zoom_delta: 5
zoom_repeat_ms: 3500
```

Replace all placeholders with your **actual HA entity IDs**. The PTZ entity can be any one of the six PTZ buttons provided by the integration; the card calls the `matter_camera_ptz.move` action. Privacy fields are optional if the camera lacks those capabilities.

## Tested G350 hybrid: ONVIF live view + Matter controls

On **Aqara Camera Hub G350 firmware 4.5.91_0008.0017** the existing v0.3.1
Lovelace card was tested with an ONVIF camera entity passed as
`native_camera_entity`. Despite the option's name, it embeds Home Assistant's
regular `picture-entity` live view and is not Matter-only.

- Add G350 via the built-in **ONVIF** integration (port **5000** worked in the
  tested setup; configure locally provisioned camera credentials).
- Keep existing **Matter** PTZ and privacy entities.
- Use the **ONVIF** `camera` entity for the video field:

```yaml
type: custom:matter-camera-ptz-card
title: Aqara G350 (ONVIF video + Matter PTZ)
native_camera_entity: camera.living_room_aqara_camera_hub_g350_stream_main
ptz_entity: button.YOUR_MATTER_PTZ_BUTTON
privacy_switch_entity: switch.YOUR_MATTER_PRIVACY_MODE
privacy_status_entity: binary_sensor.YOUR_MATTER_LIVE_VIEW_BLOCKED
privacy_resume_delay_ms: 1000
```

Replace the example IDs with actual entities from your installation. Keep one
video-source option; don't set `camera_entity` alongside
`native_camera_entity`.

An initial test suggested almost immediate ONVIF video, but it was run
shortly after camera WAN access was blocked. **After prolonged WAN isolation,
fresh ONVIF video also starts with a delay, just as Matter WebRTC does.**
A sustained-offline speed advantage for ONVIF has **not** been verified.
Earlier Matter WebRTC tests measured roughly 5–7 seconds; no precise
ONVIF startup timing was established in the longer-isolation test.
The Home Assistant ONVIF log said
`PTZ actions are not supported on device 'Aqara Camera Hub G350'`, so the
joystick still uses Matter. Physical privacy also stays on Matter.

No integration code changes or new release are required for this setup.
Native Matter WebRTC remains a fully supported option.

## How controls behave

- Pan and tilt: press duration controls the relative movement; a command is sent on release.
- Zoom: starts on press and can repeat while held; configure repeat interval.
- Privacy switch: **ON = private**; on G350 it was verified to retract the lens.
- For G350, `privacy_resume_delay_ms: 1000` has been tested.
- HA's embedded WebRTC player may still renegotiate when switching dashboard edit mode. The card preserves its DOM on a temporary detach, but cannot prevent native player cleanup.

See [[Privacy-and-PTZ]] and [[Troubleshooting]].

The published v0.3.1 supports **native Matter WebRTC**, and its existing `native_camera_entity` field can also display an HA ONVIF camera entity (as tested above). RTSP-specific card code was not merged.
