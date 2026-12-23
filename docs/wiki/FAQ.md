# FAQ

**Does this integration commission or pair the camera?**

No. Pair the camera to Matter Server first. This integration consumes the Matter Server API.

**Do I need RTSP, go2rtc or the Aqara cloud?**

No for the tested native Matter WebRTC path. Aqara G350 also exposes RTSP, but that fallback was not adopted into v0.3.1.

**Can I use ONVIF video with the existing Matter PTZ card?**

Yes. On G350 firmware `4.5.91_0008.0017`, add the camera via Home
Assistant ONVIF (port `5000` worked in the tested setup) and use the new
ONVIF `camera` entity as the card's `native_camera_entity`. Keep the
existing Matter `ptz_entity` and privacy entities. See [[Lovelace-Card]].

**Does ONVIF provide G350 PTZ?**

Not in the tested HA setup: the ONVIF integration logged `PTZ actions are
not supported on device 'Aqara Camera Hub G350'`. Matter PTZ is still used.

**Can I keep my G350 offline?**

Yes, tested with an OpenWrt WAN block while retaining LAN/IPv6 communication. Earlier Matter WebRTC tests showed around 5–7 seconds after privacy OFF. **After prolonged WAN isolation, both ONVIF and Matter may show delayed fresh video** on G350 firmware `4.5.91_0008.0017`; the initially reported almost-immediate ONVIF result was measured too soon after disconnecting WAN. See [[Offline-G350-and-Networking]].

**Does Privacy ON actually retract the G350 lens?**

It did on the tested G350. The integration writes soft privacy attributes; mechanical action is device-specific.

**Why does WebRTC reconnect when I edit a dashboard?**

HA may detach/recreate the inner video player. v0.3.1 prevents unnecessary rebuilding of the outer card where possible, but HA's own WebRTC component still handles session cleanup on detach.

**Does the joystick move continuously on hold?**

Pan/tilt translate hold duration into a delta and send a movement on release, rather than continuously sending motor commands. Zoom may repeat.

**Is the integration officially supported by Home Assistant or listed in HACS?**

It is a community integration distributed through a **custom HACS repository**. It is not currently presented as accepted into HACS's default catalog.

**Are other Matter cameras guaranteed to work?**

No. The physical tests were performed on Aqara G350 only; other devices expose different sets of capabilities. Generic compatibility remains a development goal.

**Where are releases and source code?**

[Releases](https://github.com/Prezi87/ha-matter-camera-ptz/releases) · [Repository](https://github.com/Prezi87/ha-matter-camera-ptz) · [Issues](https://github.com/Prezi87/ha-matter-camera-ptz/issues)
