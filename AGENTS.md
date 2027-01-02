# Router management development

## Boundaries

- Use the independent HTTP client directly when MCP transport is unnecessary. Importing the client does not contact the router.
- Obtain explicit user scope before live mutations. Approval for a DHCP reservation does not approve DHCP pool, DNS, Wi-Fi, WAN, VPN, firewall, reboot or reset changes.
- Keep writes and dangerous actions disabled for discovery. Do not retry mutations automatically, including after timeouts or failed verification.
- Do not guess credentials, elevate privileges, bypass certificate verification, or assume disabled UI controls grant authorization.
- Never print credentials, session material, configuration exports or raw responses that may contain secrets.

## Local host integration

- Shared credentials belong only in the host's central `~/.env`, not in this checkout. Load them into the process environment without printing them.
- Required client configuration: `ROUTER_BASE_URL`, `ROUTER_USERNAME`, `ROUTER_PASSWORD`. A self-signed HTTPS endpoint also needs an independently verified `ROUTER_TLS_SHA256`.
- Browser-vault credentials must only be used through the supported browser-vault flow; do not extract them for the HTTP client.
- Keep installation-specific evidence and snapshots in ignored `private/` with restrictive permissions. Do not publish live IP/MAC addresses, client lists, SSIDs, firmware dumps, certificates, or captures.

## Development and verification

```sh
npm ci --ignore-scripts
npm run check
npm run build
npm audit
```

Write a failing test before implementing a new operation or fixing a bug. Exercise the real client against synthetic local fixtures; keep cryptographic primitives and envelopes unchanged unless performing ordinary compatibility maintenance. Offline success is not live-device verification.

## DHCP reservation workflow

1. Read current DHCP configuration, current leases and all reservations. Identify the intended printer by current hostname/model and MAC, not a historical address alone.
2. Prefer retaining its current address if valid and conflict-free. Check subnet, network/broadcast/gateway exclusions, other leases and reservations, and the router's reservation/pool rules.
3. Read the actual form and normalization hooks when the catalog contains only candidate fields. Do not infer the meaning of hidden fields or blindly submit catalog candidates.
4. Snapshot the prior reservation state privately; preserve every unrelated reservation and DHCP setting.
5. Implement/test only the missing narrow path. Use the existing authenticated client request mechanism, explicit confirmation, and no dangerous-action opt-in.
6. Apply once. Read the exact reservation table back freshly and compare the printer's MAC/address plus all unrelated rows and DHCP settings. If the result is uncertain, stop rather than repeat.
7. Verify printer reachability without printing a test page, initiating a scan, rebooting it, or forcing a lease renewal unless separately approved. Distinguish reservation persistence from a DHCP renewal actually observed.
8. Record live evidence separately from source-derived or mock-tested behavior. Never mark the whole endpoint verified from one successful narrow operation.

VPN reachability is separate from reserving an address. Test it from a real connected VPN client when requested. LAN reachability or a probe inside the VPN server container alone does not prove end-to-end client connectivity. Do not expose printer ports to the WAN; routed VPNs also do not ordinarily carry mDNS discovery.
