# awesome-m5stack-xiaozhi-card

EspHub projects and firmware examples for the **M5Stack Xiaozhi Card** (`m5stack/xiaozhi-card`).

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards. The projects in this repository are published to the EspHub catalog and can be installed over the air.

- **Board pages:** [M5Stack Xiaozhi Card](https://esphub.ai/boards/m5stack/xiaozhi-card)
- **Project pages:** [Xiaozhi Card Factory Demo](https://esphub.ai/projects/xiaozhi-card-factory-demo)
- **Compare:** [ESP32-S3 boards with display](https://esphub.ai/boards/best/esp32-s3-display) · [ESP32 boards for voice & AI assistants](https://esphub.ai/boards/best/esp32-voice-ai) · [ESP32 e-paper boards](https://esphub.ai/boards/best/esp32-epaper) · [Battery-powered ESP32 boards](https://esphub.ai/boards/best/esp32-battery)
- **Browse:** [All M5Stack boards](https://esphub.ai/boards/m5stack) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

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
