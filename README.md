# URnetwork residential (US)

America residential egress. HTTP(S) proxy, exits on Alabama home broadband.

| client | url |
|---|---|
| Clash / mihomo / FlClash / Stash | `https://raw.githubusercontent.com/352388732/ur-sub/main/clash.yaml` |
| sing-box (SFI/SFM/SFA) | `https://raw.githubusercontent.com/352388732/ur-sub/main/singbox.json` |
| Shadowrocket / Quantumult X | `https://raw.githubusercontent.com/352388732/ur-sub/main/uri.txt` |

## Notes

- This is a plain HTTP(S) proxy, not VMess/VLESS. v2rayN's subscription parser does not read `http://` share links, so it will not import here.
- Free tier allows one active proxy and 30 GiB/day across the whole account. Sharing it widely will exhaust the quota and cause rate limits.
- The exit IP rotates among several residential ISP addresses. It is not a fixed IP.
