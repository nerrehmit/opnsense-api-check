# OPNsense 26.7.11: what changed and what it means for oxlorg.opnsense

OPNsense 26.7.11 was released on 2026-12-08 (core tag `26.7.11` = 92892df, plugins tag `26.7.11` = 79dbe8c), followed by the hotfix 26.7.11_1. The collection was checked at upstream `O-X-L/ansible-opnsense` `latest` (c7907a1, 2026-12-05, collection version 26.1.11). That is newer than the db38431 used for the 26.7.10 report: 28 PRs were merged upstream on Dec 5, 13 of them module changes and the rest CI. Nothing was merged since.

**Short version: nothing the collection calls was removed or renamed, and no module newly breaks on 26.7.11.** The static check finds 26 errors and 13 warnings, exactly the same findings as the same collection on 26.7.10. All 11 release-diff entries are INFO (additions, one changed default, one replaced field the collection doesn't use). The most relevant change is in Kea DHCP: a migration repairs most of the 26.7.10 domain-registration problem, but auto-collect now also controls the subnet domain (see below).

## The release in brief

"Short time no see": FreeBSD kernel fixes, many community contributions and two core security advisories.

- **Security:** lockout handler stricter about login success (GHSA-962w-pxc8-rhr4), live log filter field cleansed (GHSA-jc2q-xwmc-r3wh), `ifctl` no longer uses `eval`, and 8 FreeBSD SAs/ENs (bsnmp, linux, unix, setrlimit, socket, ptrace, proc, tcp BBR).
- **Kea:** BOOTP boot settings (`server_hostname`, `boot_file_name`) on subnets and reservations, the system domain is part of option auto-collect, auto-collect defaults to off for new subnets, a one-shot migration for the 26.7.10 domain registration change, string encoding for option 252.
- **Firewall:** a scoped setter for GeoIP settings (`set_geo_ip`), rules with a gateway or reply-to need an explicit direction, legacy rules ACL moved to os-firewall-legacy, source-track for max-src-states.
- **IDS:** optional eve QUIC logging, at most 16 divert listeners, PCAP promiscuous setting restored, rule downloads with timeout.
- **Unbound:** safesearch per provider (`safesearch_providers` replaces the `safesearch` boolean, with a migration), blocklist type "NetAPI compromised domains" (`nac`) replaces the removed ThreatFox IOC.
- **Monit:** "skip service checks during a cron window" (`invertpolltime`), GID test conditions and the custom service path fixed.
- **Bulk delete:** users, CAs, certificates, bridges, interface groups and WireGuard peers accept several UUIDs in one `del` call, and each item is checked.
- **Ports/plugins:** strongSwan 6.2.0, syslog-ng 4.13.0, phalcon 5.24.2, NSS 3.134, expat 2.11.0, unbound 1.26.3 (in _1), os-caddy 2.2.5, os-wol 2.6. os-dyndns and os-opendns are now empty stubs.

Full notes: [opnsense/changelog community/26.7/26.7.11](https://github.com/opnsense/changelog/blob/master/community/26.7/26.7.11).

## Static check result

[report-26.7.11.md](report-26.7.11.md): **26 errors, 13 warnings, 165 notes**, the same 39 errors and warnings as `latest` on 26.7.10. Nothing is new and nothing was fixed by the release.

The 26.7.10 report counted 43 errors because it checked db38431. The 17 fewer errors come from upstream merges, not from OPNsense: #478 (your service endpoints PR) cleared 18 and #503 added one false alarm (`nat_destination ip_protocol 'any'`, which `check()` maps to `''`).

Release diff in endpoints and models the collection uses, all INFO:

| Module | Change | Impact |
|---|---|---|
| `dhcp_subnet`, `dhcp_reservation` | fields `server_hostname` and `boot_file_name` added (BOOTP) | coverage gap |
| `dhcp_subnet` | default of `option_data_autocollect` `1` → `0` | none for playbooks: the module always sends `auto_options` (default `true`). The collection default now differs from the OPNsense default |
| `alias` | action `setGeoIP` added | none today. Relevant for the open upstream `alias_geoip` PR #501 |
| `ids_general` | field `eveLog.quic.enable` added | coverage gap |
| `monit_service` | field `invertpolltime` added | coverage gap |
| `unbound_dnsbl` | `type` option `nac` (NetAPI compromised domains) added | usable right away, `providers` has no fixed choices |
| `unbound_general` | `safesearch` replaced by `safesearch_providers` | none, the collection manages neither |

`stable/26.7` (core 532c909 = 26.7.11_1 plus two small fixes, plugins = the 26.7.11 tag) changes nothing the collection uses.

## Behaviour changes the static check can't see

I read these from the core and plugin diffs (26.7.10 → 26.7.11). I haven't tested them on a firewall.

| Module | What changed | What to do |
|---|---|---|
| `dhcp_subnet`, `dhcp_reservation` (Kea DHCPv4) | Migration `M1_0_8` copies a subnet's `domain_name` option into `ddns_qualifying_suffix` when the suffix is empty and no DDNS server is set. Existing subnets therefore get their reservations registered as `host.<subnet domain>` again after the upgrade, which repairs most of the 26.7.10 change. Subnets created **after** the upgrade don't get the suffix. | **Still needs a collection update**: subnets created by `dhcp_subnet` on 26.7.11 register reservations under the system domain, because `ddns_qualifying_suffix` is in `FIELDS_NOT_SUPPORTED`. |
| `dhcp_subnet` with `auto_options: true` (the module default) | Auto-collect now also sets the subnet's `domain_name` to the system domain. The model does that whenever the Kea general settings are saved (`kea/dhcpv4/set`, i.e. `dhcp_general`), for every subnet with auto-collect on. It already did the same for gateway, DNS and NTP. | A subnet task with its own `domain` and `auto_options: true` reports a change after each `dhcp_general` save and writes the domain back. Use `auto_options: false` when setting `domain`, `gateway`, `dns` or `ntp_servers`. |
| `dhcp_subnet` with `auto_options: false` and no `domain` | The config generator no longer adds the system domain as a fallback for an empty `domain_name`. | Clients of such a subnet no longer get a domain name (option 15). Set `domain` explicitly. The module doc ("set to this firewall's domain name when left empty") is only true with `auto_options: true` now. |
| `rule` | A rule with a `gateway` or `reply_to` and `direction: any` is rejected: "Direction must be explicit with rules that specify routing." | Only tasks that set `direction: any` together with a gateway or reply-to (the default is `in`). |
| `ids_general` | `divert_listeners` maximum 256 → 16. | The module allows 1–255, so 17–255 now fail at the API. Lower the limit to 16. |
| `monit_service` | Type `custom` now requires `path` ("Path is mandatory"). | Custom services without `path` now fail validation. |
| `monit_test` | GID tests accept `failed gid` (before, wrongly, `failed uid`). | Fix only. |
| `trust_ca` | `del` refuses a CA that is still in use ("CA in use"). | None. The module already checks `refcount` before deleting. Its comment "the API does not check if the CA is still in use" is outdated. |
| `ipsec_general` | `unity_dns_split` (`x_28675`) accepts spaces. | Fix only. Several split-DNS names separated by spaces now pass. |
| `user`, `group` | The privilege `page-firewall-rules` moved from core to os-firewall-legacy, and `page-filter-api` is now named "Firewall: Rules". | A task that assigns `page-firewall-rules` fails on a box without os-firewall-legacy. Use `page-filter-api`. |
| `wireguard_peer` | Deleting several peers at once also drops them from their instances. | None, the module deletes one peer at a time. |

These changes don't touch any collection module: firmware size calculation, captive portal template checks, the Wake-on-LAN host status action, os-caddy 2.2.5 options and the os-dyndns/os-opendns stubs.

## What needs module changes

Nothing is urgent for 26.7.11 itself. Worth doing:

1. `dhcp_subnet`: support `ddns_qualifying_suffix` (open since 26.7.10). Also consider warning when `domain`/`gateway`/`dns`/`ntp_servers` are set together with `auto_options: true`, and fix the `domain` description.
2. `ids_general`: `divert_listeners` maximum 16.
3. Coverage, optional: Kea `server_hostname`/`boot_file_name`, IDS `eveLog.quic.enable`, Monit `invertpolltime`.

The 26 static errors that were already there are unchanged. Your open fork PRs clear 6 errors and 5 warnings of them (checked with all open fork PRs merged on top of `latest`: 20 errors, 8 warnings), and upstream PR #543 clears the two `interface_lagg` warnings.
