# Wind Waker on the Onn Google TV, no internet

## Do these things NOW, while you still have internet
1. Install `MirrorSender-phone.apk` on the phone (allow "install unknown apps" when asked).
2. Get `MirrorReceiver-TV.apk` onto the Onn (pick one):
   - Laptop + USB/adb: `adb install MirrorReceiver-TV.apk`
   - Or on the Onn install **Downloader** (Play Store), open the download link in it, install the APK.
     First enable: Settings > System > About > click "Android TV OS build" 7 times (Developer options),
     then Settings > Apps > Security & restrictions > allow Downloader to install unknown apps.
   - Or copy it to a USB stick and open it with a TV file manager (e.g. "File Commander"), installed now.
3. Also install **AirScreen** on the Onn now as a backup.
4. Test once at home (steps below) so you know it works before you go offline.

## Every time, fully offline: with Flowshare (PhoneNet) - recommended
No Wi-Fi router and no mobile data needed. Wi-Fi only has to be switched ON (not connected).
1. Phone: Flowshare > Share, mode **Automatic** (uses Wi-Fi Direct). Do NOT use USB-only mode:
   the mirror needs the Wi-Fi Direct link.
2. Onn: Flowshare > Receive, enter the 8-digit code. Wait until it says connected.
3. Onn: open **MirrorReceiver** (Home button > apps; Flowshare keeps running).
4. Phone: **MirrorSender** > **Start WiFi (auto-find TV)** > allow screen recording.
   If "TV not found": type the TV's address, `192.168.49.` + the number Flowshare shows for the TV, and tap Start (typed IP).

## Every time, fully offline: with the normal phone hotspot (backup)
1. Phone: turn on **Mobile hotspot** (works with no data; pick 5 GHz if offered).
2. Onn: Settings > Network > join the phone's hotspot. "No internet" is fine.
3. Onn: open **MirrorReceiver**. It starts listening by itself (black screen).
4. Phone: open **MirrorSender** > **Start WiFi (auto-find TV)** > allow screen recording (choose **Entire screen**).
   If it says "TV not found": find the TV's IP in the phone's hotspot settings (connected devices),
   type it in the box and tap **Start (typed IP)**.
5. Open Dolphin, start Wind Waker, turn the phone sideways.
6. TV: turn on Game mode / low latency if offered. Keep the phone charging and near the Onn.

## Controller
Plug the wired 360 pad into the **phone** (USB-C OTG adapter), not the TV.
Dolphin reads it directly: Dolphin > Settings > GameCube Input > Port 1 > Emulated > map buttons.
Lowest lag and most reliable. (Pad-into-TV in this app only does taps, not good for Dolphin.)

## Backups (no internet)
- **AirScreen** on the Onn: phone and TV on the hotspot, use the phone's Cast / Smart View / Screen
  mirroring button and pick the AirScreen name. Works offline on many phones, not all.
- **Phone's built-in Cast to the Onn itself** over the hotspot: often refuses without internet, but try it.
- **Cable (zero lag)**: only if the phone does USB-C video out (Samsung S/Note, Pixel 8+ etc.):
  USB-C-to-HDMI cable into the TV. Most cheaper phones can't.

## Expect
About 100-200 ms delay, 720p 30 fps. Fine for Wind Waker.

## Updating later (no internet needed)
You only ever update the **phone** app. The phone app carries the newest TV app inside it.
When the phone connects to the TV (Start WiFi), it checks the TV's version; if the TV is older,
it sends the new TV app over the hotspot and the TV shows an **Install** prompt. Press Install.
The first time, the TV asks to allow "MirrorReceiver" to install apps: say Allow.
(USB mode: also forward port 50126 the same way as 50123/50124.)
