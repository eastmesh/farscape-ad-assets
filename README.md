# Farscape ad assets

4K (3840×2160, 24 fps) assets for the 45-second Farscape ad. To download a file, open it here on GitHub and click **Download raw file**. To get everything at once, use **Code → Download ZIP**, or clone the repo with Git LFS installed.

| File or folder | What it is |
|---|---|
| `farscape-ad-45s-4k.mp4` | The finished ad, with voiceover and music |
| `farscape-ad-45s-4k-transparent.mov` | The same ad with no background (ProRes 4444 with alpha, audio included) |
| `clips/` | Each UI piece on its own, transparent (ProRes 4444 with alpha) |
| `webm/` | Small transparent WebM copies of everything, for the web |
| `stills/` | Caption bubbles, themed captions and logos as transparent PNGs |
| `audio/` | Final mix, voiceover only, music only |
| `storyboard-4k.jpg`, `preview-transparent-on-checkerboard-1080p.mp4` | Quick previews |

---|---|
| `farscape-ad-45s-4k.mp4` | The finished ad, 3840×2160, 24 fps, with voiceover and music |
| `farscape-ad-45s-4k-transparent.mov` | The same ad with no background (ProRes 4444 with alpha, audio included) |
| `01-…` to `11-….mov` | Each UI piece on its own, transparent (ProRes 4444 with alpha) |
| `farscape-ad-4k-webm-transparent.zip` | Small transparent WebM copies of everything, for the web |
| `farscape-ad-4k-stills-transparent-png.zip` | Caption bubbles, themed captions and logos as transparent PNGs |
| `farscape-ad-audio.zip` | Final mix, voiceover only, music only |
| `storyboard-4k.jpg`, `preview-transparent-on-checkerboard-1080p.mp4` | Quick previews |

---

# Details: 4K (3840×2160, 24 fps)

Everything here is 3840×2160 at 24 fps, 45.0 seconds long. The app footage was re-recorded at 4K from the real Farscape app, with vivid timeline colours and large emojis on the track names. Each chat keeps the same colour in every scene.

## Finished ad
- `farscape-ad-45s-4k.mp4`: the complete ad with background, voiceover and music (H.264).
- `farscape-ad-45s-4k-transparent.mov`: the same ad with **no background** (ProRes 4444 with alpha), so you can put your own behind it. Audio included.
- `webm/farscape-ad-45s-4k-transparent.webm`: a small transparent version for the web (VP9 with alpha; plays with transparency in Chrome and Firefox, not Safari).
- `preview-transparent-on-checkerboard-1080p.mp4`: a quick way to view the transparent version; the checkerboard marks see-through areas.

## Separate UI clips
`clips/` (ProRes 4444 with alpha) and `webm/` (same clips, small VP9 with alpha).

Each clip is one element on its own, cropped tight with room for its drop shadow. **Clips have no fly-in, tilt or scene fade**, so you can add your own transitions. Their content plays exactly as in the ad (cursor, clicks, live messages, theme montage, e-ink page turn), so they stay in sync with the voiceover if you start each at its "ad time".

"Position" is where the crop's top-left corner sat in the 3840×2160 ad. Negative values, or sizes past the frame edge, are shadow margin.

| File | Length | Size (px) | Position in ad | Ad time |
|---|---|---|---|---|
| `clips/01-timeline-window` | 7.6s, 182 frames | 3040×1900 | x 820, y 440 | 3.4–11.0s |
| `clips/02-groups-window` | 6.8s, 163 frames | 2640×1840 | x -40, y 520 | 10.8–17.6s |
| `clips/03-groups-emoji-pops` | 6.8s, 163 frames | 2636×1820 | x -40, y 428 | 10.8–17.6s |
| `clips/04-themes-desktop` | 6.0s, 144 frames | 2680×1700 | x 240, y 520 | 17.4–23.4s |
| `clips/05-themes-phone` | 6.0s, 144 frames | 1088×1820 | x 2620, y 460 | 17.4–23.4s |
| `clips/06-themes-caption-bubble` | 6.0s, 144 frames | 2200×680 | x 820, y -8 | 17.4–23.4s |
| `clips/07-themes-name-label` | 6.0s, 144 frames | 3168×88 | x 380, y 2000 | 17.4–23.4s |
| `clips/08-bigbubble-window` | 5.0s, 120 frames | 3040×1900 | x -20, y 460 | 23.2–28.2s |
| `clips/09-chat-window` | 4.2s, 101 frames | 3040×1900 | x 820, y 460 | 28.0–32.2s |
| `clips/10-kindle-device` | 3.6s, 86 frames | 1680×2160 | x 2020, y 100 | 32.0–35.6s |
| `clips/11-meshcore-network` | 5.8s, 139 frames | 4044×2276 | x -102, y -58 | 35.4–41.2s |
| `stills/logo-icon` | still (PNG) | 380×376 | x 1730, y 380 | 41.0–45.2s |
| `stills/logo-wordmark` | still (PNG) | 2360×400 | x 740, y 680 | 0.0–3.6s |

Notes:
- `03-groups-emoji-pops` keeps its animation: the emoji chips pop in one by one from about 2.3s and float gently.
- `11-meshcore-network` keeps its animation: nodes appear and a packet hops Harbour → Hilltop → Water tower → Ridge. It's full-frame, so it can sit behind other layers.
- `06-themes-caption-bubble` restyles itself in each theme during the montage (from about 3.1s into the clip), in step with `04-themes-desktop` and `05-themes-phone`. `07-themes-name-label` shows each theme's name during the montage.

## Stills (`stills/`, transparent PNG)
- `caption-01` … `caption-09`: the nine Big Bubble captions, one per line of the script, each in its own colour (2328 px wide, enough for 4K).
- `theme-captions/`: the themes caption restyled in each of the 10 themes.
- `logo-wordmark.png`, `logo-icon.png`.

## Audio
- `audio/audio-voiceover-and-music.wav`: the final mix, 45.0s.
- `audio/audio-voiceover-only.wav` and `audio/audio-music-only.wav`, if you want to rebalance.

Voiceover cue times (seconds):

| Starts | Line |
|---|---|
| 0.6 | Farscape. Internet-free messaging. |
| 3.8 | Featuring Timeline mode. Read messages across multiple chats, all at once, in real time. |
| 11.2 | Arrange chats into groups, assign emojis, and skim through conversations with ease. |
| 17.8 | Fully customisable themes, sharable across all your devices. |
| 23.7 | Big Bubbles, for tired eyes. |
| 28.4 | Chat mode, when you want to keep it simple. |
| 32.4 | And Kindle mode, for easy E ink reading. |
| 35.7 | Powered by MeshCore. Internet-free communication, over long-range radio. |
| 41.5 | Farscape. Connect your way. |
