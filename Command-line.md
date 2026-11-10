# Command line

`intunehc.exe` is the console program. The installer adds its folder to the system path, so `intunehc` works in any terminal opened after installation. It runs on Windows 11 as a standard user and saves nothing between runs: every value is given on the command line, in an environment variable, or at a prompt.

```text
intunehc <command> [parameters]
```

> **Important.** Always type the command. With no command, the tool prints its help and does nothing else, even when every parameter is present.

## Commands

| Command | Does | Needs |
|---|---|---|
| `run` | The assessment: obtains the rules, reads the tenant, evaluates the rules and writes the reports | Tenant, client ID, and a secret or certificate thumbprint |
| `check-permissions` | Probes every Graph permission and prints what is granted and what each missing one costs. Downloads no rules and assesses nothing | Tenant, client ID, and a secret or certificate thumbprint |
| `support-bundle` | Zips your own log files into one file you can read and choose to send | Nothing |
| `help` | Prints usage, every parameter, the environment variable names and examples. `--help` after any command does the same | Nothing |

`appmatch`, installed beside `intunehc`, is a program of its own: it shows which app list entry each application in a Discovered apps export is, before you run an assessment. See [Testing names with appmatch](Adding-your-own-applications#testing-names-with-appmatch).

### run

```powershell
intunehc run --tenant contoso.com --client-id 11111111-2222-3333-4444-555555555555
```

The run prints each stage as it starts, then a summary:

```text
Assessing contoso.com. Scope: Whole tenant.
  Collecting
  Collecting ManagedDevices
  ...
  Evaluating
  Rendering

Overall score 72 out of 100, maturity Defined.
38 findings raised, 9 rules not evaluated, rule pack 2026.10.25.
  APP-002, APP-012, APP-019: the fact AppInstallStatus is unavailable: ...
Reports written to C:\Users\alex\Desktop\IntuneHC\contoso.com 2026-10-27 0905
  Executive: Executive report.docx
  Executive: Executive report.pdf
  Technical: Technical findings.docx
  Technical: Technical findings.pdf
```

Rules that were not evaluated are grouped by reason, up to six groups; the rest are in the log and on the report's coverage page. A rule in the rules that this version could not read is counted among them and then named on a line of its own, after `Error: <n> rules in the rule pack could not be read and were not assessed.`, with the reason; the run still finishes with exit code 0. When the run used the cached rules rather than a fresh download, the pack version is followed by `(cached copy from <date>, because <reason>)`. See [Where rules come from](Where-rules-come-from).

A run that cannot continue prints `The run stopped:` with the reason, then `Error code` with a code that [Error codes](Error-codes) explains, then where that explanation is on this computer:

```text
The run stopped: The rules could not be downloaded from ...
Error code HC-PACK-006.
What it means and what to do: C:\Program Files\RFLSystems\IntuneHC\docs\Error-codes.html#hc-pack-006
```

Paste the path into a browser to open the page at that code. If the documentation is not installed beside the tool, the line names the code and the Error codes page instead.

### check-permissions

```powershell
intunehc check-permissions --tenant contoso.com --client-id 11111111-2222-3333-4444-555555555555
```

```text
Checking permissions.

Permission                               Granted
------------------------------------------------
DeviceManagementConfiguration.Read.All   yes
DeviceManagementManagedDevices.Read.All  yes
...
RoleManagement.Read.Directory            no
Application.Read.All                     no
...

10 of 12 permissions granted.
  Missing RoleManagement.Read.Directory: Entra role assignments and PIM eligibility
  Missing Application.Read.All: Applications holding Graph permissions, and which of those permissions can change Intune
```

The list has a line for each of the twelve permissions. When a third or fewer are granted, the check adds `So little is granted that the report would be thin. Grant more before running.` A tenant that issues no token stops the check with its error code, `Nothing about the tenant's permissions is known, because no token was issued.`, and where the code is explained, as a run does. The check writes no file; each permission that is not granted is also a warning in the log, with what it costs, and a run logs them the same way. See [App registration](App-registration).

### support-bundle

```powershell
intunehc support-bundle --output C:\Temp
```

Writes `intunehc-support-<yyyy-MM-dd-HHmm>.zip`, stamped in UTC, to `--output`, or to `IntuneHC` on your Desktop. It holds your own log files and nothing else: `intunehc-<you>.log` and the older files it rolled into. Other people's logs on this computer stay out, because they are theirs to send. Open the bundle and read it before you send it to anyone. It needs no tenant, client ID or secret, and signs in to nothing. When you have no log yet, it says `There are no logs of yours to bundle yet.` and writes nothing.

## Parameters

Write a parameter as `--name value` or `--name=value`. Names ignore case. A parameter the tool does not have is refused, with the nearest one it does have, for example `--no-trend is not a parameter. Did you mean --no-trends?`

### Connection

| Parameter | Environment variable | Notes |
|---|---|---|
| `--tenant <name>` | `INTUNEHC_TENANT` | The tenant name you sign in with, such as `contoso.com`, or the tenant ID. Required by `run` and `check-permissions` |
| `--client-id <guid>` | `INTUNEHC_CLIENT_ID` | The application ID of your app registration. Required by `run` and `check-permissions` |
| `--client-secret <secret>` | `INTUNEHC_CLIENT_SECRET` | Leave it out and the tool prompts `Client secret:` without echoing what you type. A secret typed on the command line reaches your shell history and the process list, so the tool accepts it with a warning; prefer the prompt or the variable, which draws none |
| `--certificate-thumbprint <hex>` | `INTUNEHC_CERTIFICATE_THUMBPRINT` | A certificate in your personal certificate store, used instead of a secret. See [App registration](App-registration#or-use-a-certificate). Give one or the other: a secret and a thumbprint together, from the command line or the environment, are refused |

A secret typed on the command line is accepted, with this warning first:

```text
Warning: --client-secret was typed on the command line, which keeps it in the shell history and shows it in the process list. Leave it out to be asked for it, or set INTUNEHC_CLIENT_SECRET.
```

The prompt appears only in an interactive console. A scheduled or redirected run must take the secret from `INTUNEHC_CLIENT_SECRET`, or sign in with a certificate; without either it stops before signing in, with exit code 1:

```text
No client secret was given, and it cannot be asked for because input is redirected. Set INTUNEHC_CLIENT_SECRET, or give --certificate-thumbprint.
```

Pressing Enter or Esc at the prompt without typing a secret stops the same way, with `No client secret was given, so the tool cannot sign in.`

### Rules

| Parameter | Environment variable | Notes |
|---|---|---|
| `--pack <folder or zip>` | | Read the rules from this copy instead of downloading them: a pack folder, its `Rules` folder, or a zip of either. Nothing is downloaded or cached |
| `--app-list <file or folder>` | | Read the app list from `AppListVersion.json`, or the one in this folder, instead of downloading it. Nothing is downloaded or cached, and if the file cannot be read the rules that use it are not assessed. See [The app list](Where-rules-come-from#the-app-list) and [Adding your own applications](Adding-your-own-applications) |
| `--windows-builds <file or folder>` | | Read the Windows build list from `windows-builds.json`, or the one in this folder, instead of downloading it. Nothing is downloaded or cached, and if the file cannot be read the rules that use it are not assessed. See [The Windows build list](Where-rules-come-from#the-windows-build-list) |
| `--rules-url <https url>` | `INTUNEHC_RULES_URL` | Download the rules from this address for this run, instead of the address in `appsettings.json`. Only `https` is accepted |
| `--rules <list>` | | Assess only these rules: identifiers and domain wildcards separated by commas, such as `SEC-*,UPD-008`. Every rule when omitted. See [Assessing some of the rules](#assessing-some-of-the-rules) |

[Where rules come from](Where-rules-come-from) explains the order the tool tries them in.

#### Assessing some of the rules

`--rules "SEC-*,UPD-008"` assesses every endpoint security rule and one update rule, and nothing else. A domain's wildcard, its three letters and `-*`, takes in every rule of that domain, including any a newer download adds; the [Rule catalogue](Rule-catalogue) lists the identifiers. The interface offers the same choice as **Rules to assess** on Setup.

A run limited this way:

- writes on the report cover and its scope page which rules it assessed, and that its scores cover those rules alone;
- is compared with no earlier run, because every rule it left out would look resolved, so its report has no **Since the last assessment** chapter;
- is kept in the trend history marked as limited, so that no later run is compared with it either.

A choice the rules hold none of stops the run with [HC-PACK-009](Error-codes#hc-pack-009) rather than scoring nothing as a perfect 100.

### Reporting

| Parameter | Environment variable | Default | Notes |
|---|---|---|---|
| `--output <folder>` | `INTUNEHC_OUTPUT` | A new folder per run, `Desktop\IntuneHC\<tenant> <yyyy-MM-dd HHmm>`, stamped in UTC | Where the reports go. For `run` it may name `{TenantName}`, `{Date}` and `{Time}`, below |
| `--template <file>` | `INTUNEHC_TEMPLATE` | The built-in template | Your own `.dotx` or `.docx` to style the reports. A file that cannot be found is a warning, and the built-in template is used. A `.styles.json` file beside it with the same name is read too; see [Naming your own styles](Reading-the-reports#naming-your-own-styles) |
| `--no-pdf` | | PDFs are written | Write the Word files only |
| `--no-trends` | | Trend history is kept | Neither read nor write the trend history for this run, so the report has no comparison with earlier runs |
| `--culture <name>` | | This computer's culture | How numbers and dates are formatted, such as `en-GB` or `de-DE`. The report text stays in English |
| `--date-format <format>` | | `dd/MM/yyyy HH:mm` | How dates and times read in the reports, as a .NET format string |

On a run, `--output` may carry three placeholders, in any case, filled in as the run starts:

| Placeholder | Becomes |
|---|---|
| `{TenantName}` | The tenant name as typed |
| `{Date}` | Today's date on this computer, in its short regional format, or that of `--culture` |
| `{Time}` | The time now on this computer, in the same format |

Characters a folder name cannot hold become `-`, so `--output "D:\Reports\{TenantName} {Date}"` makes `D:\Reports\contoso.com 27-10-2026`. Any other name in braces stops the run before it starts. A fixed folder with no placeholders is used as it is, so the next run into it replaces the reports, which always have the same file names. `support-bundle` takes `--output` as typed.

### Scope

Narrow the devices counted. Each filter changes the device counts and the share of the estate a finding affects; none narrows the policies, applications or settings read.

| Parameter | Keeps only |
|---|---|
| `--group <guid>` | Devices that are members of this Entra group, by its object ID. A group of users keeps no devices |
| `--os <name>` | Devices whose operating system is exactly this, ignoring case, such as `Windows` |
| `--ownership <company or personal>` | Devices with this ownership |
| `--name-like <text>` | Devices whose name contains this text, ignoring case |
| `--last-sync-days <days>` | Devices that checked in within this many days |
| `--sample <count>` | The first this-many devices, sorted by name, for a quick look |

`--last-sync-days` and `--sample` take whole numbers greater than zero; anything else is refused before the run starts. The run's first line and the report's scope page name the scope used.

### Logging

| Parameter | Environment variable | Default |
|---|---|---|
| `--loglevel <level>` | `INTUNEHC_LOGLEVEL` | `information` |

The levels are `verbose`, `debug`, `information`, `warning` and `error`. The level filters the log file, `%ProgramData%\rflsystems\intuneHC\logs\intunehc-<user>.log`. At `information` and above the screen shows warnings and errors only; at `debug` or `verbose` the screen shows what the file shows, so you can watch the run. `verbose` adds every Graph request and its status, which is what a support conversation usually needs. The secret, the client ID, the certificate thumbprint and the tenant ID appear as `****` at every level: the tenant ID whether you typed it as `--tenant` or the tool learned it at sign-in. A tenant you named by its domain appears by that name.

### Network

| Parameter | Environment variable | Default |
|---|---|---|
| `--proxy <url>` | `INTUNEHC_PROXY` | `HTTPS_PROXY` or `ALL_PROXY` if set, otherwise the system proxy settings |

The proxy carries everything the tool sends: sign-in to `login.microsoftonline.com`, Graph, and the downloads of the rules, the app list and the Windows build list. It must be an absolute `http` or `https` address, such as `http://proxy.contoso.com:8080`; anything else, typed or from `INTUNEHC_PROXY`, stops the command before it starts with `--proxy: The proxy is not an absolute http or https address, such as http://proxy.contoso.com:8080.` The log's first lines say `Proxy` with the address in use, or `System proxy settings`.

### Environment variables

Every variable in the tables above fills in the parameter when the command line does not give it; a value on the command line wins. The variables are how a scheduled task keeps the secret off the command line.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success. For `check-permissions`, every permission is granted |
| `1` | An error, a refused parameter, or a run that was stopped or could not continue |
| `2` | From `check-permissions` only: the check completed and at least one permission is missing |

## Stopping a run

Press **Ctrl+C**. The tool stops promptly, writes no report and says `Stopped. Nothing was written.` with exit code 1.

## Examples

Assess a tenant, prompting for the secret, and write the reports into a folder per tenant and day:

```powershell
intunehc run --tenant contoso.com --client-id 11111111-2222-3333-4444-555555555555 --output "D:\Reports\{TenantName} {Date}"
```

Use your own Word template and skip the PDFs:

```powershell
intunehc run --tenant contoso.com --client-id 11111111-2222-3333-4444-555555555555 --template "D:\Templates\house.dotx" --no-pdf
```

Run on a network that cannot reach GitHub, from a rules zip you copied across:

```powershell
intunehc run --tenant contoso.com --client-id 11111111-2222-3333-4444-555555555555 --pack "D:\Rules\rulepack-2026.10.25.zip"
```

Try a branch of the rules for one run:

```powershell
intunehc run --tenant contoso.com --client-id 11111111-2222-3333-4444-555555555555 --rules-url "https://github.com/<owner>/<repo>/archive/refs/heads/<branch>.zip"
```

Gate a script on the permissions before running:

```powershell
$env:INTUNEHC_TENANT = 'contoso.com'
$env:INTUNEHC_CLIENT_ID = '11111111-2222-3333-4444-555555555555'
$secret = Read-Host -Prompt 'Client secret' -AsSecureString
$env:INTUNEHC_CLIENT_SECRET = [System.Net.NetworkCredential]::new('', $secret).Password

intunehc check-permissions
switch ($LASTEXITCODE) {
    0 { intunehc run }
    2 { Write-Warning 'Some permissions are missing; the report will skip the rules that need them.'; intunehc run }
    default { Write-Error 'The permission check failed. Read the message above.' }
}
```

## Running on a schedule

A scheduled run has no console to prompt on, so it takes the secret from `INTUNEHC_CLIENT_SECRET`. Keep the secret out of the task definition and out of machine-wide variables: store it encrypted for the account the task runs as, and set the variable inside the script.

Once, signed in as the account the task will run as, store the client ID and secret, encrypted with Windows data protection so only that account on this computer can read them:

```powershell
Get-Credential -UserName '11111111-2222-3333-4444-555555555555' -Message 'Paste the client secret as the password' |
    Export-Clixml -Path "$env:LOCALAPPDATA\intunehc-contoso.xml"
```

The script the task runs, for example `D:\Scripts\Assess-Contoso.ps1`:

```powershell
$credential = Import-Clixml -Path "$env:LOCALAPPDATA\intunehc-contoso.xml"
$env:INTUNEHC_CLIENT_SECRET = $credential.GetNetworkCredential().Password

intunehc run --tenant contoso.com --client-id $credential.UserName --output "D:\Reports\{TenantName} {Date}"
exit $LASTEXITCODE
```

Register the task to run weekly whether or not the account is signed in:

```powershell
$action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -ExecutionPolicy Bypass -File "D:\Scripts\Assess-Contoso.ps1"'
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 6am
Register-ScheduledTask -TaskName 'Intune HealthCheck, Contoso' -Action $action -Trigger $trigger -User 'CONTOSO\svc-intunehc' -Password (Read-Host -Prompt 'Account password')
```

## When the tool stops unexpectedly

An unexpected failure prints `The tool stopped unexpectedly:` with the error and its detail, then suggests a support bundle. The log holds the rest. See [Troubleshooting](Troubleshooting).
