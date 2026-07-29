# Moonlight + Sunshine Tuning

Optimized streaming config for 1080p120 low-latency gaming.

## vm-moon alias
```
qdbus6 compositor suspend → Moonlight → compositor resume
120fps, H.264, 150Mbps, frame pacing ON, VSync OFF
SDL on Acer 240Hz primary display
FORCE_VAAPI=1 (NVIDIA X11 fix)
--no-absolute-mouse (FPS mouse fix)
--capture-system-keys fullscreen (Windows key → VM)
```

## Sunshine config (Windows VM)
```
bitrate = 150000    nv_preset = p1    nv_tune = ull
rate_control = cbr   fps = 120        fec_percentage = 0
encoder = nvenc      min_threads = 4  gamepad = x360
```

## Performance
- 101fps stable, 5ms host latency, 0% frame drops
- KDE compositor OFF during stream
- RTX 3080 hardware decode (VAAPI NVDEC)

## Related Repos
- [gaming-vm-golden](https://github.com/yuhboiililtesti/gaming-vm-golden) — KVM GPU passthrough VM config
- [bulletproof-pipeline](https://github.com/yuhboiililtesti/bulletproof-pipeline) — Self-healing automation stack
- [homelab-docs](https://github.com/yuhboiililtesti/homelab-docs) — Full documentation
