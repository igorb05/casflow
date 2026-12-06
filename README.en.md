# Casflow

**P2P voice chat for Windows 10 and 11. Host a room on your PC or connect through your own VPS.**

[![Download Casflow](https://img.shields.io/badge/Download-GitHub%20Releases-345B85?style=flat-square&logo=github&logoColor=white)](https://github.com/igorb05/casflow/releases)
![Windows 10 and 11, x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-2563A6?style=flat-square)
![Release](https://img.shields.io/badge/status-release-2E7D56?style=flat-square)
![Core: Rust](https://img.shields.io/badge/core-Rust-B85735?style=flat-square&logo=rust&logoColor=white)
![Frontend: WinUI 3](https://img.shields.io/badge/frontend-WinUI%203-2563A6?style=flat-square)

[Русский](README.md) · [Install](#install) · [VPS relay](#run-a-relay-on-your-vps)

Nothing stays stable in these dark times. ISPs often throttle connections, and sometimes even Steam voice chat won’t connect. Discord has its moments too, and workarounds don’t always help. So we decided to build our own independent way to stay in touch. With AI, of course. It did 90% of the work. Thanks to Claude for the app architecture (and to Anthropic for the ban), to DeepSeek and its endless limits for doing the dirty work, and to Codex for refactoring and polishing the project. At every stage, the agents used the [$rust](https://github.com/leonardomso/rust-skills) and [$win-ui](https://github.com/microsoft/win-dev-skills) skills.

For now, each room has **five seats** for five people or four people and our radio bot, Buddy. We made Buddy as a simpler take on Discord music bots. It lives in the broadcast panel, dances to the music, and falls asleep after three minutes on pause, just like a real space pet! Built-in noise suppression cuts down keyboard noise and other background sounds so your friends can hear you over your mouse clicks. After three minutes without speech, an **AFK** badge appears next to the name (no more yelling “Are you there?!”). It disappears when the person speaks again. To get your crew together, pick a name, start a room, and send an invite.

TLS 1.3 protects voice, radio, and commands in protected direct and cloud rooms. A green dot in Recent Rooms shows that a saved room is open. Casflow checks with the host or relay.

<p align="center">
  <img src="screenshots/start-en.jpg" width="49%" alt="Casflow home screen with buttons to start a room or join with a code">
  <img src="screenshots/room-en.jpg" width="49%" alt="Casflow voice room with four people and Buddy the radio bot">
</p>

## Install

1. Open [Releases](https://github.com/igorb05/casflow/releases) and download `Casflow-Setup-<version>.exe` from the release's **Assets** section.
2. Run the installer and open **Casflow** from the Start menu. It installs for your Windows user and requires no administrator rights. The beta installer is unsigned, so Windows may show a SmartScreen warning.
3. Enter a name and select **Start a room**. Select **Invite** in the room and send the link to your friends. They can select **Join with a code** and paste the full link.

For a direct connection, the host's PC and Casflow must stay running. To let friends join from another network, you may need to forward `5555/TCP` on your router to the host PC. If your ISP uses carrier-grade NAT (CGNAT) or inbound connections are unavailable, host the room through a relay or use a public IP address.

## Local data

Casflow requires no account and sends no telemetry to its developers. The ping and traffic rate shown in the room are local connection statistics. **Check for updates** contacts GitHub, and turning on the radio connects the host or relay to the selected station.

| Data | Where to find it |
| --- | --- |
| Application | `%LOCALAPPDATA%\Programs\Casflow` by default |
| Name, theme, audio settings, and room history | In your Windows profile at `HKCU\Software\Casflow\Casflow`. If Casflow cannot write to the registry, look for `settings.json` next to the app or in `%LOCALAPPDATA%\Casflow`, or for `casflow-settings.json` in `%TEMP%`. |
| Local diagnostic log | `%LOCALAPPDATA%\Casflow\core.log` |

Radio streams live and leaves no recording cache on disk. To update, run the new installer. The uninstaller offers to remove your settings from the registry.

## Run a relay on your VPS

Protected rooms require **Casflow v1.0.0 or later** on each PC and the Linux relay. These steps assume Ubuntu 22.04 or newer on x86-64 with systemd. Install `openssl` if needed. Download [`Casflow-Relay-v1.0.0-linux-x86_64.tar.gz`](deploy/Casflow-Relay-v1.0.0-linux-x86_64.tar.gz), transfer it to your VPS, and extract it.

### 1. Install the relay and create its TLS key

```bash
sudo install -m 755 casflow-relay /usr/local/bin/casflow-relay
id -u voicechat-relay >/dev/null 2>&1 || sudo useradd --system --no-create-home --shell /usr/sbin/nologin voicechat-relay
sudo install -d -o root -g voicechat-relay -m 750 /etc/casflow-relay
sudo sh -c 'umask 077; test -s /etc/casflow-relay/tls-key.der ||
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:prime256v1 |
  openssl pkcs8 -topk8 -nocrypt -outform DER -out /etc/casflow-relay/tls-key.der'
sudo chown root:voicechat-relay /etc/casflow-relay/tls-key.der
sudo chmod 640 /etc/casflow-relay/tls-key.der
```

Keep the TLS key file across updates. Replacing it invalidates the fingerprint in previous invitations.

### 2. Set the room creation key and start the service

Create `/etc/casflow-relay.env` with permissions `600` and a line like `CASFLOW_RELAY_KEY=your_key`. Generate the value with `openssl rand -hex 16`. The included service listens on `5556/TCP`. Allow that port in your VPS control panel and firewall.

```bash
sudo install -m 644 casflow-relay-tls.service /etc/systemd/system/casflow-relay-tls.service
sudo systemctl daemon-reload
sudo systemctl enable --now casflow-relay-tls.service
sudo journalctl -u casflow-relay-tls.service -n 25 --no-pager
```

### 3. Create a room

Copy the fingerprint from the `TLS 1.3 fingerprint:` line in the journal. In Casflow, choose **Via a server**, enter `tls://vps_address:5556#fingerprint` and the room creation key, then select **Create a new room on the server**. Send friends the `casflow:v3:…` invitation so they can paste the complete link.

TLS protects the connection to the VPS. The relay receives and forwards audio, so the VPS operator is a trusted party.
