# Fermata addons

Addons for the [Fermata](https://github.com/AndreyPavlenko/Fermata) media player, in the
[FermataAddons](https://github.com/AndreyPavlenko/FermataAddons) format.

| Addon | Site | What it does |
|---|---|---|
| `Video/vkvideo` | m.vkvideo.ru | Plays VK Video videos in the Fermata player, in the quality the screen can show (720p on a 1280x720 car screen); falls back to the page player when the page gives no stream. Dark theme, an on-screen keyboard of the chosen languages on the car screen, and fixes for the VK login pages in the Fermata browser. |

Known limit of `vkvideo`: the stream URLs of VK are signed, expire and are bound to the IP of the phone, so resuming a video long after (from Last played or the home row) may fail: open it on the page again. When Fermata reopens the page of the last played video on start and cannot resume it, the add-on plays it from the saved position with the fresh URL of the page (setting "Resume the last video", on by default).

Install: Settings / Addons / Install from repository, add `yuretszzz/fermata-addons`.
For development: Settings / Addons / Addons folder, select the `Video` folder, press Reload after a change.
