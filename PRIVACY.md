# DuckVPN Privacy Policy

**Effective Date:** December 3, 2026  
**Application:** DuckVPN (`com.duckvpn.duckvpn`)  
**Platforms:** Linux, Windows, Android, macOS, and iOS  
**Website / Support:** https://github.com/duck-vpn/duck-vpn

## 1. Overview
DuckVPN is a cross-platform, client-only VPN application powered by embedded Xray-core. DuckVPN does not operate public VPN servers, does not require user accounts, and does **not** collect, log, store, or sell your personal data, browsing history, DNS queries, or network traffic.

## 2. Information We Do Not Collect
The developer of DuckVPN does not collect, receive, or share:
- Browsing history, traffic destinations, IP addresses, or DNS requests
- Connection timestamps, bandwidth usage, or session logs
- Analytics, crash-tracking telemetry, or advertising identifiers
- Your list of installed applications, clipboard contents, or camera images

## 3. Data Stored Locally on Your Device
All application data is stored strictly locally on your device:
- Imported subscription URLs and parsed server configurations
- Custom routing profiles, DNS rules, tunnel mode, and language preference
- Per-app split-tunneling selections (on supported platforms)
- Local pre-redacted diagnostic logs (capped at 6 MiB on desktop or in-memory ring buffer on mobile; never sent anywhere unless you explicitly export and share them)

You can delete this data at any time by deleting your subscription inside **Settings** or uninstalling DuckVPN.

## 4. Connections to User-Configured & External Servers
DuckVPN connects only to endpoints required for user-initiated functionality:
- **User-Configured VPN Servers:** When connected, DuckVPN encrypts and routes your device traffic through the remote server you configured (via Android `VpnService`, Apple `NEPacketTunnelProvider`, or desktop TUN/system proxy). The operator of your chosen VPN server or subscription provider is responsible for how traffic is handled on their servers under their own privacy policy.
- **User-Configured Subscription & Geo URLs:** When fetching a subscription URL you imported, DuckVPN sends standard HTTP headers (`User-Agent`, OS name/version, device model, and a salted SHA-256 device hash `x-hwid`) **exclusively to the subscription server you configured**, to support provider device-limit and configuration management. If your provider specifies custom routing database URLs (`x-duck-geosite-url` / `x-duck-geoip-url`), DuckVPN downloads and validates those files directly from the URLs provided by your subscription. None of this data is sent to the DuckVPN developer.
- **Tunnel Health Checks:** While connected, DuckVPN performs lightweight HTTP `204` connectivity probes through the active VPN tunnel (to `cp.cloudflare.com/generate_204` or `www.gstatic.com/generate_204`) solely to detect dropped tunnels and maintain fail-closed reconnection.
- **App Updates:** Store builds (Google Play and Apple App Store) receive updates exclusively through the respective app store and do not contact external update servers. Direct desktop and sideloaded builds may check public release metadata (`manifest.json`) on GitHub (`github.com/duck-vpn/duck-vpn`) or a provider-configured mirror, verifying Ed25519 binary signatures locally before installing or saving any update.

## 5. Platform Permissions and How They Are Used
- **VPN & Network Tunneling (All Platforms):**
  - **Android:** Uses `BIND_VPN_SERVICE` (`VpnService`) and `FOREGROUND_SERVICE_SPECIAL_USE` (`vpn`) to establish an encrypted device-level tunnel to your configured server and keep the connection active reliably in the background.
  - **iOS / macOS:** Uses Apple's Network Extension (`NEPacketTunnelProvider`) or local privileged VPN daemon (`utun` + ephemeral DNS) to establish the encrypted tunnel and prevent DNS leaks.
  - **Linux / Windows:** Uses a local privileged VPN service (`duckvpnd` / `DuckVPNService`) to manage the ephemeral TUN interface (`duck0` / Wintun), policy routes, and DNS leak protection rules.
- **Installed Applications (`QUERY_ALL_PACKAGES` on Android):** Used strictly on-device when you open **Apps (Split Tunneling)** in Settings so you can select which installed applications bypass or use the VPN tunnel. Your installed app list is never collected, shared, or transmitted off your device.
- **Camera (`CAMERA` on Android / iOS, optional):** Requested only when you choose to scan a QR code to import a subscription link. Camera frames are processed on-device only and are never stored or transmitted.
- **Clipboard (All Platforms, user-initiated):** Read only when you explicitly tap **Paste from clipboard** to import a subscription link.
- **Notifications (`POST_NOTIFICATIONS` on Android, optional):** Used to display the active VPN status notification while connected.

## 6. User-Initiated Diagnostics Export
If you tap **Settings → Export Logs**, DuckVPN generates a local ZIP archive containing redacted diagnostic logs (automatically stripping UUIDs, private keys, shortIds, passwords, authentication tokens, and subscription URLs). Logs are never uploaded automatically; you choose whether and where to share the exported file.

## 7. Data Security
All tunnel traffic is encrypted end-to-end between your device and your configured VPN server using the protocol defined in your server configuration (such as VLESS/Reality, VMess, Trojan, or Shadowsocks). Direct updates verify both SHA-256 checksums and Ed25519 signatures before saving or launching installers.

## 8. Children's Privacy
DuckVPN is not directed to children under 13 and does not knowingly collect personal information from anyone.

## 9. Changes to This Policy
If this Privacy Policy changes, the updated version will be published at this URL with a revised effective date.

## 10. Contact
If you have questions about this Privacy Policy, please reach out via the official DuckVPN repository: **https://github.com/duck-vpn/duck-vpn**.
