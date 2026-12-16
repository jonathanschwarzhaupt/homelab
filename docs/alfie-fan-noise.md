# alfie fan noise

Cause: short turbo bursts heated the CPU to 86 °C and triggered the fan.

## Log (2026-12-16)

| Time | Action | Avg / max CPU temp |
| --- | --- | --- |
| before 21:12 | Turbo on | 61 / 86 °C |
| 21:12 | Turbo off | 48 / 55 °C |
| by 21:34 | Vents checked (minimal dust), machine turned upside down, fan facing up | 45 / 50 °C |

CPU load was 16–17 % throughout. Turbo off is **not persistent**: a reboot turns turbo back on.

## Turn turbo off / on

```sh
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo  # off
echo 0 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo  # on
```

## Option: cap turbo at about 3 GHz (not tested)

Use this if alfie feels slow with turbo off. It also resets on reboot.

```sh
echo 73 | sudo tee /sys/devices/system/cpu/intel_pstate/max_perf_pct  # 73 % of 4.1 GHz
echo 0 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo
```

Undo the cap: write `100` to `max_perf_pct`.
