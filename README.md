# ledctl

A small C command-line tool for controlling Linux LEDs through the kernel LED class interface (`/sys/class/leds/`). Written for the STM32MP215F-DK board, but it works with any LED that the kernel LED subsystem exposes.

It covers the things that are awkward to do with `echo` by hand: picking an LED by part of its name, turning off a trigger before setting brightness, and checking that a trigger is supported before switching to it.

## Usage

```
ledctl [-d <led>] <verb> [args...]
```

`-d <led>` selects the LED by substring, so `-d green` matches `green:status`. Without `-d`, the command only works when exactly one LED exists. If the name matches no LED, or more than one, the command fails. Run `ledctl list` to see the full names.

| Verb | What it does |
|---|---|
| `list` | List every LED with its current trigger and brightness |
| `status` | Show one LED's full state, including `delay_on`/`delay_off` for `timer` and `invert` for `heartbeat` |
| `on` | Set the trigger to `none` and the brightness to `max_brightness` |
| `off` | Set the trigger to `none` and the brightness to 0 |
| `blink <on_ms> <off_ms>` | Blink with the `timer` trigger |
| `heartbeat` | Switch to the `heartbeat` trigger |
| `trigger <name>` | Attach any trigger the LED supports, such as `mmc0` |

`ledctl <verb> -h` prints help for one verb.

```sh
ledctl list
ledctl -d green on
ledctl -d orange blink 200 800
ledctl -d green trigger mmc0
```

Exit codes: `0` success, `1` sysfs read/write failed, `2` usage error.

## Build

It is a single file with no dependencies beyond libc.

```sh
# native
gcc -Wall -O2 -o ledctl ledctl.c

# cross-compile for the board (after sourcing the Yocto SDK environment)
$CC -Wall -O2 -o ledctl ledctl.c
```

Writing to sysfs needs root on the target.

## Testing without hardware

Set `LEDCTL_SYSFS` to point ledctl at a fake directory instead of `/sys/class/leds`:

```sh
mkdir -p /tmp/leds/green:status
cd /tmp/leds/green:status
echo 0 > brightness; echo 1 > max_brightness
echo "[none] timer heartbeat" > trigger
LEDCTL_SYSFS=/tmp/leds ./ledctl list
```

## Related

- [meta-wayne](https://github.com/wayneho219/meta-wayne): the Yocto layer that adds the orange (LD3) and green (LD4) user LEDs to the board's device tree. This tool drives those LEDs.

## License

MIT
