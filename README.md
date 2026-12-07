# Mirror TV 1.3: Wind Waker from your phone to the Onn, no internet

## VITAL NOTES (read first)
- **Install now, while you have internet:** TV app `tinyurl.com/233em566` (on the Onn, in the Downloader app), phone app `tinyurl.com/2yxs5y4k`.
- Install the TV app first, then the phone app. After that, **only ever update the phone app**: it updates the TV by itself (TV shows Install, press it).
- **Test it once at home** before you go offline. It has not been tried on a real phone and TV yet.
- **Controller:** plug the 360 pad into the **phone** (USB-C OTG adapter) and map it in Dolphin. That only works in Wi-Fi modes (A or B), because USB mode (C) uses the phone's port.
- If the TV asks "Allow MirrorReceiver to access the USB device?" or "install unknown apps", say **OK / Allow** (tick "always" if offered).
- Lowest lag: TV **Game mode** on, phone plugged into a charger, phone and TV close together.

## Install on the Onn (one time)
1. Onn: Settings > System > About > click "Android TV OS build" 7 times (turns on Developer options).
2. Install **Downloader** (by AFTVnews) from the Play Store.
3. Settings > Apps > Security & restrictions > Unknown sources > turn on **Downloader**.
4. Open Downloader, type `tinyurl.com/233em566`, press Install.
5. Phone: open `tinyurl.com/2yxs5y4k`, install (allow "install unknown apps" when asked).

## A. Flowshare (best: no router, no mobile data)
Wi-Fi only has to be switched ON, not connected.
1. Phone: Flowshare > **Share**, mode **Automatic** (Wi-Fi Direct). Not USB-only mode.
2. Onn: Flowshare > **Receive**, enter the 8-digit code, wait for "connected".
3. Onn: open **MirrorReceiver** (it starts listening by itself).
4. Phone: **MirrorSender** > **Start WiFi (auto-find TV)** > allow screen recording (Entire screen).
   If "TV not found": type `192.168.49.` + the TV's number from Flowshare, tap **Start (typed IP)**.

## B. Normal phone hotspot (backup)
1. Phone: turn on Mobile hotspot (no data needed). 2. Onn: join it ("no internet" is fine).
3. Onn: open MirrorReceiver. 4. Phone: MirrorSender > Start WiFi (auto-find TV).

## C. USB cable, phone straight into the Onn (no laptop)
1. Onn: open **MirrorReceiver** first.
2. Plug the phone into the Onn's USB port.
3. TV pops up "Allow access to USB device": press **OK** (tick "always"). It may ask twice, OK both.
4. Phone pops up MirrorSender by itself, then the screen-recording prompt: press **Start now** (Entire screen).
5. Done. Unplug and replug to reconnect. The text at the bottom of the TV says what it is waiting for.
Note: the TV's USB port gives little power, so the phone's battery drains while mirroring.

## Expect
720p 60 fps, roughly 60-150 ms of delay (TV low-latency decode is used when the Onn supports it). Fine for Wind Waker.
For the least lag in Dolphin: keep the internal resolution at 1x or 2x so the phone isn't overloaded.

## Other offline options if this fails
- **AirScreen** on the Onn (install now): both on the hotspot, phone's Cast / Smart View button, pick AirScreen.
- **Cable to HDMI (zero lag):** only if the phone has USB-C video out (Samsung S/Note, Pixel 8+). Most cheaper phones don't.
