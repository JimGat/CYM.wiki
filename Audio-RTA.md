# Audio RTA — WS-C5-35, Stable v3.0.27

Modern: **Tools & System → Audio RTA**. Classic: **Home → Audio RTA**. Only Waveshare ESP32-C5-Touch-LCD-3.5 (WS-C5-35) enables it; microphones on other boards do not imply support.

- 24 logarithmic bands, dBFS, RMS/peak and selected-band detail. Not calibrated SPL or a hearing-safety meter; no recording/export/streaming.
- **Freeze/Resume** holds measurement while capture drains; Resume warms fresh history.
- **Fast/Slow** selects averaging; **Reset Peaks** clears peak markers.
- **Gain** offers 0, 6, 12, … 42 dB. Default 24 dB only without a valid saved value; saved 0 dB is valid. Successful settings persist in NVS. Opening Gain pauses analysis; closing restores prior Freeze intent.
- **Back/Home** stops the owned session and preserves navigation layout. Busy cleanup may safely reject immediate re-entry.

## Debug OFF for normal use

Jim confirmed working Gain pause and much faster response with debug OFF. Primary USB-C, 115200 baud:

    debug off
    Debug OFF persisted; applied immediately
    debug status
    Debug OFF

Missing NVS debug settings default OFF; saved ON survives upgrades. A persistence error is not success. Debug OFF is optional-diagnostic control, not global silence. Lower gain if clipping occurs.

Use the [Stable flasher](https://jimgat.github.io/CYM/?board=ws-c5-35). Routine update with matching partitions: **Quick Flash, Erase OFF**. Full merged images can overwrite NVS even without erase-all.

## Evidence limits

Responsiveness is owner-observed, not measured FPS/acoustic qualification. Saved-gain reboot, all orientations/both menus, repeated settled teardown, low-memory and extended soak remain checks. After exit check Clock/mDNS/NTP, GPS/RTC, SD, touch, camera and audio.

[Full manual/historical evidence](https://github.com/JimGat/CYM/blob/v3.0.27/docs/audio-rta-beta-operator.md) · [Release](Release-v3.0.27)
