# Adding your own applications

APP-007 compares the applications Intune has found on your Windows devices, and APP-021 the application packages you hold in Intune, with the latest release of each, taken from the app list described in [Where rules come from](Where-rules-come-from#the-app-list). The published list is our database of widely distributed applications, so it knows nothing of the applications your organisation builds or buys for itself: a payroll client, a line-of-business tool, an agent a supplier installs. Neither rule compares those until you add them.

You add them to a copy of the list and tell the tool to use that copy. The list is a file on your computer or on a server you run, and nothing about it is sent anywhere.

## What an entry looks like

The app list is one JSON file, `AppListVersion.json`, saved as UTF-8:

```json
{
  "generated": "2026-10-28T09:00:00Z",
  "apps": [
    { "name": "Contoso Payroll", "vendor": "Contoso Ltd", "ApplicationID": "Contoso.Payroll", "version": "4.3.0" },
    { "name": "Contoso Field Survey", "vendor": "Contoso Ltd", "ApplicationID": "Contoso.FieldSurvey", "version": "2.11" }
  ]
}
```

| Field | Required | What to put in it |
|---|---|---|
| `generated` | Yes | A date and time in UTC, such as `2026-10-28T09:00:00Z`. The log reports it, so set it to when the list was last brought up to date |
| `apps` | Yes | One entry for each application, in any order |
| `name` | Yes | The application's name as Intune reports it, without its version, in upper or lower case. See [Finding the name Intune reports](#finding-the-name-intune-reports) |
| `vendor` | No | The publisher Intune reports for it. It matters only when another entry has the same name, but filling it in does no harm |
| `ApplicationID` | Yes | The application identifier. For an application the published list carries, the identifier it has there. For one of your own, any identifier you choose, such as `Contoso.Payroll`. It appears in the report's **Application ID** column, so pick something your engineers will recognise |
| `version` | Yes | The latest release you deploy, as numbers separated by dots, such as `4.3.0`. Every part is compared as a number, and a part one version leaves out counts as zero, so `4.3` and `4.3.0.0` are the same release and neither is reported as behind the other. A version with anything else in it, such as `4.3b`, is never compared, so the application is never reported |

The tool reads the whole file or none of it. An entry without a name, an `ApplicationID` or a version, or a file that is not valid JSON, is refused, and the log gives the reason; an entry is named by its position in `apps`, counting from 0.

## Finding the name Intune reports

Copy the name rather than typing it:

1. In the Intune admin centre, open **Apps** > **Monitor** > **Discovered apps**.
2. Find the application. Its **Application name** goes in `name` and its **Application publisher** in `vendor`.
3. **Export** saves the whole list as a CSV file, which is easier to copy from.

For a package you deploy, the name is the one under **Apps** > **Windows**.

Intune refreshes each device's discovered apps about once every seven days, so a release you have just deployed takes up to a week to appear.

The tool tries the whole name Intune reports first, and where your list has no entry of that name, it tries to normalise the name by removing version and architecture. So an entry named `Contoso Payroll` matches `Contoso Payroll 4.2 (x64)` and `Update for Contoso Payroll 4.3.0 (MSI-x64)`. Words that are part of the name, such as an edition, stay in it. Where a name does not reduce to one in the list, [tell the tool which entry it is](#telling-the-tool-which-entry-an-application-is).

## Using your list

| Where your list lives | How the tool finds it | Suits |
|---|---|---|
| A file on the computer that runs the assessment, or on a share it can read | `--app-list <file or folder>` on the [command line](Command-line#rules), or **App list** on the [interface's](Using-the-interface) Setup page | One person, or one workstation |
| An HTTPS address on a web server you run | `appListUrl` in `%ProgramData%\rflsystems\intuneHC\appsettings.json` | Every computer in your organisation that runs the tool |

With `--app-list` or the Setup field, the file is read as it stands: nothing is downloaded and the cached copy is left alone. If the file cannot be read, APP-007 and APP-021 are not assessed and the log says why. The tool never quietly uses the published list instead, because that is not the list you asked for.

With your own `appListUrl`, each run that assesses APP-007 or APP-021 downloads your list and caches it exactly as it does the published one, so a run that cannot reach your server uses the last copy it read. The address must be `https`, must answer without anyone signing in, and must return less than 16 MB. The `%ProgramData%` copy of `appsettings.json` replaces the one beside the program rather than adding to it, so keep `rulesUrl` in it as well; see [Configuring the rules address](Where-rules-come-from#configuring-the-rules-address).

Do not edit the cached copy, `%ProgramData%\rflsystems\intuneHC\pack\AppListVersion.json`. The next run that downloads a list replaces it.

## Keeping your list current

The published list changes often. A copy you took last month still gives last month's versions as the latest, so APP-007 and APP-021 miss every application that has had a release since. A list holding only your own applications is valid too, but then nothing else is compared.

To have both, keep your own entries in a small file of their own, in the same format as the app list, and merge them into a fresh copy of the published list before each assessment, or on a schedule that rewrites the file your `--app-list` or `appListUrl` points at. The published list is rebuilt each time, so it never carries your entries; they always come from your own file.

This script does the merge, in Windows PowerShell 5.1 or PowerShell 7. Save it as `Merge-AppList.ps1`:

```powershell
# Adds your own applications to the published app list. Run it before an assessment, or on a
# schedule, so the published versions stay current.
param(
    # The published list: its address, or a copy on disk.
    [string] $Published = 'https://github.com/dotraphael/IntuneHealthCheck/raw/main/AppListVersion.json',
    # Your own entries, in the same format as the app list.
    [string] $Own = 'C:\AppList\OwnApplications.json',
    # The merged list, the file to name with --app-list.
    [string] $Out = 'C:\AppList\AppListVersion.json'
)

$ErrorActionPreference = 'Stop'
$utf8 = New-Object System.Text.UTF8Encoding $false

function Read-AppList([string] $Path) {
    [System.IO.File]::ReadAllText($Path, $utf8) | ConvertFrom-Json
}

if ($Published -like 'https://*') {
    $download = [System.IO.Path]::GetTempFileName()
    Invoke-WebRequest -Uri $Published -OutFile $download -UseBasicParsing
    $list = Read-AppList $download
    Remove-Item $download
}
else {
    $list = Read-AppList $Published
}

$yours = @((Read-AppList $Own).apps)

# Your entry replaces any published entry of the same name, whatever its vendor.
$names = @{}
foreach ($app in $yours) { $names[$app.name.Trim().ToLowerInvariant()] = $true }
$kept = @($list.apps | Where-Object { -not $names.ContainsKey($_.name.Trim().ToLowerInvariant()) })

# PowerShell 7 reads the date as a date; write it back the way the tool wrote it.
$generated = $list.generated
if ($generated -is [datetime]) { $generated = $generated.ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ') }

$merged = [ordered]@{ generated = $generated; apps = $kept + $yours }
[System.IO.File]::WriteAllText($Out, ($merged | ConvertTo-Json -Depth 4), $utf8)

"$Out holds $($merged.apps.Count) applications: $($kept.Count) published and $($yours.Count) of your own."
```

Then, for example:

```powershell
.\Merge-AppList.ps1 -Own 'C:\AppList\OwnApplications.json' -Out 'C:\AppList\AppListVersion.json'
intunehc run --tenant contoso.com --client-id <client ID> --app-list 'C:\AppList\AppListVersion.json'
```

The merged list keeps the published list's `generated` date, because that is the date its versions were read. On a computer that cannot reach GitHub, give `-Published` a copy of the published list taken on one that can.

## Changing a published entry

Sometimes an entry the published list already has needs to say something else:

- **A release channel you chose on purpose.** The latest version is the newest release the published list holds, which can be newer than an extended support release you run deliberately. Set `version` to the latest release of your channel, and APP-007 and APP-021 stop reporting the channel as out of date.
- **A name Intune reports differently.** Set `name` to the one Intune reports, without its version, such as `Mozilla Firefox` where the published list says `Mozilla Firefox (en-US)`: that entry then matches `Mozilla Firefox (x64 en-GB)` on a device and a package called `Mozilla Firefox 140.0 (MSI-x64)`. Or leave the entry as it is and [tell the tool which entry the name is](#telling-the-tool-which-entry-an-application-is).

Put the changed entry in your own file and merge it as above: your entry replaces the published entry of the same name. Editing a copy of the list directly also works, but the next fresh copy undoes it.

When several entries share a name, the tool uses the one whose vendor is the publisher Intune reports, and when none or more than one has it, the application is not compared. So keep one entry for each name and vendor, and fill in `vendor` on any entry whose name another entry also has.

## Telling the tool which entry an application is

When a name Intune reports does not reduce to a name in the list, you can say which entry it is in the app name overrides file instead of renaming entries. `Mozilla Firefox 140.0.1 (x64 en-GB)` is the case in point: its product is `Mozilla Firefox`, which the published list holds only as `Mozilla Firefox (en-US)` and one entry for each other language. One file serves every tenant you assess from this computer, beside the tenants' own [overrides files](Suppressions-and-overrides):

```text
%ProgramData%\rflsystems\intuneHC\overrides\apps.json
```

```json
{
  "apps": [
    { "name": "Mozilla Firefox {version} ({arch} {any-5})", "target": "Mozilla.Firefox" },
    { "name": "Mozilla Firefox ({arch} {any-5})", "target": "Mozilla.Firefox" },
    { "name": "Contoso Payroll Client{any}", "target": "Contoso Payroll" }
  ]
}
```

| Member | What to put in it |
|---|---|
| `name` | The name Intune reports, with placeholders for the parts that change. It must match the whole name, in upper or lower case |
| `target` | The entry it is: its `ApplicationID`, such as `Mozilla.Firefox`, or its `name` in the app list. Where two entries share that name, the publisher Intune reports chooses between them, as described in [Changing a published entry](#changing-a-published-entry) |

| Placeholder | Matches |
|---|---|
| `{version}` | Numbers separated by dots, such as `140`, `140.0` or `8.12.42` |
| `{arch}` | `x64`, `x86`, `arm64`, `64-bit` or `32-bit` |
| `{any}` | Any text, or none |
| `{any-5}` | One to five characters of any text, such as a language: `en-GB` or `de`. Any number from 1 to 1000 works |

Everything else in `name` is matched as written, brackets and dots included, so `Mozilla Firefox (x64 en-GB)`, which carries no version, needs a pattern of its own, as in the example. The overrides are tried first, in the order the file gives them, and the first whose `name` matches decides the entry, even when the app list does not hold its `target`. Where none matches, the tool reads the name as it otherwise would: the whole name, then the name without its version and packaging.

A few things keep the file working:

- **Text besides placeholders.** A `name` made only of placeholders would match every application, so the entry is ignored.
- **Known placeholders.** An entry with a misspelt placeholder, such as `{versoin}`, or a brace without its pair, is ignored. Every other entry still applies, and the log names the ignored one by its position in `apps`, counting from 0: `Entry 2 of the app name overrides was ignored: {versoin} is not a placeholder.`
- **A target the list holds.** An entry whose `target` names nothing in the app list still decides for the applications it matches, so they are not compared, and the log says `Entry 1 of the app name overrides targets nothing the app list holds, so the applications it matches are not compared.` Check for it whenever the published list drops an application.
- **Valid JSON.** A file that is not valid JSON is ignored as a whole, with a warning that says so.

To start the file, copy `apps.template.json` from the documentation folder, `<install folder>\docs\apps.template.json`, to `%ProgramData%\rflsystems\intuneHC\overrides\apps.json`. It holds the two Firefox entries above, which suit every tenant; add your own after them.

The file is yours: the tool only reads it, at the start of each run, and the log says how many entries it read, `Read 3 app name overrides.` It holds application names and nothing else, and the log never repeats them. Test the file with [appmatch](#testing-names-with-appmatch) before a run.

## Testing names with appmatch

`appmatch`, installed beside `intunehc`, shows which entry of the app list each application Intune found is, and whether an app name override matched it, without running an assessment. It matches exactly as APP-007 and APP-021 do, reaches no network and writes only the file you name.

1. In the Intune admin centre, open **Apps** > **Monitor** > **Discovered apps** and select **Export**.
2. Run `appmatch` on the file it saves:

   ```powershell
   appmatch --apps 'C:\Exports\DiscoveredApps.csv' --out 'C:\Exports\matches.json'
   ```

| Parameter | Required | What it does |
|---|---|---|
| `--apps <csv>` | Yes | The Discovered apps export. Only Windows rows are read, and each application once for each publisher, however many versions the export lists |
| `--out <json>` | Yes | The file to write |
| `--in <apps.json>` | No | The app name overrides to test, such as a copy you are still editing. Without it, `%ProgramData%\rflsystems\intuneHC\overrides\apps.json`, or no overrides when that file does not exist |
| `--app-list <file or folder>` | No | The app list, as with `intunehc --app-list`. Without it, the copy the last run cached, which the installer also places |

Every application is written, matched or not:

```json
{
  "apps": [
    { "intuneName": "Mozilla Firefox 140.0.1 (x64 en-GB)", "publisher": "Mozilla", "normalisedName": "Mozilla Firefox", "target": "Mozilla.Firefox", "override": "Y", "inAppList": "Y" },
    { "intuneName": "Update for 7-Zip 24.09 (MSI-x64)", "publisher": "Igor Pavlov", "normalisedName": "7-Zip", "target": "7zip.7zip", "override": "N", "inAppList": "Y" },
    { "intuneName": "Contoso Payroll 4.2", "publisher": "Contoso", "normalisedName": "Contoso Payroll", "target": "Contoso.Payrol", "override": "Y", "inAppList": "N" },
    { "intuneName": "Fabrikam Viewer 2.0", "publisher": "Fabrikam", "normalisedName": "Fabrikam Viewer", "target": "", "override": "N", "inAppList": "N" }
  ]
}
```

| Member | Means |
|---|---|
| `intuneName`, `publisher` | The application as Intune reports it |
| `normalisedName` | The name without additional words, like `Update for`, anything in brackets, the version and the architecture taken off |
| `target` | Where an override matched, its `target` as you wrote it; otherwise the `ApplicationID` of the entry the name matched. Empty where nothing matched, which means APP-007 and APP-021 do not compare the application |
| `override` | `Y` where an app name override matched the name, and so decided the entry, `N` where none did |
| `inAppList` | `Y` where the app list holds the entry, so APP-007 and APP-021 compare the application. `N` where it does not: nothing matched, or an override matched and the list does not hold its `target`, as for the mistyped `Contoso.Payrol`, or holds several entries by that name that the publisher does not tell apart |

The screen says how many applications matched by an override, by name and not at all, and how many were found in the app list, and names each override whose target the app list does not hold. The applications with `inAppList` `N` are the ones to work through: add an entry of your own for them, point an override at the entry the published list already has, or correct the `target` of the override that matched them.

## Checking it worked

The [log](Troubleshooting#read-the-log) of a run that assessed APP-007 or APP-021 says which list it used:

- `App list from C:\AppList\AppListVersion.json when a rule needs it.` near the start, when you named a file;
- `App list of 15804 applications generated 2026-10-28, local file C:\AppList\AppListVersion.json.` once the list is read, or `downloaded from` and your address when it came from your own `appListUrl`;
- `The app list is unavailable, so the rules that compare versions with it are not evaluated:` and the reason, when it could not be read. The report's coverage page then lists APP-007 and APP-021 as not evaluated.

APP-007 and APP-021 list only versions that are behind, so one of your applications appears in the technical findings report only when some device runs, or some package in Intune holds, an older release than your entry gives, with your identifier in the **Application ID** column.
