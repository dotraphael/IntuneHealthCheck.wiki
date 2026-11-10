# Installing

The tool is delivered as one Windows Installer package, `IntuneHealthCheck.msi`, which carries both programs, documentation and the initial copy of `rules.zip`, `AppListVersion.json` and `windows-builds.json`.

## Requirements

| Requirement | Detail |
|---|---|
| Operating system | Windows 11, x64. The installer refuses an older Windows. This applies to the workstation that runs the tool, not to the devices it assesses: the estate may still hold Windows 10 devices, and the rules report on them |
| Rights to install | A local administrator, because the package installs for every user of the computer |
| Rights to run | A standard user. The tool never needs elevation |
| Network | HTTPS to the addresses below, directly or through your proxy |
| Tenant | An app registration with Microsoft Graph application permissions, which [App registration](App-registration) walks through |

### Network addresses

| Address | Used for |
|---|---|
| `login.microsoftonline.com` | Signing in with your app registration |
| `graph.microsoft.com` | Reading the tenant |
| The rules address, on `github.com` | Anonymous download of the published rules at the start of each run. GitHub answers by redirecting to its own download host, `raw.githubusercontent.com` for the published rules, so a proxy allow list needs it as well. The app list and the Windows build list are downloaded from the same place in the same way |

A workstation that cannot reach GitHub still runs: it uses the rules, the app list and the Windows build list the installer placed on the computer, or a rules copy you name. See [Where rules come from](Where-rules-come-from).

## Installing with the wizard

Run `IntuneHealthCheck.msi` and follow the pages:

1. **Welcome.** There is no licence agreement to accept, because the tool is free.
2. **Destination folder.** The default is `C:\Program Files\RFLSystems\IntuneHC`. Choose another folder with **Change** if you need to.
3. **Shortcuts.** A Start menu shortcut is always added, and the console folder, with `intunehc` and `appmatch`, is added to the system path. Tick or clear **Create a shortcut on the desktop for every user of this computer**; it is ticked by default.
4. **Ready to install.** Select **Install** and approve the elevation prompt.

> **Note.** The installer and both programs are not code-signed, so Windows SmartScreen may warn that the publisher is unknown. Check the file's SHA-256 against the one published with the release before you continue.

## Installing silently

For a software deployment tool or a scripted build, install with `msiexec`:

```powershell
msiexec /i IntuneHealthCheck.msi /qn
```

Two properties change what is installed:

| Property | Effect |
|---|---|
| `INSTALLFOLDER` | The installation folder, instead of `C:\Program Files\RFLSystems\IntuneHC` |
| `DESKTOPSHORTCUT=0` | No desktop shortcut |

```powershell
msiexec /i IntuneHealthCheck.msi /qn INSTALLFOLDER="D:\Tools\IntuneHC" DESKTOPSHORTCUT=0 /l*v install.log
```

## What is installed where

| Location | Holds |
|---|---|
| `<install folder>\console\intunehc.exe` | The command line, added to the system path, so `intunehc` works from any new terminal |
| `<install folder>\console\appmatch.exe` | Shows which app list entry each application in a Discovered apps export is, and whether an app name override matched it. See [Testing names with appmatch](Adding-your-own-applications#testing-names-with-appmatch) |
| `<install folder>\interface\IntuneHealthCheck.exe` | The interface, with the **Intune HealthCheck** shortcut in the Start menu and, if you kept it, on the desktop |
| `<install folder>\docs\` | Documentation, which opens in a browser from the **Intune HealthCheck documentation** shortcut in the Start menu and needs no network, `overrides.template.json` to start a tenant's overrides file from, see [Suppressions and overrides](Suppressions-and-overrides#start-from-the-template), `apps.template.json` to start the app name overrides from, see [Adding your own applications](Adding-your-own-applications#telling-the-tool-which-entry-an-application-is), `naming.template.json` to start the naming convention file from, see [Naming conventions](Suppressions-and-overrides#naming-conventions), and `rule.schema.json`, the rule format an editor checks your own rules against, see [Anatomy of a rule](Writing-rules#anatomy-of-a-rule) |
| `<install folder>\console\appsettings.json` and `<install folder>\interface\appsettings.json` | Each program's deployment settings, the addresses of the rules, the app list and the Windows build list. See [Where rules come from](Where-rules-come-from#configuring-the-rules-address) |
| `%ProgramData%\rflsystems\intuneHC\pack\rules.zip` | The cached rules. The installer places the rules it was built with here, so a first run has rules before it has reached GitHub |
| `%ProgramData%\rflsystems\intuneHC\pack\AppListVersion.json` and `windows-builds.json` | The cached app list and Windows build list, placed by the installer in the same way. See [The app list](Where-rules-come-from#the-app-list) and [The Windows build list](Where-rules-come-from#the-windows-build-list) |
| `%ProgramData%\rflsystems\intuneHC\logs\` | The logs, one file per Windows user, `intunehc-<user>.log` |
| `%ProgramData%\rflsystems\intuneHC\overrides\` | Your suppressions and parameter changes, one file per tenant, `apps.json`, the app name overrides every tenant shares, and the naming convention files, `naming.json` for every tenant or `<tenant>.naming.json` for one. See [Suppressions and overrides](Suppressions-and-overrides), [Adding your own applications](Adding-your-own-applications#telling-the-tool-which-entry-an-application-is) and [Naming conventions](Suppressions-and-overrides#naming-conventions) |
| `%ProgramData%\rflsystems\intuneHC\trends.db` | The trend history, created by the first run. It holds the tenant ID and display name, rule identifiers, counts, scores, timings and versions only |

Two small files are written per user, in `%LocalAppData%\rflsystems\intuneHC`, by the interface only:

| File | Holds |
|---|---|
| `interface.json` | The appearance you chose in Settings |
| `setup.dat` | The last setup you used, the client secret included, encrypted with Windows data protection so only you, signed in on this computer, can read it. See [Using the interface](Using-the-interface#saved-setup) |

## Upgrading

Run the new `IntuneHealthCheck.msi`. It replaces the previous version in place and keeps the folder you chose last time, unless you name another with `INSTALLFOLDER`. The rules the new package carries replace the cached `rules.zip`, and its app list and Windows build list the cached copies of those; the next run that reaches GitHub replaces them in turn with the published ones. Your logs, overrides, trend history and saved setup are kept.

Installing an older version over a newer one is refused.

## Uninstalling

Remove **Intune HealthCheck**, published by RFL Systems Ltd, from **Settings** -> **Apps**, **Control Panel** -> **Programs and Features**, or run:

```powershell
msiexec /x IntuneHealthCheck.msi /qn
```

Uninstalling removes the programs, the documentation, the shortcuts, the entry on the system path, the cached `rules.zip` and the cached app list and Windows build list. It deliberately leaves your own records behind:

- `%ProgramData%\rflsystems\intuneHC\logs`, `overrides` and `trends.db`
- each user's `%LocalAppData%\rflsystems\intuneHC\interface.json` and `setup.dat`
- the reports, wherever you saved them

To remove those too, delete the folders by hand once the tool is uninstalled:

```powershell
Remove-Item -Recurse -Force "$env:ProgramData\rflsystems\intuneHC"
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\rflsystems\intuneHC"
```

> **Tip.** To remove a saved setup without uninstalling, select **Forget saved setup** on the interface's Setup page. Each user who used the interface has their own `setup.dat`.
