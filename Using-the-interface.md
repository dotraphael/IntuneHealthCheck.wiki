# Using the interface

The interface is **Intune HealthCheck** in the Start menu. It runs as you, needs no elevation, and has five pages in the navigation on the left: **Home**, **Setup**, **Run**, **Results** and **Settings**.

A first assessment goes Setup, Run, Results, in that order.

## Home

Home says where this computer will get its rules before you type anything.

The **Rules** card shows one of three things:

| It says | Meaning |
|---|---|
| An address, followed by `from` and a file | Runs download the published rules from that address. The file is the `appsettings.json` it was read from |
| `No rules address is configured. Runs use the cached rules, or a folder or zip named in Setup.` | The deployment has no address yet. Runs use the rules cached on this computer, which the installer placed there, unless you name a copy in Setup |
| `No rules address in use.` followed by a problem | The address in `appsettings.json` has a mistake, such as `http` rather than `https`. Runs carry on as though no address were configured |

Below that the card names the rules cached on this computer, the ones a run falls back to: the file, its rule pack version and the day it was saved, or `No rules are cached in` the folder `yet`. It also shows the tool version. The **On this machine** card names the cached rules folder, the log folder and the trend history file; [Privacy and security](Privacy-and-security) says what each holds.

See [Where rules come from](Where-rules-come-from) for how the address is set.

## Setup

Setup holds everything a run needs.

### Connection

| Field | What to type |
|---|---|
| **Tenant name** | The domain you sign in with, such as `contoso.com` |
| **Client ID** | The **Application (client) ID** of your [app registration](App-registration) |
| **Client secret** | The secret's value. The field is masked |
| **Certificate thumbprint, instead of a secret** | The thumbprint of a certificate in your personal certificate store, if you sign in with one. See [App registration](App-registration#or-use-a-certificate). Fill in this or **Client secret**: the empty one is closed while the other holds something |

### Saved setup

Everything on Setup, the client secret included, is saved when you select **Start** on Run or **Check permissions** on Setup, and filled in the next time you open the interface. What you choose on [Settings](#settings) is saved as soon as you change it. It is saved to `setup.dat` in your own `%LocalAppData%\rflsystems\intuneHC` folder, encrypted with Windows data protection so that only you, signed in to this computer, can read it. Another administrator of the same computer cannot, and the file does not roam with your profile.

**Forget saved setup** deletes the file and empties the page back to how it first opened.

There is one saved setup, the last one used, not one per tenant. When you assess several tenants, the page opens with the last one; type over it for the next.

> **Warning.** The saved client secret is protected by your Windows sign-in. Anything that runs as you on this computer can read it. On a shared or less trusted computer, select **Forget saved setup** when you finish, or use the [command line](Command-line), which saves nothing.

If the saved setup cannot be read, saved or deleted, a **Saved setup** warning on the page says why. It never stops a run. A password reset by an administrator makes an existing saved setup unreadable; the next run or permission check replaces it.

### Scope

Leave the scope fields empty to assess the whole tenant. A filter narrows the devices that are counted, which changes the device counts and the share of the estate each finding affects. It does not narrow the policies, applications or settings that are read.

| Field | Keeps only |
|---|---|
| **Group ID** | Devices that are members of this Entra group, by its object ID. The group's device members count, so a group of users keeps no devices |
| **Operating system** | Devices whose operating system is exactly this, ignoring case, such as `Windows` |
| **Ownership** | Devices with this ownership, `company` or `personal` |
| **Device name contains** | Devices whose name contains this text, ignoring case |
| **Checked in within, days** | Devices that checked in within this many days |
| **Sample, devices** | The first this-many devices, sorted by name, for a quick look |

The two number fields take whole numbers greater than zero, or nothing. Anything else stops **Start** and **Check permissions** before they begin, with, for example, `"Sample, devices" must be a whole number greater than zero, or left empty.` The report's scope page and the summary line name the scope used.

### Reports and rules

| Field | What it does |
|---|---|
| **Report folder** | Where the reports are written. **Browse** picks a folder, which replaces everything in the field, placeholders included |
| **Word template, .dotx or .docx** | Your own template to style the reports. Leave it empty for the built-in one. **Browse** offers Word templates and documents. See [Reading the reports](Reading-the-reports) |
| **Rules zip or folder** | A copy of the rules to use instead of downloading them. Leave it empty to download the published rules. **Browse** picks a zip; type a folder's path, because a folder works too |
| **App list** | A copy of the app list (`AppListVersion.json`) used by the tool or the folder holding it, to use instead of downloading it. Leave it empty to download the published list. **Browse** picks the file. See [Adding your own applications](Adding-your-own-applications) |
| **Windows build list, windows-builds.json or its folder** | A copy of the Windows build list (`windows-builds.json`) or the folder holding it, to use instead of downloading it. Leave it empty to download the published list. **Browse** picks the file. See [The Windows build list](Where-rules-come-from#the-windows-build-list) |

The report folder may name three placeholders, in any case, filled in when the run starts:

| Placeholder | Becomes |
|---|---|
| `{TenantName}` | The tenant name as typed on Setup |
| `{Date}` | Today's date on this computer, in its short regional format |
| `{Time}` | The time now on this computer, in its short regional format |

Characters a folder name cannot hold become `-`, so `C:\Reports\{TenantName} {Date} {Time}` becomes something like `C:\Reports\contoso.com 27-10-2026 14-05`. Any other name in braces stops the run before it starts, with `The report folder names {X}, which is not a placeholder. Use {TenantName}, {Date} or {Time}.`

> **Note.** The report folder starts as `IntuneHC\{TenantName} {Date} {Time}` on your Desktop, so each run makes a new folder, such as `IntuneHC\contoso.com 27-10-2026 14-05`; two runs started in the same minute share one. The reports always have the same file names, so every run into a folder without placeholders, such as one picked with **Browse**, replaces the reports of the run before. To keep each run, add `{TenantName}`, `{Date}` and `{Time}` after the folder, or empty the field, which makes a new folder per run under `Desktop\IntuneHC`, named for the tenant and the run's start in UTC. **Forget saved setup** puts the starting folder back.

A rules zip or folder named here is used exactly as the command line's `--pack` is, an app list exactly as `--app-list` is, and a Windows build list exactly as `--windows-builds` is: nothing is downloaded and nothing is cached. See [Where rules come from](Where-rules-come-from#running-from-a-local-copy).

### Rules to assess

Every rule is assessed unless you choose otherwise. **Rules to assess** shows the choice, **All rules** at first; select it to open a list of the domains, each with its rules beneath it and a tick box beside every one.

- Tick or clear a domain to choose all of its rules or none. A domain with only some of its rules ticked shows a part-filled box.
- **Choose all** ticks everything, which is a full assessment. **Clear** clears everything, so you can tick only the rules you want; with nothing ticked, every rule is assessed.
- A whole domain is kept as that domain, so if a newer download adds a rule to it, the rule is assessed too.

The list is read each time it opens, from the rules zip or folder named above, or, when that is empty, from the rules cached on this computer. Nothing is downloaded to show it, so a run that downloads newer rules may assess a rule the list did not show yet, inside a domain you ticked whole. If no rules are cached yet, the list says so, and every rule is assessed.

The choice is saved with the rest of Setup. A run limited to some rules says so on the report cover and its scope page, has no **Since the last assessment** chapter, and is kept in the trend history marked as limited so that later runs are not compared with it. It works exactly as the command line's [`--rules`](Command-line#assessing-some-of-the-rules).

### Permissions

**Check permissions** probes every permission the tool can use and lists each as `Granted` or `Missing`, beside what it unlocks. The line beside the button says how many are granted, or why the check stopped, with its error code. It saves the setup first, as a run does. It neither downloads the rules nor assesses anything.

When a third or fewer of the permissions are granted, a **Thin report** warning below the button says `So little is granted that the report would be thin. Grant more before running.`, as the command line's check does. The next check clears it.

Every permission is optional: a missing one skips the rules that need it and is listed in the report. See [App registration](App-registration).

If something required is missing, such as the tenant name or a secret, or a field is mistyped, such as a scope number, the line beside the button says what, and nothing is checked.

## Run

**Start** runs the assessment with what is on Setup; **Stop** stops it at any point. A stopped run writes nothing and says `Stopped. Nothing was written.`

While it runs, the page shows:

- the elapsed time, in minutes and seconds, moving on every second while the run goes;
- **Stages**, each stamped with the time it began: `Collecting`, a `Collecting` line for each area of the tenant read, `Evaluating` and `Rendering`, then `Completed` once the reports are written;
- **Warnings**, each warning the run logs, such as a collection area that failed or a PDF that could not be made, wrapped to the page and selectable so it can be copied;
- **Microsoft Graph is throttling this tenant**, while Graph is asking the tool to slow down. The tool waits as Graph asks and carries on, so a long run with this showing is being paced, not stuck. It goes once Graph answers again or the run moves to its next stage; the warnings it logged stay in the list.

When it finishes, the page says `Finished in` the elapsed time, followed by the folder holding the reports, and the results appear on the Results page. A run that cannot continue says why, with an error code below the message and a line naming that code's section of the installed `Error-codes.html`; [Error codes](Error-codes) explains each one.

If Setup is incomplete or a field is mistyped, **Start** does nothing but show what is wrong.

## Results

Results shows the last run made in this window:

- a summary line: how many findings, how many rules were not evaluated, and the rule pack version, with a note when the download failed and the rules came from the cached copy instead;
- an error, when the rules hold a rule this version could not read, naming each one and why. Those rules were not assessed; see [Error codes](Error-codes#messages-without-a-code);
- **Overall score** out of 100 and the maturity level;
- **Domains**, the score of each of the twelve areas assessed, under the name the reports give it, such as `Endpoint security`;
- **Findings**, each with its rule identifier, title, severity and the share of the estate it affects;
- **Reports**, the files written. Select one to open it.

**Open the report** opens the first report written, the executive report; **Open the folder** opens the report folder. A report moved since the run says so rather than failing.

Until a run finishes in this window, Results shows the last run kept in the trend history on this machine instead, whichever tenant it assessed and whether it was made here or from the console. The summary line starts `Last run, from the trend history`, with the tenant and when it ran. The trend history keeps scores and counts only, so the finding titles and the maturity level come from the rules named on Setup, or the cached rules, and a rule those rules do not hold shows its identifier alone. **Reports** stays empty: the reports are in the folder that run wrote them to. To suppress one of these findings, run an assessment here first.

### Suppressing a finding

To accept a finding, for example a deliberate exception your organisation has signed off:

1. Select the finding in the list.
2. Type the reason in **Why this finding is accepted**. A suppression without a reason is not saved.
3. Select **Suppress this finding**.

The page confirms with the file it was recorded in, `%ProgramData%\rflsystems\intuneHC\overrides\<tenant>.json`, and marks the finding `Suppressed`. The suppression lasts a year and applies from the next run: the report already written still carries the finding, and later reports list it, with your reason, in the technical report's suppressed findings. See [Suppressions and overrides](Suppressions-and-overrides) to change the expiry, remove a suppression, or change a rule's thresholds.

## Settings

| Setting | Effect |
|---|---|
| **Appearance** | **Use the system setting**, **Light** or **Dark**. The window changes at once; the title bar buttons follow on the next start. Remembered for you in `interface.json` |
| **Proxy, leave empty for the system settings** | A proxy address, such as `http://proxy.contoso.com:8080`, used for sign-in, Graph, and the downloads of the rules, the app list and the Windows build list. Saved as soon as you change it |
| **Log level** | How much a run or a permission check writes to your log file, from the next one: **Verbose**, **Debug**, **Information**, **Warning** or **Error**. **Information** by default; **Verbose** adds every Graph request, which will be required when requesting support. The warnings on the Run page are the same at every level. Saved as soon as you change it |
| **Also produce a PDF** | On by default. Each Word report is also saved as a PDF |

## What only the command line can do

The interface always uses this computer's culture for numbers and dates, the default date format, and keeps trend history. To change any of these, or to run on a schedule, use the [command line](Command-line).
