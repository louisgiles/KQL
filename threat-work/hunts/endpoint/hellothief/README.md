# HelloThief hunt (Windows Hello for Business key theft)

## Hypothesis

An attacker holding local administrator credentials for an Entra-joined Windows
device that keeps its Windows Hello for Business (WHfB) keys in software, with
no TPM behind them, can copy the NGC container, the CNG key files and the
SYSTEM and SECURITY hives over SMB, crack the PIN offline, register a device of
their own and request a Primary Refresh Token with the stolen key. The token
carries an MFA claim, so MFA-based alerting does not fire.

If that happened here, at least one of four things should be visible: the
tool's name, a remote local-account logon followed by collection, the SYSTEM
robocopy the collection falls back to, or Entra refusing a Hello key.

This is a hypothesis-led hunt built from public research in the week the tool
was released (HelloThief, TrustedSec, mid December 2026). A hit is a lead, not
a verdict.

## Queries

| File | Category | Surface | What it looks for |
| --- | --- | --- | --- |
| [`1a-iocs-name-badge.kql`](1a-iocs-name-badge.kql) | IOCs | Defender Advanced Hunting | Tool, repo and accomplice tooling names across process, file and network events. |
| [`2a-behaviour-knock-then-rummage.kql`](2a-behaviour-knock-then-rummage.kql) | Behaviour | Defender Advanced Hunting | NTLM network logon by a local account, then a hive save, a new service or SYSTEM robocopy within ten minutes. |
| [`2b-behaviour-bounced-key.kql`](2b-behaviour-bounced-key.kql) | Behaviour | Sentinel Log Analytics | Entra refusing a Hello key (AADSTS130004 to 130008), headlined by 130007. |
| [`3a-execution-borrowed-uniform.kql`](3a-execution-borrowed-uniform.kql) | Execution | Defender Advanced Hunting | Robocopy as SYSTEM from a service, or any robocopy naming a Hello or DPAPI key store. |

Suggested run order: 3A, then 2A, then 1A, then 2B. Each file is one
independent query.

## Population and window

- 1A, 2A and 3A cover every onboarded Windows device in the tenant. The exposed
  population is narrower: Entra-joined devices with software-stored WHfB keys.
  TPM-backed keys are the stated mitigation.
- 2B covers every user sign-in in the tenant.
- Defaults are 30 days for 1A, 2B and 3A and 14 days for 2A, each ending at run
  time. The tool was published in mid December 2026, so activity before that
  date is other tooling with the same shape.

## Starting entities and variables

No starting entity is needed. All four run population-wide.

- `Lookback` in every query.
- `ChainWindow` in 2A: the gap allowed between the logon and each step.
- `HashIOCs` in 1A: an empty slot for SHA256 values. None are published.
- `Primary` and `AllNames` in 1A: the name lists. Keep `Primary` a subset of
  `AllNames`.
- `KeyStores` in 3A: path fragments that mark a robocopy as touching key
  material.

## Dependencies

- **Required:** `DeviceProcessEvents` (1A, 3A), `DeviceLogonEvents` (2A),
  `SigninLogs` (2B).
- **Optional enrichment:** `DeviceFileEvents` and `DeviceNetworkEvents` (1A),
  `DeviceFileEvents`, `DeviceEvents` and `DeviceProcessEvents` as the step arms
  of 2A, `AADNonInteractiveUserSignInLogs` (2B). All are joined with
  `union isfuzzy=true`.
- **Avoid as a hard dependency:** Security event 5145 (detailed file share
  auditing), Security 4697 and System 7045. They give the most direct view of
  the theft, but they are rarely collected from workstations, so nothing here
  relies on them.

## Expected benign noise

- **1A, Accomplice tier:** authorised red team or security staff using
  ROADtools or hashcat.
- **2A:** remote management and deployment tooling that authenticates with a
  local admin account and installs a service. One step, "Service installed"
  only, is the usual benign shape. Two or three steps is not.
- **2B:** 130004, 130005, 130006 and 130008 from re-imaged, deleted or
  re-enrolled devices.
- **3A, Score 1:** backup or migration jobs that run robocopy as SYSTEM from a
  service. Scores 2 and 3 have no routine explanation.

## Output and decision use

- **1A** returns one row per device, account, tier and parent process with
  first and last seen, hit count and a sample of the evidence.
- **2A** returns one row per device, local account and source IP with the steps
  seen and their detail. `RemoteIP` is the foothold to pivot on.
- **2B** returns one row per user and error code with attempts, IPs, device IDs,
  apps and user agents. 130007 sorts first.
- **3A** returns one row per robocopy execution with a score, the command line
  and its parent chain.

## Done criteria

Close when every 1A "HelloThief" row, every 2A row with two or more steps,
every 2B 130007 row and every 3A row scoring 2 or 3 is tied to a named owner
and an authorised activity.

Escalate when any of those cannot be explained. If theft is confirmed, disable
the source device in Entra, delete the user's WHfB authentication method, then
reset the PIN and re-enrol from a trusted device. Revoking sessions does not
invalidate a Hello key.

## Coverage limits

- Defender does not log file reads over SMB, so the theft of the key files
  itself is invisible to these four queries. They see what surrounds it.
- The temporary service name, the staging path and the hive temp file names
  are not published. 2A and 3A match on shape, and a tool change that drops
  robocopy would blind 3A.
- 2A assumes a local account (`AccountDomain` equal to the device short name).
  A domain account with local admin rights is missed.
- The hive leg of 2A needs the Remote Registry service host to carry
  `RemoteRegistry` or `localService` in its command line.
- 1A matches names only, and attacker-side tooling is only visible when it ran
  on an onboarded device.
- 2B only fires after the source device has been disabled. It confirms a theft
  that has already been contained. It does not find one early.
- Use of a stolen key before containment is not covered by this cut.

## Candidates left out

Written and parsed but not promoted here. Worth revisiting if this hunt finds
something or a client has the telemetry:

- SMB reads of the NGC and CNG key folders through `C$` (Security 5145).
- Remote Registry hive saves on their own, without the logon chain.
- NGC-shaped files (a GUID folder of numbered `.dat` files) staged outside the
  LocalService profile.
- A device registration followed by first-time Hello sign-in on a new device
  with no fresh NGC key registered in between. Hypothesis grade.
- Tool command-line shapes and service install events (Security 4697,
  System 7045).

## Validation

Each file parses cleanly with `Kusto.Language`, the same parser the smoke
harness uses, and resolves against hand-written table schemas. None of the four
has been run in a live workspace yet, and there is no known-bad sample.

Run `pwsh ./scripts/test-kql.ps1`, then validate known-benign, ambiguous and
known-suspicious examples in the target workspace before operational use. An
authorised HelloThief run in a lab is the known-bad case.

## Sources

- TrustedSec, "Hello and Goodbye: Extracting WHfB Keys and PINs":
  <https://trustedsec.com/blog/hello-and-goodbye-extracting-whfb-keys-and-pins>
- Threadlinqs TL-2026-8416: <https://intel.threadlinqs.com/threat/TL-2026-8416>
- Microsoft Entra error codes (AADSTS130004 to 130008):
  <https://learn.microsoft.com/entra/identity-platform/reference-error-codes>
