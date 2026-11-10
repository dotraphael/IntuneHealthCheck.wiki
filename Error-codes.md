# Error codes

When a run or a permission check cannot go on, the tool stops with a stable error code. The console prints the message and then `Error code HC-...`; the interface shows the message on the Run page with the code beneath it, or beside the permission summary on the Setup page. The code is the same in the log, so you can search for it there.

| Code | Short meaning |
|---|---|
| [HC-PACK-001](#hc-pack-001) | The rules could not be read as a rule pack |
| [HC-PACK-002](#hc-pack-002) | The rule pack is outside its validity window |
| [HC-PACK-003](#hc-pack-003) | The rule pack needs a newer version of the tool |
| [HC-PACK-006](#hc-pack-006) | The download failed and no rules are cached |
| [HC-PACK-008](#hc-pack-008) | No rules address is configured and no rules are cached |
| [HC-PACK-009](#hc-pack-009) | None of the rules chosen for the run is in the rules |
| [HC-COL-002](#hc-col-002) | The tenant would not issue a token |
| [HC-COL-003](#hc-col-003) | Microsoft Graph could not be reached after sign-in |
| [HC-REP-001](#hc-rep-001) | The reports could not be written |

## HC-PACK-001

**Meaning.** The rules the run was given could not be read as a rule pack. This is the code for a folder or zip named with `--pack`, or in the interface's "Rules zip or folder" field, that is missing or malformed, and for a pack whose manifest cannot be parsed.

**Typical messages.**

```text
There is no rule pack folder or zip at C:\Rules\mine.
The rules at C:\Rules\mine.zip could not be read: zip C:\Rules\mine.zip is not a readable zip: ...
The folder C:\Rules\mine\Rules holds no rule files.
The local zip C:\Rules\mine.zip is not a readable rule pack: ...
```

The detail after the colon names the cause: not a zip, no `Rules` folder with a rule file in it, two packs at the same depth in one zip, a rule file that is not valid JSON, or a `manifest.json` that cannot be parsed.

**What to do.**

1. Check the path. `--pack` takes the pack folder, its `Rules` folder, or a zip of either.
2. Open the file the message names and check that it is valid JSON. A single stray comma in one rule file is enough.
3. A zip must hold exactly one pack. Keep test fixtures or a second copy of the rules deeper in the zip than the pack itself.
4. If you edited the rules by hand, see [Writing rules](Writing-rules#when-a-rule-is-wrong).

## HC-PACK-002

**Meaning.** The pack's `manifest.json` carries a `notBefore` date that has not arrived yet, or an `expires` date that has passed.

**Typical messages.**

```text
Pack 2026.10.25 is not valid before 2026-11-01 00:00:00Z.
Pack 2026.10.25 expired on 2026-12-31 00:00:00Z.
```

**What to do.** Run against a current pack. If the computer's clock is wrong, correct it. If you maintain your own pack, change or remove the dates in its manifest; see [Writing rules](Writing-rules#version-the-pack).

## HC-PACK-003

**Meaning.** The pack's `minTool` is newer than this tool. The pack uses facts or features this version cannot read, so the run stops rather than skipping most of the rules one by one.

**Typical message.**

```text
Pack 2026.12.01 needs tool 1.2.0 or later; this is 1.0.0.
```

**What to do.** Install the newer release of Intune HealthCheck. Until you can, run with an older pack named with `--pack`. See [Installing](Installing).

## HC-PACK-006

**Meaning.** A rules address is configured, the download from it failed or did not read as a pack, and nothing usable is cached on this computer.

**Typical messages.**

```text
The rules could not be downloaded from https://github.com/<owner>/<repo>/releases/latest/download/rulepack.zip: the server answered 404 Not Found. No earlier copy is cached; name a local folder or zip with --pack.
```

`{failure}` in the middle may also be `the file is larger than a rule pack.` or a network error. When a cached copy exists but is damaged, the message ends with `The cached copy is not readable either: ...`.

**What to do.**

1. Check that this computer can reach `github.com` and GitHub's download host through its proxy. See [Troubleshooting](Troubleshooting#proxies-and-tls-inspection).
2. Check the address. It must be absolute `https`, and a release asset address needs the asset name to stay the same from release to release.
3. To carry on now, download the rules zip on another computer and run with `--pack <zip>`, or choose the zip in the interface's Setup page.

## HC-PACK-008

**Meaning.** No rules address is configured, and nothing is cached.

**Typical message.**

```text
No rules location is configured. Set rulesUrl in appsettings.json, pass --rules-url, or name a folder or zip with --pack.
```

**What to do.** The installer places a copy of the rules in the cache, so this normally means the cache file was deleted or the tool runs from a copy that was never installed. Either repair the installation, set `rulesUrl`, pass `--rules-url`, or name a folder or zip with `--pack`. See [Where rules come from](Where-rules-come-from).

## HC-PACK-009

**Meaning.** The run was limited to chosen rules, with **Rules to assess** on Setup or `--rules`, and the rules hold none of them. Assessing nothing would score a perfect 100, so the run stops before it reads the tenant.

**Typical message.**

```text
None of the rules chosen for this run, XYZ-*, is in rule pack 2026.10.27.
```

**What to do.** Check the identifiers against the [Rule catalogue](Rule-catalogue): a domain's wildcard is its three letters and `-*`, such as `SEC-*`. In the interface, open **Rules to assess**, which lists the rules you have, and tick the ones you want, or **Choose all**. If you named your own copy of the rules, it may be an older one that does not hold the rule yet.

## HC-COL-002

**Meaning.** Microsoft Entra ID refused to issue a token for the app registration. Nothing about the tenant is known, so the run stops. `check-permissions` stops with the same code rather than reporting every permission as missing, and adds:

```text
  Nothing about the tenant's permissions is known, because no token was issued.
```

**Typical messages.** The tool translates the identity platform's own code into a sentence:

| Identity platform code | Message |
|---|---|
| AADSTS7000215 | The client secret is wrong. Check it, and that it has not expired. |
| AADSTS7000222 | The client secret has expired. Create a new one on the app registration. |
| AADSTS700016 | The client ID is not an application in this tenant. |
| AADSTS900023, AADSTS90002 | The tenant name was not found. |
| AADSTS50034 | The application was not found in this tenant. |
| AADSTS7000112 | The application is disabled in this tenant. |
| AADSTS700027 | The app registration does not hold this certificate, or it has expired there. Upload the certificate's public key under Certificates & secrets. |
| Anything else | The tenant would not issue a token (AADSTS...). |

**What to do.**

1. Check the tenant name. It is the domain the tenant signs in with, such as `contoso.com` or `contoso.onmicrosoft.com`.
2. Check the client ID is the **Application (client) ID** of the app registration, not its object ID.
3. Check the secret is the secret's **Value**, not its secret ID, and that it has not expired.
4. Signing in with a certificate, check it is in your own personal certificate store with its private key and has not expired; the message says which. See [Certificate sign-in fails](Troubleshooting#certificate-sign-in-fails).
5. For any other AADSTS code, look it up in Microsoft's sign-in error reference; the full text the identity platform returned is in the log at `--loglevel debug`.

See [App registration](App-registration).

## HC-COL-003

**Meaning.** Sign-in worked, so the tenant, the client ID and the credential are right, but Microsoft Graph never answered, even after the tool's retries. Nothing could be read, so the run stops rather than writing a report of a tenant in which nothing exists. `check-permissions` stops with the same code rather than reporting every permission as granted.

```text
Microsoft Graph could not be reached after sign-in: No such host is known. Check the proxy, and that graph.microsoft.com is reachable from this machine.
```

**What to do.**

1. Check that this computer can reach `https://graph.microsoft.com`. Sign-in uses `login.microsoftonline.com`, so a firewall or proxy can allow one and block the other.
2. If you use a proxy, check `--proxy` or `INTUNEHC_PROXY`, and that the proxy allows `graph.microsoft.com`. See [Troubleshooting](Troubleshooting).
3. Run again. A Graph outage clears on its own; the full error is in the log.

## HC-REP-001

**Meaning.** The tenant was read and assessed, but the Word reports could not be written. Nothing about the tenant is wrong; the problem is on this computer. The run stops without recording the run in the trend history, because it produced no report.

**Typical messages.** The tool adds the reason Windows or the Word file format gave:

```text
The reports could not be written: The process cannot access the file 'C:\Reports\Executive report.docx' because it is being used by another process.
The reports could not be written: Access to the path 'C:\Reports' is denied.
```

**What to do.**

1. Close the report in Word if it is open from an earlier run to the same folder, and run again.
2. Check that your account can create files in the report folder, or choose another one with `--output` or on the Setup page.
3. If you named a Word template, check that it opens in Word and is a `.dotx` or `.docx`, or run once without it to confirm. See [Reading the reports](Reading-the-reports#using-your-own-word-template).

A PDF that cannot be produced is not this error: it is a warning, and the Word files are still written. See [Messages without a code](#messages-without-a-code).

## Messages without a code

Some problems are reported as warnings, or as errors that do not stop it, and the run carries on.

| Message | Meaning |
|---|---|
| `<report>.pdf could not be produced: <type>: <detail>.` | The tool could not draw that PDF. The Word files are complete; see [Troubleshooting](Troubleshooting#no-pdf-was-produced). |
| `<report>.pdf leaves out <n> text boxes, shapes or background pictures the template places freely, which only Word can lay out. The Word report has them.` | Your Word template floats something the PDF cannot place. The Word report is complete; see [Troubleshooting](Troubleshooting#the-pdf-looks-different-from-the-word-report). |
| `<report>.pdf leaves out <n> pictures in a format a PDF cannot carry, such as a Windows metafile. The Word report has them.` | A picture in your template, usually a logo, is a Windows metafile. Save it as PNG in the template. |
| `The font '<name>' is not installed on this machine, so the PDF uses Carlito in its place.` | Your template names a font this computer does not have. The PDF uses Carlito, which takes the same space as Calibri. Install the font to use it. |
| `The overrides file could not be read and was ignored.` | The overrides file is not valid JSON. The run used no suppressions and no parameter changes. See [Suppressions and overrides](Suppressions-and-overrides). |
| `The overrides file has more than one entry for <ids>. The first entry for each was used and the others were ignored.` | The same `ruleId` appears twice in the overrides file. Put the suppression and the parameters of one rule in a single entry. See [Suppressions and overrides](Suppressions-and-overrides#keep-the-file-working). |
| `The overrides file sets <id> <parameter>, which was not applied: <reason>.` | A parameter value the rule does not take, of the wrong kind, outside its range or not a parameter of that rule. The run used the default, and the technical report's Parameter overrides table says so. See [Suppressions and overrides](Suppressions-and-overrides#change-a-threshold). |
| `The template could not be found, so the default template was used instead.` | The Word template path is wrong. |
| `Neither the template nor Word has a style named '<name>', used for '<part>', so the closest Word style is used instead.` or `..., so the report's own table borders are used instead.` | Your template lacks one of the HC styles, or your report styles file names a style that is neither your template's nor one of Word's built-in styles; check the spelling against the Styles pane. A Word built-in style your template has never used is not a problem: the report adds Word's own, and the log says so without a warning. See [Naming your own styles](Reading-the-reports#naming-your-own-styles). |
| `The style '<name>' used for '<part>' is a <kind> style, ...` | Your report styles file names a style of the wrong kind for that part, such as a table style for `table`, which is the text in the cells; a table style goes under `tableStyle`. See [Naming your own styles](Reading-the-reports#naming-your-own-styles). |
| `<template>.styles.json is not readable JSON and was ignored: <detail>`, `<template>.styles.json has no 'styles' object and was ignored.` or `<template>.styles.json could not be read and was ignored: <reason>.` | The report styles file beside your template was not used, so the report used its default styles. See [Naming your own styles](Reading-the-reports#naming-your-own-styles). |
| `<template>.styles.json names '<key>', which is not an element of the report, so the entry was ignored.` or `<template>.styles.json gives '<key>' no style name, so the entry was ignored.` | One entry of the report styles file was not used; the rest were. Check the key against the list in [Naming your own styles](Reading-the-reports#naming-your-own-styles). |
| `<path> names '<text>' as rulesUrl, which is not an https address.` followed by `No rules address is in use; the cached rules, or --pack, are used instead.` | `rulesUrl` in `appsettings.json` is not an absolute https address, so it is ignored. |
| `<path> names '<text>' as windowsBuildsUrl, which is not an https address.` followed by `No Windows build list address is in use; the cached list, or --windows-builds, is used instead.` | `windowsBuildsUrl` in `appsettings.json` is not an absolute https address, so it is ignored and the cached Windows build list is used. |
| `<path> is not readable JSON: ...` | `appsettings.json` has a syntax error and is ignored. |
| `Using the rules cached on <date>, because <reason>.` | The run used the cached rules. The report cover says so beside the pack version. |
| `Using the Windows build list cached on <date>, because <reason>.` | The Windows build list could not be downloaded, or what arrived was not the list, so the run used the copy cached on this computer. See [The Windows build list](Where-rules-come-from#the-windows-build-list). |
| `The Windows build list is unavailable, so the rules that judge Windows builds are not evaluated: <reason>` | No Windows build list could be read: none was downloaded or cached, or the copy you named cannot be read. CMP-004, DEV-006, UPD-011 and UPD-013 are listed as not evaluated on the coverage page. |
| `Error: <n> rules in the rule pack could not be read and were not assessed.` followed by `<id>: <reason>` for each | One or more rule files could not be read and were left out of the run. The run still finishes and writes its reports, which list each one under "What this assessment could not see"; the interface shows the same list as an error on the Results page, and the log has `Rule <id> was not readable: <reason>` at error level. A rule nobody can read is a fault in the rules, not a pass: correct the rule, or tell whoever publishes them. See [Writing rules](Writing-rules#when-a-rule-is-wrong). |

## Exit codes

The console's exit code lets a scheduled task act on the outcome.

| Verb | 0 | 1 | 2 |
|---|---|---|---|
| `run` | The run completed and the reports were written | The run failed, was stopped, or a parameter was wrong | Not used |
| `check-permissions` | Every permission is granted | An error, including HC-COL-002 | The check completed and at least one permission is missing |
| `support-bundle` | The bundle was written | No logs yet, or the bundle could not be written | Not used |

A parameter the tool does not recognise, and a crash, both exit with 1.
