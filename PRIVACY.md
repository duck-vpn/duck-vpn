# DuckVPN Privacy Policy

**Effective Date:** December 2, 2026  
**Application:** DuckVPN (`com.duckvpn.duckvpn`)  
**Website / Support:** https://github.com/duck-vpn/duck-vpn

## 1. Overview
DuckVPN is a client-only VPN application powered by embedded Xray-core. DuckVPN does not operate public VPN servers, does not require user accounts, and does **not** collect, log, store, or sell your personal data, browsing history, DNS queries, or network traffic.

## 2. Information We Do Not Collect
The developer of DuckVPN does not collect or receive:
- Browsing history, traffic destinations, IP addresses, or DNS requests
- Connection timestamps, bandwidth usage, or session logs
- Analytics, advertising identifiers, or third-party tracking telemetry
- Your list of installed applications or camera images

## 3. Data Stored Locally on Your Device
All application data is stored strictly locally on your device:
- Imported subscription URLs and parsed server configurations
- Custom routing profiles, DNS settings, and language preference
- Split-tunneling app selections (package names chosen to bypass or use the VPN)
- Local redacted diagnostic ring-buffer logs (never sent anywhere unless you explicitly export and share them)

You can delete this data at any time by deleting your subscription inside **Settings** or uninstalling DuckVPN.

## 4. Connections to User-Configured Servers
DuckVPN only connects to servers and subscription links that **you** explicitly import:
- **VPN Traffic:** When connected, DuckVPN encrypts and routes your device traffic through the remote server you configured using Android's `VpnService` API (or desktop TUN/proxy). The operator of your chosen VPN server or subscription provider is responsible for how traffic is handled on their servers under their own privacy policy.
- **Subscription Refresh Headers:** When DuckVPN fetches a subscription URL you imported, it sends standard HTTP headers (`User-Agent`, OS name/version, device model, and a salted SHA-256 device hash `x-hwid`) **only to the subscription server you configured**, to support provider device-limit and configuration management. This information is never sent to the DuckVPN developer.
- **Tunnel Health Checks:** While connected, DuckVPN sends periodic lightweight HTTP `204` connectivity probes through the active VPN tunnel (to `cp.cloudflare.com/generate_204` or `www.gstatic.com/generate_204`) solely to detect dropped tunnels and maintain fail-closed reconnection.
- **App Updates:** Google Play builds receive updates exclusively through Google Play and do not check external update servers. Direct (non-Play) builds may check public release metadata (`manifest.json`) on GitHub or a provider-configured mirror.

## 5. Android Permissions and How They Are Used
- **VPN Service (`BIND_VPN_SERVICE`) & Foreground Service (`FOREGROUND_SERVICE_SPECIAL_USE`):** Required for core VPN functionality—establishing an encrypted device-level tunnel to your configured server and keeping the connection active reliably in the background.
- **Installed Applications (`QUERY_ALL_PACKAGES`):** Used strictly on-device when you open **Apps (Split Tunneling)** in Settings so you can select which applications should bypass or use the VPN tunnel. Your installed app list is never collected, shared, or transmitted off your device.
- **Camera (`CAMERA`, optional):** Requested only if you choose to scan a QR code to import a subscription link. Camera frames are processed on-device only and are never stored or transmitted.
- **Notifications (`POST_NOTIFICATIONS`, optional):** Used to display the active VPN status notification while connected.

## 6. User-Initiated Diagnostics Export
If you tap **Settings → Export Logs**, DuckVPN creates a local ZIP archive containing redacted diagnostic logs (automatically stripping UUIDs, private keys, passwords, authentication tokens, and subscription URLs). Logs are never uploaded automatically; you choose whether and where to share the exported file.

## 7. Data Security
All tunnel traffic is encrypted end-to-end between your device and your configured VPN server using the protocol defined in your server configuration (such as VLESS/Reality, VMess, Trojan, or Shadowsocks).

## 8. Children's Privacy
DuckVPN is not directed to children under 13 and does not knowingly collect personal information from anyone.

## 9. Changes to This Policy
If this Privacy Policy changes, the updated version will be published at this URL with a revised effective date.

## 10. Contact
If you have questions about this Privacy Policy, please reach out via the official DuckVPN repository: **https://github.com/duck-vpn/duck-vpn**.
