---
name: "mobile-device-control"
description: "Use when commanding an Android or iOS phone/tablet for test and dev work — discovering devices, taking screenshots, reading the accessibility tree, tapping/swiping/typing, installing and launching apps, or pulling device logs/crashes via Mobile MCP (mobile-mcp)."
---

# Mobile device control (Mobile MCP)

Drive a real phone through the `mobile-mcp` MCP server. Prefer the structured accessibility tree over screenshots; fall back to coordinates only for custom-drawn, canvas, or game UIs.

## Prerequisites

- `adb devices -l` must show the target as `device` (never `unauthorized` or `offline`).
- Wireless ADB: `adb connect <ip>:<port>`. Pairing is only needed once: `adb pair <ip>:<pair-port> <6-digit-code>`.
- A physical Android device needs only adb + USB/wireless debugging — no JDK, SDK, or emulator. The server itself needs Node >= 20 and is started by the MCP client via `npx`.

## Core loop

1. `mobile_list_available_devices` — confirm the target; select it if several are present.
2. `mobile_list_elements_on_screen` — read role / label / bounds and act on refs when available. Do not cache this result.
3. `mobile_take_screenshot` — only when the accessibility tree is empty or the UI is custom-drawn. Use `mobile_get_screen_size` before scaling coordinates from a saved screenshot.
4. Act: `mobile_click_on_screen_at_coordinates` (point or element ref), `mobile_swipe_on_screen`, `mobile_long_press_on_screen_at_coordinates`, `mobile_double_tap_on_screen`, `mobile_type_keys`, `mobile_press_button` (home / back / enter), `mobile_set_orientation`.
5. Verify every step with a fresh element list or screenshot — never assume an action landed.
6. Use `mobile_batch_commands` for known multi-step sequences (tap → type → tap), optionally listing elements at the end.
7. Evidence / debugging: `mobile_save_screenshot`, `mobile_start_screen_recording` + `mobile_stop_screen_recording`, `mobile_get_device_logs` (logcat on Android), `mobile_list_crashes`, `mobile_get_crash`, `mobile_get_foreground_app`.

## Apps

- `mobile_list_apps`, `mobile_install_app`, `mobile_launch_app`, `mobile_terminate_app`, `mobile_open_url` (http/https by default).
- Confirm the foreground app with `mobile_get_foreground_app` before asserting on screen content; a backgrounded app is not "open".

## Safety

- Keep the server **local / stdio only**. Never bind it to `0.0.0.0` or enable HTTP mode — unauthenticated remote mobile MCP is a known critical risk.
- Use a dedicated test device. Real taps affect logged-in accounts and real data.
- Ask the user before: installing or uninstalling APKs, clearing app data, factory reset, changing account/payment/security settings, or sending messages.
- If the device shows `unauthorized`, stop and ask the user to accept the ADB prompt on the phone.
- Do not paste logs or screenshots containing credentials / personal data into tickets or chat.

## Troubleshooting

- Empty device list → check `adb devices -l`, re-run `adb connect <ip>:<port>`, re-authorize on the phone.
- Empty accessibility tree → use screenshot + coordinates; some custom UIs expose no elements.
- Wireless ADB drops after reboot or network change → reconnect with `adb connect`; the pairing itself is remembered.
