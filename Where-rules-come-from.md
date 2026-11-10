# Where rules come from

The checks the tool makes are not compiled into it. They are a rule pack: one JSON file per rule, with the reference data and scoring weights beside them, published as a zip on a public GitHub repository. Rules can therefore improve without a new version of the tool, and anyone can read exactly what is checked. The [Rule catalogue](Rule-catalogue) lists them.

## The order the tool tries

Each run takes its rules from exactly one place, the first of these that applies:

| Order | Source | When | What the run says |
|---|---|---|---|
| 1 | A folder or zip you name, with `--pack` or in **Rules zip or folder** on Setup | Whenever you name one | The log says `Rules from` the path |
| 2 | The zip at the configured rules address, downloaded now | When you name no copy and an address is configured | The log says `Downloading the rules from` the address, and the summary names the pack version |
| 3 | The cached zip on this computer | When the download fails or does not read as a rule pack, or no address is configured | A warning, and `cached copy from <date>, because <reason>` beside the pack version in the run summary, and on the report cover when the download failed |

Nothing else is ever a source of rules.

When nothing works, the run stops before it reads the tenant:

- with [HC-PACK-008](Error-codes#hc-pack-008) when no address is configured and nothing is cached;
- with [HC-PACK-006](Error-codes#hc-pack-006) when the download failed and nothing usable is cached;
- with [HC-PACK-001](Error-codes#hc-pack-001) when the copy you named cannot be read as a rule pack.

Each message says to name a folder or zip, which is always a way on.
<img width="720" height="574" alt="rules" src="https://github.com/user-attachments/assets/716a2118-0d51-438d-8bee-6292e871f072" />

## The cached copy

The cache is one file, `%ProgramData%\rflsystems\intuneHC\pack\rules.zip`, shared by every user of the computer.

- **The installer seeds it.** The package carries the rules it was built with and places them there, so the very first run has rules before it has reached GitHub. That run says it used a cached copy.
- **A good download replaces it.** A downloaded zip replaces the cache only after it has been read in full as a rule pack. It is written to a temporary file and moved into place, so a run reading the cache never sees half a file.
- **A bad download leaves it alone.** A download that fails, or arrives but does not read as a pack, is reported and the cache is used instead.
- **An upgrade resets it.** Installing a new version puts that version's rules back; the next run that reaches GitHub replaces them with the published ones.
- **It holds rules and nothing else.** No tenant data is ever cached.

## Configuring the rules address

The address is a setting of the deployment, not something typed for each run. It lives in `appsettings.json`, and the installer sets it to the published rules:

```json
{
  "rulesUrl": "https://github.com/dotraphael/IntuneHealthCheck/raw/main/rules.zip"
}
```

The tool looks for the file in two places and reads only the first one it finds:

1. `%ProgramData%\rflsystems\intuneHC\appsettings.json`, the computer's own copy. Create it to point a deployment elsewhere without touching the installation folder.
2. `appsettings.json` beside the program: `<install folder>\console\appsettings.json` for the command line, `<install folder>\interface\appsettings.json` for the interface. The installer lays these down, and an upgrade replaces them.

Because the copy in `%ProgramData%` serves both programs and survives upgrades, it is the one to edit.

| Value | Effect |
|---|---|
| Empty, or no `rulesUrl` at all | No address is configured yet. Runs use the cached rules, or the copy you name. This is not an error |
| An absolute `https` address | Runs download from it |
| Anything else, such as an `http` address or a file with a typing mistake | Reported on the interface's Home page and at the top of each command line run, and treated as no address. The tool still starts |

The interface's Home page shows the address in use and the file it came from.

### Overriding the address for one run

`--rules-url <https address>`, or the `INTUNEHC_RULES_URL` environment variable, replaces the configured address for a single command line run.

```powershell
intunehc run --tenant contoso.com --client-id <client ID> --rules-url "https://github.com/<owner>/<repo>/archive/refs/heads/<branch>.zip"
```

An address that is not `https` is refused before the run starts. The rules are trusted on the strength of the connection, so plain `http` is never accepted.

### Which addresses work

Any of these GitHub zips:

- **A file in a repository**, such as `https://github.com/<owner>/<repo>/raw/main/rules.zip`, which is the form the installer sets. The address your browser shows for the file has `blob` where this has `raw`; the tool accepts that too and downloads the file rather than the page.
- **A release file**, such as `https://github.com/<owner>/<repo>/releases/latest/download/rulepack.zip`. The `latest` form follows each new release as long as the file keeps the same name.
- **The archive of a branch**, such as `https://github.com/<owner>/<repo>/archive/refs/heads/main.zip`. The pack may sit in a folder inside the archive; the tool uses the shallowest folder holding a `Rules` folder with a rule in it.

## Running from a local copy

Name a copy of the rules and the tool reads it instead of downloading anything:

- on the command line, `--pack <path>`;
- in the interface, **Rules zip or folder** on Setup, whose **Browse** button picks a zip. Type a folder's path, because a folder works too.

The path may be a rule pack folder, its `Rules` folder, or a zip of either. Nothing is downloaded and nothing is cached while a copy is named, and the cache is left exactly as it was.

This is how to run:

- on a network that cannot reach GitHub: copy the published zip across, or copy `%ProgramData%\rflsystems\intuneHC\pack\rules.zip` from a computer that can;
- with rules you have changed: see [Writing rules](Writing-rules);
- against a pack version you choose, rather than the latest.

A folder with no `manifest.json` reads as version `0.0.0-unversioned`, and the log says so.

## The app list

APP-007 compares the applications Intune found on your Windows devices, and APP-021 the application packages you hold in Intune, with the latest release of each. Those latest releases are the app list, `AppListVersion.json`, our database of applications and their latest releases, each with its application identifier, published beside the rules.

- A run downloads it only when APP-007 or APP-021 is assessed, from `appListUrl` in `appsettings.json`, set the same way as `rulesUrl`:

  ```json
  {
    "rulesUrl": "https://github.com/dotraphael/IntuneHealthCheck/raw/main/rules.zip",
    "appListUrl": "https://github.com/dotraphael/IntuneHealthCheck/raw/main/AppListVersion.json"
  }
  ```

- A copy that downloaded cleanly is kept in the same folder as the cached rules, and the installer places the first one there, so a run with no internet uses the last copy and says so in the log.
- With no copy at all, APP-007 and APP-021 are not assessed, and the run summary and the report's coverage page say they needed `AppList`.
- To use a copy of your own instead, such as one you edited, name the file or its folder with `--app-list <path>`, or in **App list** on Setup. Nothing is downloaded or cached then, and if that file cannot be read neither is assessed rather than using another list. [Adding your own applications](Adding-your-own-applications) shows how to add your organisation's applications to a copy, keep it current and share it through `appListUrl`.
- `--pack` and the Setup page's rules field do not change where the app list comes from.

An application or a package is compared when the name Intune reports is a name in the app list, ignoring case. Where it is not, it tries to normalise the name by removing additional words, like `Update for`, anything in brackets, the version and the architecture. So an entry named `Contoso Payroll` matches `Contoso Payroll 4.2 (x64)` and `Update for Contoso Payroll 4.3.0 (MSI-x64)`. Before either, an app name override you write can say which entry an application is; see [Adding your own applications](Adding-your-own-applications#telling-the-tool-which-entry-an-application-is). When the publisher Intune reports is also the vendor of an entry with that name, that entry is used, otherwise the one entry with that name, so two applications of the same name from different publishers are each compared with their own. See APP-007 and APP-021 in the [Rule catalogue](Rule-catalogue) for what they cannot see.

## The Windows build list

CMP-004, DEV-006, UPD-011 and UPD-013 judge Windows builds: whether the builds your devices run, a compliance policy requires or a feature update policy targets are still in service, and how far devices are behind. They read the Windows build list, `windows-builds.json`, each Windows build with its name, when it was released and when it leaves service, published beside the rules. It is handled exactly as the app list is.

- A run downloads it only when one of those four rules is assessed, from `windowsBuildsUrl` in `appsettings.json`, set the same way as `rulesUrl`:

  ```json
  {
    "rulesUrl": "https://github.com/dotraphael/IntuneHealthCheck/raw/main/rules.zip",
    "appListUrl": "https://github.com/dotraphael/IntuneHealthCheck/raw/main/AppListVersion.json",
    "windowsBuildsUrl": "https://github.com/dotraphael/IntuneHealthCheck/raw/main/windows-builds.json"
  }
  ```

  An address with `blob` where this has `raw` is read as the `raw` one, as for the rules. An address that is not `https` is reported and ignored, and the cached copy is used.
- A copy that downloaded and read cleanly replaces the cached one, `%ProgramData%\rflsystems\intuneHC\pack\windows-builds.json`, in the same folder as the cached rules, and the installer places the first one there. A download that fails, or arrives but is not the list, leaves the cached copy alone and the run uses it; the log says `Using the Windows build list cached on <date>, because <reason>.`
- With no copy at all, the four rules are not assessed, and the run summary and the report's coverage page say they needed `WindowsBuilds`. The log says `The Windows build list is unavailable, so the rules that judge Windows builds are not evaluated:` and the reason.
- To use a copy of your own instead, name the file or its folder with `--windows-builds <path>`, or in **Windows build list, windows-builds.json or its folder** on Setup. Nothing is downloaded or cached then, and if that file cannot be read the four rules are not assessed rather than using another list.
- `--pack` and the Setup page's rules field do not change where the Windows build list comes from.

The file is a JSON array, one row per build:

```json
[
  { "build": "26200", "name": "Windows 11 25H2", "released": "2025-09-30", "endOfService": "2028-10-10" }
]
```

| Field | Required | Holds |
|---|---|---|
| `build` | Yes | The five-digit build number, such as `26200` |
| `name` | Yes | The release's name, such as `Windows 11 25H2` |
| `released` | No | The date the release was published, such as `2025-09-30` |
| `endOfService` | No | The date it leaves service, such as `2028-10-10` |

A file with no rows, or with a row that breaks these rules, is refused whole rather than read in part.

## Locked-down networks and proxies

The download is one anonymous HTTPS GET per run, with the user agent `intunehc/<version>`, through the same proxy as Graph: the one you name with `--proxy` or in Settings, otherwise the `HTTPS_PROXY` or `ALL_PROXY` environment variable, otherwise the system proxy settings. GitHub answers by redirecting to its own download host, `raw.githubusercontent.com` for a file in a repository, `codeload.github.com` for a branch archive or a `githubusercontent.com` host for a release file, so an allow list needs those as well as `github.com`. The request carries nothing about your tenant or your run. The app list and the Windows build list, when a run needs them, are each one more request of the same kind to the same host.

A proxy that inspects TLS can read and alter the zip in transit. A rule cannot reach files, the network or anything outside the facts it is given, so an altered rule can misreport but cannot do anything else. [Privacy and security](Privacy-and-security) has the detail.

## Limits on what is read

The tool reads the zip in memory and never extracts it to disk. It refuses:

| Limit | Value |
|---|---|
| Time to download | 60 seconds |
| Size of the download | 50 MB |
| Entries in the zip | 5,000 |
| Data read out of the zip | 100 MB |
| Rule packs in one zip | One. Two candidates at the same depth are refused rather than one chosen |

Within the zip it reads `manifest.json`, `scoring.json`, every JSON file directly under `Rules/` and every JSON file directly under `reference/`. A file under `Rules/` with no `id` is not a rule and is passed over.

## Pack version and validity

A pack's `manifest.json` carries its version, which every report and the trend history record, and may carry conditions the whole pack must meet:

| Field | Effect |
|---|---|
| `minTool` | The oldest tool version that can read the pack. An older tool stops with [HC-PACK-003](Error-codes#hc-pack-003); install the current version |
| `notBefore`, `expires` | The dates between which the pack may be used. Outside them the run stops with [HC-PACK-002](Error-codes#hc-pack-002) |

A single rule the tool cannot read, because it needs a newer tool or a fact this version does not collect, or because its logic does not compile, is skipped and listed on the report's coverage page. It never stops the run.
