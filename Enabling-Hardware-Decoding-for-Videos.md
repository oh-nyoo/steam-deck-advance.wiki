# Introduction
When watching videos or live streams on your Steam Deck, using the Deck's hardware decoders will allow you to save CPU cycles and decrease your battery usage. However, browsers and other programs on the Deck may not use hardware decoding by default. This guide serves to demonstrate how to configure common programs to use the Video Acceleration API (VA-API) decoder on the Steam Deck.

Most of the information in this guide can also be parsed from https://wiki.archlinux.org/title/Hardware_video_acceleration

# Firefox Flatpak
As of Steam OS 3.3, all installations should have been migrated to the Flatpak version of Firefox.

1.  In your address bar, type `about:config` to access the configuration page.
1. Search for the preference `gfx.webrender.all` and set it to `true`
1. Search for the preference `media.ffmpeg.vaapi.enabled` and set it to `true`
1. Install https://addons.mozilla.org/en-US/firefox/addon/enhanced-h264ify/
    * This extension will block videos encoded with VP8/VP9/AV1, which are not supported by VA-API. If you have issues with a video, try disabling this extension.
