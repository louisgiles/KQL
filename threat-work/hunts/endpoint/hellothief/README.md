# HelloThief hunt (Windows Hello for Business key theft)

## Hypothesis

An attacker holding local administrator credentials for an Entra-joined Windows
device that keeps its Windows Hello for Business (WHfB) keys in software, with
no TPM behind them, can copy the NGC container, the CNG key files and the
SYSTEM and SECURITY hives over SMB, crack the PIN offline, register a device of
their own and request a Primary Refresh Token with the stolen key. The token
carries an MFA claim, so MFA-based alerting does not fire.

If that happened here, at least one of five things should be visible: the
tool's name, a remote local-account logon followed by collection, the SYSTEM
robocopy the collection falls back to, the stolen key being used on a device or
network it has never been used from, or Entra refusing a Hello key after
containment.

This is a hypothesis-led hunt built from public research in the week the tool
was released (HelloThief, TrustedSec, mid December 2026). A hit is a lead, not
a verdict.

## Queries

| File | Category | Surface | What it looks for |
| --- | --- | --- | --- |
| [`1a-iocs-name-badge.kql`](1a-iocs-name-badge.kql) | IOCs | Defender Advanced Hunting | Tool, repo, loot file and accomplice tooling names across process, file and network events. |
| [`2a-behaviour-knock-then-rummage.kql`](2a-behaviour-knock-then-rummage.kql) | Behaviour | Defender Advanced Hunting | Network logon by a local account, then a hive save, Remote Registry being enabled, a new service or SYSTEM robocopy within ten minutes. |
| [`2b-behaviour-bounced-key.kql`](2b-behaviour-bounced-key.kql) | Post-containment check | Sentinel Log Analytics | Entra refusing a Hello key (AADSTS130004 to 130008), headlined by 130007. Confirms a theft after the device is disabled. |
| [`2c-behaviour-the-changeling.kql`](2c-behaviour-the-changeling.kql) | Behaviour | Sentinel Log Analytics | A Hello key used on a device ID or from a network that is new for the user, scored on whether a key was ever provisioned there and whether the user was in two places at once. |
| [`3a-execution-borrowed-uniform.kql`](3a-execution-borrowed-uniform.kql) | Execution | Defender Advanced Hunting | Robocopy as SYSTEM from a service, or any robocopy naming a Hello or DPAPI key store or the staging folder. |

Suggested run order: 3A, 2A, 2C, 1A. Run 2B after a device has been disabled.
Each file is one independent query.

## Which device ID to expect

The write-up describes one identity path: the attacker registers a new device
and mints the PRT there, so the sign-ins carry the attacker's new device ID,
not the victim's. 2C's "New device ID" path covers that.

The loot also includes the device RSA key and transport keys, so replaying the
victim's real device ID from another network is possible even though the
write-up does not describe it. 2C's "Known device ID" path covers that variant
through its two-places-at-once test. Network novelty on its own is not enough
to call it.

## Population and window

- 1A, 2A and 3A cover every onboarded Windows device in the tenant. The exposed
  population is narrower: Entra-joined devices with software-stored WHfB keys.
  TPM-backed keys are the stated mitigation.
- 2B covers every user sign-in in the tenant.
- 2C covers every user with at least `MinBaselineDays` days of Hello sign-ins
  in the baseline.
- Defaults are 30 days for 1A, 2B and 3A, 14 days for 2A, and a 7 day hunt
  window on a 21 day baseline for 2C, each ending at run time. The tool was
  published in mid December 2026, so activity before that date is other
  tooling with the same shape.

## Starting entities and variables

No starting entity is needed. All five run population-wide.

- `Lookback` in every query.
- `ChainWindow` in 2A: the gap allowed between the logon and each step.
- `HashIOCs` in 1A: an empty slot for SHA256 values. None are published.
- `Primary` and `AllNames` in 1A: the name lists. Keep `Primary` a subset of
  `AllNames`.
- `Baseline`, `MinBaselineDays`, `OverlapWindow`, `MinScore` and the `W_*`
  weights in 2C.
- `KeyStores` in 3A: path fragments that mark a robocopy as touching key
  material.

## Dependencies

- **Required:** `DeviceProcessEvents` (1A, 3A), `DeviceLogonEvents` (2A),
  `SigninLogs` (2B, 2C).
- **Optional enrichment:** `DeviceFileEvents` and `DeviceNetworkEvents` (1A),
  `DeviceFileEvents`, `DeviceRegistryEvents`, `DeviceEvents` and
  `DeviceProcessEvents` as the step arms of 2A,
  `AADNonInteractiveUserSignInLogs` (2B, 2C), `AuditLogs` (2C). All are joined
  with `union isfuzzy=true`. Without `AuditLogs`, 2C cannot tell a provisioned
  key from a stolen one and `KeyNeverProvisioned` stops meaning anything.
- **Avoid as a hard dependency:** Security event 5145 (detailed file share
  auditing), Security 4697 and System 7045. They give the most direct view of
  the theft, but they are rarely collected from workstations, so nothing here
  relies on them.

## Expected benign noise

- **1A, Accomplice tier:** authorised red team or security staff using
  ROADtools or hashcat.
- **2A:** remote management and deployment tooling that authenticates with a
  local admin account and installs a service. One step, "Service installed"
  only, is the usual benign shape. Two or more steps is not.
- **2B:** 130007 and 130008 from lost, retired or stale devices, and the other
  codes from re-imaged or re-enrolled devices. Fleet-wide rows are not
  escalated on their own.
- **2C:** split-tunnel VPN on a new wifi (which really is two places at once),
  travel, a new laptop before its first compliance check-in, and a second
  device the user has not used for Hello inside the baseline.
- **3A, Score 1:** backup or migration jobs whose service runs robocopy
  directly or through a shell. Scores 2 and 3 have no routine explanation.

## Output and decision use

- **1A** returns one row per device, account, tier and parent process with
  first and last seen, hit count and a sample of the evidence.
- **2A** returns one row per device, local account and source IP with the steps
  seen and their detail. `RemoteIP` is the foothold to pivot on. `NamedService`
  rows sort first.
- **2B** returns one row per user and error code with attempts, IPs, device IDs,
  apps and user agents. 130007 sorts first.
- **2C** returns one row per user, device ID and network with the path, the
  score and the three flags behind it. For a "Known device ID" row, compare the
  IPs with the device's `PublicIP` history in Defender `DeviceInfo`: if
  Defender saw the device on that IP, it was the real device roaming.
- **3A** returns one row per robocopy execution with a score, the command line
  and its parent chain.

## Done criteria

Close when every 1A "HelloThief" row, every 2A row with two or more steps or a
named service, every 2C row scoring 3 or more and every 3A row scoring 2 or 3
is tied to a named owner and an authorised activity.

Escalate when any of those cannot be explained. If theft is confirmed, disable
the source device in Entra, delete the user's WHfB authentication method, then
reset the PIN and re-enrol from a trusted device. Revoking sessions does not
invalidate a Hello key. Then run 2B scoped to that device.

## Coverage limits

- Defender does not log file reads over SMB, so the theft of the key files
  itself is invisible here. These queries see what surrounds it.
- Unverified strings: the `WHfB` service name prefix and the `ngc_export`
  staging folder come from a colleague write-up. The TrustedSec post names
  neither, and nor does the tool's README. The loot names `prt_data.json` and
  `token_ms_graph.json` are from the same write-up and are not in the README,
  whose output table lists `whfb_pin_{userid}.hc28100`, `prt.txt` and
  `token_*.json`. The hive temp file names are not published at all.
- 2A and 3A match on shape, and a tool change that drops robocopy would blind
  3A.
- 2A assumes a local account (`AccountDomain` equal to the first 15 characters
  of the device short name). A domain account with local admin rights is
  missed.
- The hive leg of 2A needs the Remote Registry service host to carry
  `RemoteRegistry` or `localService` in its command line. Validate that it
  fires before trusting a zero.
- 1A matches names only, and attacker-side tooling is only visible when it ran
  on an onboarded device.
- 2B only fires after the source device has been disabled.
- 2C rests on two assumptions that have not been tested on live data: that a
  PRT request with a stolen key is logged with the "Windows Hello for Business"
  method like a normal one, and that provisioning a key writes an "Update user"
  audit event carrying `SearchableDeviceKey` with NGC usage. Run it across a
  known-good new laptop enrolment first.
- 2C cannot see a real-ID replay made while the genuine device is idle. There
  is no overlap to find, so that row scores zero unless the country is new.
- 2C needs a Hello baseline. A user below `MinBaselineDays` is skipped.

## Candidates left out

Written and parsed but not promoted here. Worth revisiting if this hunt finds
something or a client has the telemetry:

- SMB reads of the NGC and CNG key folders through `C$` (Security 5145).
- Remote Registry hive saves on their own, without the logon chain.
- NGC-shaped files (a GUID folder of numbered `.dat` files) staged outside the
  LocalService profile.
- Tool command-line shapes and service install events (Security 4697,
  System 7045).
- Defender `DeviceInfo.PublicIP` as an in-query cross-check for 2C, so a device
  seen by Defender on the new IP is closed automatically.

## Validation

Each file parses cleanly with `Kusto.Language`, the same parser the smoke
harness uses, and resolves against hand-written table schemas. None of the five
has been run in a live workspace yet, and there is no known-bad sample.

Run `pwsh ./scripts/test-kql.ps1`, then validate known-benign, ambiguous and
known-suspicious examples in the target workspace before operational use. An
authorised HelloThief run in a lab is the known-bad case.

## Sources

- TrustedSec, "Hello and Goodbye: Extracting WHfB Keys and PINs":
  <https://trustedsec.com/blog/hello-and-goodbye-extracting-whfb-keys-and-pins>
- HelloThief repository README: <https://github.com/OffsecPierogi/HelloThief>
- Threadlinqs TL-2026-8416: <https://intel.threadlinqs.com/threat/TL-2026-8416>
- Microsoft Entra error codes (AADSTS130004 to 130008):
  <https://learn.microsoft.com/entra/identity-platform/reference-error-codes>
