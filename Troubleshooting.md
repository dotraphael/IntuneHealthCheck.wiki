# Troubleshooting

Start with the message on the screen. If it carries an error code, [Error codes](Error-codes) explains it, and the line after the code gives the path of that explanation in the copy of this documentation installed with the tool. If not, find the symptom below, and read the log.

## Read the log

Every run, permission check and support bundle writes to a log, one file per Windows user:

```text
%ProgramData%\rflsystems\intuneHC\logs\intunehc-<user>.log
```

If your account cannot write to ProgramData, the logs are under `%LocalAppData%\rflsystems\intuneHC\logs` instead. The Home page of the interface shows the folder in use.

- The format is CMTrace. Open it with CMTrace or OneTrace from Configuration Manager to get colour and columns, with [CMTrace Open](https://github.com/adamgell/cmtraceopen), a free viewer for Windows, macOS and Linux, or with any text editor.
- A file rolls over at 5 MB and the five previous files are kept, as `.1` to `.5`.
- The log is in the order things happened. Each run starts with a line carrying a short run identifier and the tool version, then the tenant name, or `Tenant named by its tenant ID` when you gave the ID, where the rules come from and the proxy in use.
- The client secret, the client ID, the certificate thumbprint and the tenant ID appear as `****`.

On the console, `--loglevel` sets how much the log keeps:

| Level | Adds |
|---|---|
| `error`, `warning` | Only problems |
| `information` | The default. Each stage, counts and timings |
| `debug` | One line per rule with its outcome, the paths, the kind of credential in use and what the identity provider said when sign-in failed |
| `verbose` | Every Graph request and its status |

At `debug` and `verbose` the console screen shows the log as it is written; at the other levels the screen keeps to warnings and errors.

## Package the logs for support

```powershell
intunehc support-bundle --output "C:\Temp"
```

This writes `intunehc-support-<date>-<time>.zip` holding your own log and the older files it rolled into. Other users' logs on this computer are left out. The verb needs no tenant, client ID or secret, and signs in to nothing. Read the bundle before you send it. See [Privacy and security](Privacy-and-security#support-bundles).

## The console prints help instead of running

`intunehc` with no verb prints the help. Start an assessment with `intunehc run`, followed by the parameters. See [Command line](Command-line).

## The console says no client secret was given

| Message | Fix |
|---|---|
| `No client secret was given, and it cannot be asked for because input is redirected.` | The run has no console to prompt on, as in a scheduled task or a pipeline. Set `INTUNEHC_CLIENT_SECRET` in the script, or sign in with `--certificate-thumbprint`. See [Running on a schedule](Command-line#running-on-a-schedule) |
| `No client secret was given, so the tool cannot sign in.` | Nothing was typed at the `Client secret:` prompt, or it was left with Esc. Run again and paste the secret's **Value** at the prompt |

A secret typed after `--client-secret` works, but the tool warns that it is now in your shell history and the process list. Prefer the prompt or the environment variable.

## Sign-in fails

The run stops with [HC-COL-002](Error-codes#hc-col-002) and a sentence saying why:

| Message | Fix |
|---|---|
| The client secret is wrong. Check it, and that it has not expired. | Use the secret's **Value**, copied when it was created, not its secret ID |
| The client secret has expired. Create a new one on the app registration. | Add a new client secret in Entra ID and use it |
| The client ID is not an application in this tenant. | Use the **Application (client) ID** of the app registration in this tenant |
| The tenant name was not found. | Use a domain the tenant owns, such as `contoso.onmicrosoft.com` |
| The application was not found in this tenant. | Check you are signing in to the tenant the app registration belongs to |
| The application is disabled in this tenant. | Enable the app's enterprise application |
| The tenant would not issue a token (AADSTS...). | Look up the code in Microsoft's sign-in error reference. `--loglevel debug` logs the identity platform's full answer |

## Certificate sign-in fails

The run stops with [HC-COL-002](Error-codes#hc-col-002). The tool looks for the certificate in your own personal store before it asks Entra ID for anything:

| Message | Fix |
|---|---|
| No certificate with that thumbprint is in the current user's personal certificate store. | Import the certificate into **Current User**, **Personal**, with its private key, as the user who runs the tool. The computer's own store is not read |
| The certificate is in the current user's personal store without its private key. | Import it again from the `.pfx` file |
| The certificate expired on ... | Create a new certificate, upload it to the app registration, and use its thumbprint |
| The app registration does not hold this certificate, or it has expired there. | Upload the certificate's `.cer` under **Certificates & secrets**, **Certificates** |

A thumbprint that is not forty hexadecimal characters, or one given together with a client secret, is refused before the run starts. See [App registration](App-registration#or-use-a-certificate).

## The report is thin, or many rules were not evaluated

Run `intunehc check-permissions`, or **Check permissions** on the Setup page. It lists each permission as granted or missing and says what each missing one costs. When a third or less is granted it adds `So little is granted that the report would be thin. Grant more before running.`

- A permission that shows as missing after you added it usually lacks **admin consent**. Grant consent on the app registration's API permissions page.
- Permissions must be **Application** permissions, not Delegated.
- The report's last chapter, "What this assessment could not see", lists every rule that could not run and why.

See [App registration](App-registration).

## The run is slow, or says Graph is throttling

Microsoft Graph limits how fast one application may read a tenant. When it asks the tool to wait, the tool waits for as long as Graph says and then carries on, and the interface's Run page shows **Microsoft Graph is throttling this tenant** until Graph answers again. This is pacing, not a hang. Large tenants, and several tools reading the same tenant at once, make it more likely. Let the run finish, or run it at a quieter time.

## No PDF was produced

The tool draws each PDF itself from the Word report, which is always written first. A PDF it cannot draw is a warning, and the Word report is complete.

| Message in the log | Cause and fix |
|---|---|
| `<report>.pdf could not be produced: IOException: ...` | The PDF of an earlier run is open in a viewer, or the report folder cannot be written. Close the PDF, or choose another folder, and run again |
| `<report>.pdf could not be produced: <other type>: ...` | Something in the Word report the PDF drawing could not handle. Send the support bundle, and use the Word report meanwhile |
| `<report>.pdf has no bookmarks, because ...` | The PDF was written in full but its bookmarks could not be added. Send the support bundle; the contents page still links to each heading |

To skip PDFs, use `--no-pdf`, or turn off "Also produce a PDF" in Settings.

## The PDF looks different from the Word report

The PDF follows your template's page size, margins, styles, headers, footers and lists, but it is drawn by the tool rather than by Word, so a few things differ:

- Text boxes, shapes Word floats over the page and pictures behind the text, such as a full-page cover picture, are left out. The log says how many. Put a logo in the template as a picture in line with the text and it is drawn.
- A picture saved as a Windows metafile (EMF or WMF) is left out. Save it in the template as PNG.
- A font your template names that this computer does not have is replaced by Carlito, which takes the same space as Calibri. The log names the font; install it to use it.
- Lines and pages can break in slightly different places from Word, because the tool does not hyphenate or keep a paragraph's last line off a new page.

The Word report is the complete one. If the PDF must match it exactly, open the Word report and save it as PDF from Word.

## The contents page is empty

The contents is a Word field. If Word asks whether to update the fields when you open the report, answer Yes. If the page shows "Right-click here and choose Update field to build the contents.", do exactly that, or select it and press F9.

## The run says it used a cached copy of the rules

The run summary reads, for example, `rule pack 2026.10.25 (cached copy from 2026-10-25, because the download failed)`. The run worked, but against the rules last saved on this computer rather than freshly downloaded ones.

| Reason | Meaning |
|---|---|
| `because no rules location is configured` | No rules address is set for this installation, so the run used the copy the installer or an earlier run left. Only the console's run summary and the log say so; the report and the interface's Results page do not, since this is how the installation is set up. See [Where rules come from](Where-rules-come-from) |
| `because the download failed` | An address is set but the download did not arrive or was not a rule pack. The report cover says so too. The log says why: look for `The rules could not be downloaded from` |

For a download failure, check the proxy and the address; see [Proxies and TLS inspection](#proxies-and-tls-inspection).

An installation made before 10 November 2026 names `.../raw/main/Rules.zip`, with a capital R. The rules are now published as `rules.zip`, and GitHub matches the name case for case, so every download fails and the log reads `The rules could not be downloaded from <address>: the server answered 404 Not Found.` Install the current version, or set `rulesUrl` to `https://github.com/dotraphael/IntuneHealthCheck/raw/main/rules.zip` in the computer's own copy of `appsettings.json`, with `appListUrl` and `windowsBuildsUrl` beside it, because the tool reads only that copy once it exists; see [Where rules come from](Where-rules-come-from#configuring-the-rules-address).

## The run stops with an HC-PACK code

The rules could not be obtained or used. See [Error codes](Error-codes) for each code. To carry on at once, run with a rules zip or folder you have with `--pack`, or name it in **Rules zip or folder** on the Setup page.

## Proxies and TLS inspection

- By default the tool uses the Windows proxy settings. When none is named, it also reads the `HTTPS_PROXY` and `ALL_PROXY` environment variables.
- Name a proxy with `--proxy http://proxy.contoso.com:8080` on the console, or in Settings in the interface. The value must be an absolute http or https address. A value that is not stops the command, or Start and Check permissions in the interface, with `The proxy is not an absolute http or https address`; it is never quietly replaced by the system proxy. The proxy line at the start of the run in the log names the proxy in use.
- The proxy carries sign-in to `login.microsoftonline.com`, the Graph requests and the downloads of the rules, the app list and the Windows build list alike, so it must reach all three destinations.
- There is no option for proxy credentials.
- A proxy that inspects TLS must have its root certificate trusted by Windows on the computer the tool is running on, because the tool trusts what Windows trusts.
- An allow list needs the destinations in [Privacy and security](Privacy-and-security#network-traffic), including GitHub's download host for the rules.

## Windows warns about the installer or the executables

The installer and executables are not code-signed, so SmartScreen may say the publisher is unknown. Check the file's SHA-256 hash against the one published with the release. If they match, choose **More info** and then **Run anyway**. Smart App Control, if it is on, may block them outright, and it has no per-program exception; Windows turns it off on devices an organisation manages. See [Installing](Installing).

## The overrides file is ignored, or the run stops after you edit it

| Symptom | Cause |
|---|---|
| The log says `The overrides file could not be read and was ignored.` | The file is not valid JSON. The run used no suppressions and no parameter changes |
| The run stops with "The tool stopped unexpectedly: ArgumentException." | The same `ruleId` appears twice. Merge the two entries into one |
| A suppression or parameter seems to do nothing | The `ruleId` case differs from the pack's, the value is outside the rule's range or of a different kind, or the file is named for a different spelling of the tenant |

See [Suppressions and overrides](Suppressions-and-overrides#keep-the-file-working).

## The previous run's reports were replaced

The report file names are fixed, so a run into the same folder replaces the reports already there. The interface's report folder starts as `IntuneHC\{TenantName} {Date} {Time}` on your Desktop, a new folder per run, but a folder picked with **Browse** or typed without placeholders is one fixed folder, and it is saved with the setup for the next launch. Two runs started in the same minute also share a folder. Add placeholders, for example `C:\Reports\{TenantName} {Date} {Time}`, to get a folder per run. The console without `--output` already makes a new folder per run. See [Reading the reports](Reading-the-reports#where-the-reports-go).

## The saved setup could not be read

The Setup page says `The saved setup could not be read, so nothing was filled in. The next run or permission check replaces it.` This happens when the file is damaged or when your Windows password was reset by an administrator, which loses the key that encrypted it. Type the details again; they are saved at the next run.

If it says `The setup could not be saved, so it will need typing again next time.`, the run still goes ahead; check that your user folder is writable. **Forget saved setup** deletes the file.

## The tool stopped unexpectedly

The console prints the kind of error, the messages behind it, and:

```text
The log folder holds the detail. Run 'intunehc support-bundle' to package it.
```

Check the case above first: a duplicate entry in the overrides file ends this way. Otherwise make a support bundle as described in [Package the logs for support](#package-the-logs-for-support).

## A run was stopped

Pressing Ctrl+C on the console, or **Stop** in the interface, ends the run at once with `Stopped. Nothing was written.` No report is written for a stopped run.
