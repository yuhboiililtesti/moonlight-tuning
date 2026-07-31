# moonlight-tuning

My Moonlight + Sunshine config — 120fps, H.264, 150Mbps, ~5ms latency. Took a lot of trial and error to get the mouse working in FPS games on Linux.

## The alias
```fish
alias vm-moon="qdbus6 org.kde.KWin /Compositor suspend; \
  SDL_VIDEO_FULLSCREEN_HEAD=1 FORCE_VAAPI=1 \
  moonlight stream 10.0.0.200 Desktop \
  --resolution 1920x1080 --fps 120 --bitrate 150000 \
  --video-codec H.264 --no-vsync --frame-pacing \
  --display-mode fullscreen --quit-after \
  --capture-system-keys fullscreen --no-absolute-mouse; \
  qdbus6 org.kde.KWin /Compositor resume"
```

## Why each flag
| Flag | Why |
|------|-----|
| `qdbus6 suspend` | KWin compositor adds a frame of latency. Kill it during stream. |
| `FORCE_VAAPI=1` | Moonlight on NVIDIA+X11 crashes without this. Stupid bug. |
| `--no-absolute-mouse` | Absolute mode = camera spins 180° in FPS. Relative mode fixes it. |
| `--capture-system-keys` | Windows key goes to the VM, not my desktop. |
| `H.264 @ 150Mbps` | HEVC has worse motion handling at high FPS. H.264 just works. |
| `--no-vsync --frame-pacing` | Vsync off for latency, frame pacing on for smoothness. |

## Sunshine config (Windows VM)
```
encoder = nvenc
nv_preset = p1          # p1 = best speed/quality balance
nv_tune = ull            # ultra low latency
rate_control = cbr       # constant bitrate, no spikes
fps = 120
bitrate = 150000
fec_percentage = 0       # forward error correction off (adds latency)
min_threads = 4          # keep NVENC fed
```

## Hardware
- Client: CachyOS, RTX 3080, 240Hz Acer
- Server: Ubuntu 24.04, (AMD Ryzen 7 5800 (16), 32gb 3200Mhz) GTX 1660 SUPER (passthrough VM)
- Result: 101fps stable, 5ms host latency, 0% frame drops
