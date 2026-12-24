# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build System

Requires `esp-open-sdk` with the Xtensa LX106 toolchain and Espressif SDK 2.2. A Docker image (`martinfger/iot_devel:1.0`) is available as an alternative.

```bash
make                  # Build firmware in NAT router mode
make VARIANT=bridge   # Build L2 bridge mode (REPEATER_MODE, no NAPT)
make clean            # Clean build artifacts
```

**Flash targets:**

```bash
make flash        # Flash bootloader + both ROM images
make flash0       # Flash only rom0 (0x02000)
make flash1       # Flash only rom1 (0x82000)
make flasherase   # Erase entire flash
```

Manual flashing (4MB flash):
```bash
esptool.py --port /dev/ttyUSB0 write_flash -fs 4MB -ff 80m -fm dio \
  0x00000 firmware/0x00000.bin 0x02000 firmware/0x02000.bin
```

There is no automated test suite. Testing is done by flashing and using the serial console (115200 baud, `/dev/ttyUSB0`) or TCP console (port 7777).

## Architecture

The firmware turns an ESP8266/8285 into a WiFi NAT router. The STA interface connects to an upstream AP; the AP interface broadcasts a private network. IP traffic is forwarded between them using NAPT (Network Address Port Translation) from a patched lwip library (`liblwip_open_napt.a`).

**Packet flow:** Packets are intercepted by hooking the lwip `netif` input/output function pointers at startup. Four hook functions in `user/user_main.c` handle all traffic:

- `my_input_ap` / `my_output_ap` — packets from/to connected stations
- `my_input_sta` / `my_output_sta` — packets from/to the upstream WiFi

Each hook applies ACL filtering, PCAP monitoring, and token-bucket traffic shaping before calling the original lwip handler.

## Key Source Files

| File | Role |
|------|------|
| `user/user_main.c` | All application logic: WiFi events, packet hooks, serial/TCP console, 100+ CLI commands |
| `user/config_flash.c` / `.h` | Flash-backed configuration (`sysconfig_t` struct at sector 0x68, magic 0x6e2dc510) |
| `user/acl.c` / `.h` | Firewall ACL — four lists (`from_sta`, `to_sta`, `from_ap`, `to_ap`), 16 entries each |
| `user/rboot-ota.c` | OTA update client (downloads via HTTP to the inactive rboot slot) |
| `mqtt/mqtt.c` | MQTT client for telemetry publishing and remote command execution |
| `driver/spi.c` | SPI driver for optional ENC28J60 Ethernet module |
| `easygpio/easygpio.c` | GPIO pin mode and interrupt helpers |

## Compile-Time Feature Flags (`user/user_config.h`)

Features are enabled/disabled by `#define` flags. The most relevant ones:

| Flag | Default | Notes |
|------|---------|-------|
| `REMOTE_CONFIG` | 1 | TCP console on port 7777 |
| `WEB_CONFIG` | 1 | HTTP config UI on port 80 |
| `ACLS` | 1 | Firewall access control lists |
| `OTAUPDATE` | 1 | OTA firmware update support |
| `TOKENBUCKET` | 1 | Per-direction bandwidth shaping |
| `REMOTE_MONITORING` | 1 | PCAP stream to TCP port (Wireshark) |
| `MQTT_CLIENT` | 1 | MQTT telemetry and command channel |
| `WPA2_PEAP` | 1 | Enterprise/eduroam upstream auth |
| `HAVE_ENC28J60` | 0 | Optional SPI Ethernet interface |
| `DAILY_LIMIT` | 0 | Per-day traffic cap |

## Configuration System

All settings are stored as a `sysconfig_t` struct in flash. Configuration can be changed via:

1. **Web UI** — port 80 (basic settings only)
2. **Serial console** — 115200 baud, full CLI
3. **TCP console** — port 7777 (same CLI as serial)
4. **MQTT commands** — subscribe/publish on configured prefix

The struct is loaded at boot and saved with `config_save()`. If the magic number is absent or invalid, `config_default()` is called to reset to compiled-in defaults (`WIFI_SSID`, `WIFI_AP_SSID`, etc. from `user_config.h`).

## OTA / Dual-ROM Bootloader

The project uses `rboot` as the bootloader. Two 387 KB ROM slots exist at `0x02000` (rom0) and `0x82000` (rom1). OTA downloads a new image into the inactive slot and reboots into it. `make flash` writes the rboot binary to `0x00000` in addition to both ROM images.

## L2 Bridge Mode (`VARIANT=bridge`)

When built with `VARIANT=bridge`, the firmware replaces NAPT with a transparent L2 bridge. AP-side clients get IPs from the upstream DHCP server and appear on the same subnet. This is implemented by `user/bridge.c` behind the `REPEATER_MODE` compile flag.

The bridge variant config is in `user/user_config_bridge.h` — it sets `REPEATER_MODE=1` and disables `ACLS`, `TOKENBUCKET`, `REMOTE_MONITORING`, `MQTT_CLIENT`, `WPA2_PEAP`, `HAVE_ENC28J60`, and `DAILY_LIMIT`. The Makefile injects it via GCC's `-include` flag. All `#define` flags in `user/user_config.h` are wrapped in `#ifndef` guards to allow this override without redefinition errors.

Key bridge behavior:
- **AP → STA:** src MAC rewritten to STA MAC (802.11 constraint); ARP `sha` field also rewritten; FDB learns `src IP → client MAC` before rewrite.
- **STA → AP:** dst MAC resolved via FDB lookup on dst IP; src MAC rewritten to AP MAC. Broadcasts flooded as-is.
- **Proxy ARP:** ARP requests for the ESP8266's own STA IP are answered with the AP MAC so management traffic reaches the local stack.
- **DHCP snooping:** client `chaddr` is left unmodified (only the broadcast flag is set, Option 61 added if missing); XID→chaddr recorded on requests; FDB pre-populated from DHCP ACKs with the fixed FDB TTL (not the lease time).
- **Channel lock:** AP channel forced to match STA channel in `bridge_init`.
- **AP DHCP server** is disabled in bridge mode (`wifi_softap_dhcps_start` guarded by `#ifndef REPEATER_MODE`).

## Automesh

When `automesh_mode` is enabled, multiple ESP repeaters self-organize into a tree rooted at the original AP. Discovery relies on a modified BSSID scheme (`24:24:ML:RR:RR:RR` where ML = mesh level). This logic lives entirely in `user/user_main.c`.
