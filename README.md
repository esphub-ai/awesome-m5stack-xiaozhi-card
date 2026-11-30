# awesome-m5stack-xiaozhi-card

EspHub projects and firmware examples for the **M5Stack Xiaozhi Card** (`m5stack/xiaozhi-card`).

## Supported Boards

| Board ID | Model | SoC | Flash |
|---|---|---|---|
| `m5stack/xiaozhi-card` | M5Stack Xiaozhi Card | `esp32s3` | 8 MB (Quad) |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `factory-demo` | Xiaozhi Card Factory Demo | `m5stack/xiaozhi-card` | `fcfed836-f1cb-4bd6-9979-48a3b6ba7708` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

Hold the listed button while powering on the board. Keep it pressed until the application samples it at startup.

| Board | Button |
|---|---|
| `m5stack/xiaozhi-card` | USER_BUTTON |

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
