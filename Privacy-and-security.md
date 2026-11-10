# Privacy and security

Intune HealthCheck runs on your own computer, signs in with an app registration your organisation owns, reads your tenant through Microsoft Graph and writes the reports to a folder you choose. This page sets out exactly what it reads, sends and keeps, so you can check it before you grant anything.

## What the tool never does

- It never sends tenant data, findings, scores or reports anywhere. There is no vendor server and no telemetry, and the tool does not report that a run happened. The only record of past runs it keeps is the [trend file](#the-trend-file), on the computer it runs on.
- It never writes to your tenant. It reads with GET requests, plus three fixed Intune report actions that change nothing; see [Read-only access](#read-only-access).
- It never writes collected tenant data to disk, except as the content of the reports you asked for.
- It never needs to run elevated. Installing needs an administrator; running does not.
- The console never saves connection details. The interface saves its last setup only for you, encrypted; see [The saved interface setup](#the-saved-interface-setup).

## Network traffic

![Network and data flow: on this computer the tool holds tenant data in memory and writes only the reports, its logs, overrides, trends.db and the rules cache under ProgramData, and the saved setup under LocalAppData. It calls login.microsoftonline.com to sign in, graph.microsoft.com to read the tenant, and github.com for one anonymous download of the rules zip and, when APP-007 or APP-021 is assessed, one of the app list, and when CMP-004, DEV-006, UPD-011 or UPD-013 is assessed, one of the Windows build list. There is no vendor server and no telemetry.](images/network.svg)

| Destination | Why | What is sent |
|---|---|---|
| `login.microsoftonline.com` | Sign-in with your app registration | The tenant name, the client ID, and the client secret or a proof signed with the certificate, as for any sign-in |
| `graph.microsoft.com` | Reading the tenant | Read requests with the token |
| The rules address, normally on `github.com` | Downloading the rules zip, once per run, unless `--pack` names a local copy | One anonymous GET with the user agent `intunehc/<version>`. Nothing about the tenant, the run or you |
| The app list address, normally on `github.com` | Downloading the app list, `AppListVersion.json`, once per run when APP-007 or APP-021 is assessed, and never when you name a copy with `--app-list` or on Setup | The same: one anonymous GET, nothing about the tenant, the run or you |
| The Windows build list address, normally on `github.com` | Downloading the Windows build list, `windows-builds.json`, once per run when CMP-004, DEV-006, UPD-011 or UPD-013 is assessed, and never when you name a copy with `--windows-builds` or on Setup | The same: one anonymous GET, nothing about the tenant, the run or you |

GitHub answers a release or branch archive address by redirecting to its own download host, which a proxy allow list must also permit. At the time of writing this is `raw.githubusercontent.com` for the published rules, a file in a repository; `release-assets.githubusercontent.com` or `objects.githubusercontent.com` for release assets; and `codeload.github.com` for branch archives.

The rules download is subject to GitHub's own terms, like any HTTPS request: GitHub sees the computer's public IP address and the tool version. The vendor sees no more than the aggregate download counts GitHub shows a repository owner.

## Read-only access

Every Graph permission the tool asks for is a read permission, and every request is a GET, with three exceptions. All three are fixed Intune report actions that read and change nothing:

| Action | Used for | Under |
|---|---|---|
| `evaluateAssignmentFilter` | Counting the devices an assignment filter matches, for the filter rules | `DeviceManagementConfiguration.Read.All` |
| `reports/getAppsInstallSummaryReport` | Per-application install counts, for the application install rules | `DeviceManagementApps.Read.All` |
| `reports/getConfigurationPolicyNonComplianceSummaryReport` | Intune's assignment failures report: how many devices each Settings Catalog profile, endpoint security policy and security baseline succeeded, errored, failed, conflicted, did not apply or is pending on, for CFG-004 | `DeviceManagementConfiguration.Read.All` |

Each is called only when a rule in the run needs it. Its path and body are fixed in the tool, and the body carries nothing about the tenant.

Every permission is optional. A missing permission skips the rules that need it and is listed on the report's coverage page. See [App registration](App-registration).

> **Important.** Application permissions ignore Intune scope tags. The tool reads the whole tenant whatever delegation you have built in Intune, because that is how Microsoft Graph application permissions work.

## Files written on this computer

`<root>` is `%ProgramData%\rflsystems\intuneHC`, shared by every user of the computer. If your account cannot write there, which the installer normally allows, it is `%LocalAppData%\rflsystems\intuneHC` instead.

| File | Where | Holds |
|---|---|---|
| The reports | The folder you choose; see [Reading the reports](Reading-the-reports#where-the-reports-go) | Your tenant's configuration as the findings describe it: policy, group, application and account names in the evidence tables. They are your documents; protect them as you would the tenant configuration |
| Logs | `<root>\logs\intunehc-<user>.log`, one file per Windows user, five older files kept | Progress, counts, identifiers, timings, warnings and error codes. See [Logs](#logs) |
| Overrides | `<root>\overrides\<tenant>.json` | Your suppressions and parameter changes: rule identifiers, justifications, dates, and whatever you put in parameters, such as account names to exclude |
| App name overrides | `<root>\overrides\apps.json` | Application names as Intune reports them, and the app list entry each is. You write it; the tool only reads it, and the log never repeats the names |
| Naming conventions | `<root>\overrides\naming.json`, or `<root>\overrides\<tenant>.naming.json` for one tenant | The patterns your object names follow, one for each kind of object. You write it; the tool only reads it, and the log never repeats a pattern |
| Trend history | `<root>\trends.db` | See [The trend file](#the-trend-file) |
| Rules cache | `<root>\pack\rules.zip` | The last rules zip that downloaded and read cleanly, or the one the installer placed there. Rules only, never tenant data |
| App list and Windows build list caches | `<root>\pack\AppListVersion.json` and `<root>\pack\windows-builds.json` | The last copy of each list that downloaded and read cleanly, or the one the installer placed there. Application versions, and Windows builds with their dates, only; never tenant data |
| Appearance | `%LocalAppData%\rflsystems\intuneHC\interface.json` | Light, dark or system |
| Saved setup | `%LocalAppData%\rflsystems\intuneHC\setup.dat` | The interface's last Setup page, encrypted. See [The saved interface setup](#the-saved-interface-setup) |
| Support bundle | The folder you choose | The log files. See [Support bundles](#support-bundles) |

What the tool collects from Graph is held in memory for the run and released when it ends. There is no snapshot, no working folder and no cache of Graph responses.

## Logs

The logs are in CMTrace format, one file per Windows user. The client secret, the client ID, the certificate thumbprint and the tenant ID are replaced with `****` wherever they would appear: a tenant ID typed as the tenant, and the one the tenant returns at sign-in. The tenant name you typed does appear, so a log can be told apart from another.

The logs are meant to carry counts, identifiers, timings and error codes, and not the settings or names held in your tenant. At `--loglevel verbose` they also list every Graph request with its status. Read a log before you share it.

## The saved interface setup

So that you need not type the connection details every time, the interface saves everything on its Setup page, the client secret or certificate thumbprint included, when you start a run or a permission check. It fills the page in at the next launch.

- The file is `%LocalAppData%\rflsystems\intuneHC\setup.dat`, in your own folder, not shared with other users and not part of a roaming profile.
- It is encrypted with the Windows data protection API for your account on this computer. Another user of the same computer, including another administrator, cannot read it, and it cannot be read on another computer.
- Anything that runs as you, on this computer, can ask Windows to decrypt it. Treat this computer and your account accordingly.
- **Forget saved setup** on the Setup page deletes the file and empties the page.
- If an administrator resets your Windows password, the key is lost and the saved setup reads as unreadable. The next run or permission check replaces it.

The console saves nothing. It takes the connection details from the command line, the environment or a masked prompt on every run.

## The trend file

`trends.db` lets the next report say what changed. It holds, for each run: the tenant ID and display name, the run time, the tool and rule pack versions, whether a scope narrowed the run, whether the run was limited to chosen rules, the device count, the overall and domain scores; and for each rule that raised: its identifier, severity, item count, exposure and score.

It holds no device names, user names, group names, policy names or setting values, no titles or evidence, and not the scope itself, because a scope's filters can name a group or part of a device name. A trend file written by an earlier version that kept the scope's text loses it the next time the tool opens the file. The console's `--no-trends` skips it for a run; the interface always keeps it. Delete the file to clear the history.

## Support bundles

`intunehc support-bundle` zips your own log files into `intunehc-support-<date>-<time>.zip` in the folder you name: `intunehc-<you>.log` and the older files it rolled into. Other people's logs on this computer stay out, because they are theirs to send. It needs no tenant, client ID or secret. It holds no reports, no overrides, no trend history and no Graph responses.

The tool never sends a bundle. It is your file: read it, and send it yourself only if you choose to.

## How the rules are trusted

The rules are a public zip, downloaded over HTTPS, neither signed nor encrypted. Anyone can read them. Two things make that safe:

- **HTTPS.** An address that is not https is refused.
- **The sandbox.** A rule is an expression evaluated with no access to files, the network or reflection, and with a time budget. A tampered rule could report something untrue, but it cannot do anything else.

A downloaded zip replaces the cache only once it has read cleanly as a rule pack. The report cover names the pack version, and says when a cached copy was used because the download failed.

## Unsigned binaries

The installer and both executables are not code-signed, so Windows SmartScreen may warn that the publisher is unknown. Check the file's hash against the one published with the release before you install. The tool downloads no updates of its own.
