# Suppressions and overrides

The rule pack is the same on every run. What is right for one tenant goes in that tenant's **overrides file**, which does two things:

- **Suppress** a finding the organisation has accepted, with a justification and usually an expiry date.
- **Override a parameter**, such as a threshold or a list of accounts to leave out, within the range the rule allows.

Overrides apply from the next run. Every entry is shown in the technical report, so a reader can always see what was changed and why.

## Where the file lives

One file per tenant, on the computer that runs the tool:

```text
%ProgramData%\rflsystems\intuneHC\overrides\<tenant>.json
```

`<tenant>` is the tenant name as you type it on the command line or the Setup page, in lower case, with any character a file name cannot hold replaced by `_`. Running against `Contoso.com` uses `contoso.com.json`.

> **Important.** The file follows the name you type, not the tenant. `contoso.com` and `contoso.onmicrosoft.com` are the same tenant but two overrides files. Pick one name for a tenant and keep to it.

If your account cannot write to `%ProgramData%\rflsystems\intuneHC`, which the installer normally allows, the tool uses `%LocalAppData%\rflsystems\intuneHC` instead, and the overrides folder is there. The Home page of the interface shows the folders in use for the cached rules and the logs; the overrides folder sits beside them.

The same folder can hold `apps.json`, the app name overrides, which say which app list entry an application is for APP-007 and APP-021. It is one file for every tenant rather than one per tenant; see [Adding your own applications](Adding-your-own-applications#telling-the-tool-which-entry-an-application-is). It can also hold the naming convention file, `naming.json` for every tenant or `<tenant>.naming.json` for one, which HYG-012 judges object names against; see [Naming conventions](#naming-conventions).

## The file format

```json
{
  "rules": [
    {
      "ruleId": "DEV-001",
      "enabled": false,
      "justification": "Kiosk devices are powered off between events. Reviewed by the service owner.",
      "expires": "2027-03-31"
    },
    {
      "ruleId": "UPD-008",
      "params": {
        "maxDeadlineDays": 5
      }
    },
    {
      "ruleId": "ACC-001",
      "params": {
        "excludeAccounts": [ "breakglass-*@contoso.com" ]
      }
    }
  ]
}
```

| Member | Meaning |
|---|---|
| `ruleId` | The rule identifier, exactly as the pack writes it, in capitals: `DEV-001`, not `dev-001` |
| `enabled` | `false` suppresses the finding. Leave it out, or set `true`, to keep the rule running with changed parameters |
| `justification` | Why the finding is accepted. Shown in the report; without one the report says "No justification recorded" |
| `expires` | When a suppression stops applying, as an ISO date such as `2027-03-31`. Leave it out and the suppression never expires |
| `params` | Parameter values for this rule. Only the parameters the rule declares, of the same kind as their default, inside their range |

A suppressed rule is not evaluated and has no finding; it is listed under **Suppressed findings** in the technical report. When `expires` passes, the rule runs again and the finding comes back, so a temporary exception cannot quietly become permanent.

## Suppress a finding from the interface

1. Run an assessment of the tenant.
2. On **Results**, select the finding.
3. Type the reason in **Why this finding is accepted**. A suppression with no reason is refused.
4. Select **Suppress this finding**.

The interface says `<rule> is suppressed from the next run. It is recorded in <file>.` It writes an entry with `enabled` false, your reason and an expiry one year from now, and keeps every other entry in the file. The reports already on disk still carry the finding; the suppression applies from the next run.

To lift a suppression early, open the file and delete the entry, or set `enabled` to `true`.

## Change a threshold

Many rules declare parameters: the number of days before a device counts as stale, the most Global Administrators the tenant should have, and so on. The rule pages in the [Rule catalogue](Rule-catalogue) list each rule's parameters with their default and allowed range. To change one, add an entry with `params`:

```json
{ "ruleId": "DEV-001", "params": { "staleDays": 45 } }
```

A parameter value is used only when it is of the same kind as the default and inside the range. Otherwise the run uses the default, and says so twice: the log warns `The overrides file sets DEV-001 staleDays, which was not applied:` followed by the reason, and the row in the technical report's **Parameter overrides** table reads **No** in its **Applied** column, with the reason and the default that was used. The same happens to a parameter the rule does not declare, and to an entry for a rule the rule pack does not hold.

> **Tip.** Write whole numbers where the default is a whole number, `45` and not `45.0`, and a decimal point where the default has one, `1.0` and not `1`. Check every value against the range on the rule's page before the run rather than in the report after it.

## Leave emergency access accounts out

Some parameters are lists of names, matched with `*` and `?` wildcards and without regard to case. ACC-001 counts Global Administrators; list your emergency access accounts so they stop counting:

```json
{
  "ruleId": "ACC-001",
  "params": {
    "excludeAccounts": [ "breakglass-01@contoso.com", "breakglass-*@contoso.onmicrosoft.com" ]
  }
}
```

A list parameter has no range. An empty list matches nothing.

## Accept a baseline change made on purpose

SEC-040 lists every setting of a security baseline that differs from Microsoft's defaults. Once a change has been reviewed and kept on purpose, list it in `acceptedSettings`, by the setting's name as the report shows it or by its identifier, with the same wildcards:

```json
{
  "ruleId": "SEC-040",
  "params": {
    "acceptedSettings": [ "Allow Archive Scanning", "device_vendor_msft_laps_policies_*" ]
  }
}
```

The setting is then left out of the finding for every baseline, while any other change still shows. Write down why each one was accepted, because the overrides file has no room for a reason per setting.

## Start from the template

The installer puts `overrides.template.json` in the documentation folder, beside these pages:

```text
<install folder>\docs\overrides.template.json
```

which is `C:\Program Files\RFLSystems\IntuneHC\docs\overrides.template.json` unless you chose another folder when installing. It holds every rule that declares a parameter, enabled, with each parameter at its default. Copied to the overrides folder under the tenant's file name it changes nothing, which is the point. Edit the values that need to differ for this customer and delete the entries you left alone. It suppresses nothing, because a suppression is a decision somebody has to make and justify.

The template matches the rules the installer shipped with. A rule published since then is not in it; take its parameters from its page in the [Rule catalogue](Rule-catalogue). The template is not part of the published rules zip.

The naming conventions HYG-012 judges names against are a file of their own, started from `naming.template.json` in the same folder; see [Naming conventions](#naming-conventions).

## How overrides show in the reports

| Where | What |
|---|---|
| Technical findings, **Suppressed findings** | Each suppressed rule and its justification |
| Technical findings, **Parameter overrides** | Each parameter the file sets: rule, parameter, value, and whether the run applied it. A value the rule does not take reads **No**, with the reason and the default used instead |
| Both reports, scores | A suppressed finding scores nothing. A changed threshold changes what is raised |

## Keep the file working

- **One entry per rule.** When the same `ruleId` appears twice, the run uses the first entry, ignores the others, and warns `The overrides file has more than one entry for <ids>.` The next time the interface suppresses a finding it writes the file back with the first entry alone. Put the suppression and the parameters of one rule in a single entry.
- **Valid JSON.** A file that is not valid JSON is ignored as a whole, with the warning `The overrides file could not be read and was ignored.` The run then uses no suppressions and no parameter changes, so check the log after editing.
- **Exact identifiers.** `ruleId` must match the pack's identifier exactly, capitals included. Member names such as `ruleId` and `params` are not case sensitive.
- **Only these members.** When the interface suppresses a finding it writes the whole file back with `ruleId`, `enabled`, `justification`, `expires` and `params` for every entry. Anything else you add, such as a note member, is lost at that point. Put notes in the justification.
- **One computer.** The file lives on the computer that runs the tool. If required, the file must be copied to any other computer for consistency.

## Naming conventions

HYG-012 reports the objects whose names do not follow your naming convention. The rule pack carries no convention of its own, because how an organisation names things is its own decision, so HYG-012 judges nothing until you write yours down: one pattern for each kind of object you want judged, in a **naming convention file** beside the overrides files.

```text
%ProgramData%\rflsystems\intuneHC\overrides\naming.json
%ProgramData%\rflsystems\intuneHC\overrides\<tenant>.naming.json
```

`naming.json` serves every tenant you assess from this computer. `<tenant>.naming.json` serves one tenant and is named as its overrides file is: the tenant name as you type it, in lower case, so running against `Contoso.com` reads `contoso.com.naming.json`. Where a tenant has a file of its own, that file is the only one read for that tenant. The two are never combined, so copy into it any convention from `naming.json` that still applies. With neither file, no name is judged.

### Creating the file

The installer puts a worked example in the documentation folder:

```text
<install folder>\docs\naming.template.json
```

Copy it to `%ProgramData%\rflsystems\intuneHC\overrides\naming.json`, or to `<tenant>.naming.json` for one tenant. Then change each pattern to the convention you actually use, and delete the entries for the kinds of object you do not want judged. Used unchanged, it judges your tenant against an example convention, which will report most of your objects. The file is yours: the tool only reads it, at the start of each run.

```json
{
  "conventions": [
    { "type": "Configuration profile", "pattern": "^(WIN|MAC|IOS|AND)-[A-Z]{2,5}-.+$" },
    { "type": "Update ring", "pattern": "^WIN-RING-[0-9]+-.+$" }
  ]
}
```

| Member | Meaning |
|---|---|
| `type` | The kind of object, as the report's **Type** column names it, from the table below, in upper or lower case |
| `pattern` | A .NET regular expression the object's name must match. See [Writing a pattern](#writing-a-pattern) |

### The object types

| Type | What it covers | A name the template accepts |
|---|---|---|
| `Configuration profile` | Device configuration profiles: templates, custom profiles and Settings Catalog policies | `WIN-NET-Wi-Fi head office`: a platform, a purpose code of two to five capitals, then a description |
| `Endpoint security policy` | Antivirus, firewall, disk encryption, attack surface reduction and the other endpoint security policies | `WIN-ASR-Standard rules` |
| `Compliance policy` | Device compliance policies | `WIN-COMP-Corporate devices` |
| `Application` | Applications added to Intune | `Google Chrome`, as described below |
| `Security baseline` | Security baselines | `WIN-BASE-24H2 all devices` |
| `Script` | Platform scripts | `WIN-SCR-Map network drives` |
| `Remediation` | Remediations | `WIN-REM-Clear Teams cache` |
| `Update ring` | Windows Update rings | `WIN-RING-1-Pilot users` |
| `Quality update policy` | Windows quality update policies | `WIN-QUAL-Hotpatch` |
| `Driver update policy` | Windows driver update policies | `WIN-DRV-Manual approval` |
| `Enrolment configuration` | Enrolment restrictions, Enrollment Status Pages and Windows Hello for Business settings | `WIN-ENR-Kiosk status page`, and any name starting `All users`, which lets through the default entries Intune creates and will not let you rename. If yours are named differently, add their names to the pattern |
| `Autopilot profile` | Windows Autopilot deployment profiles | `WIN-AP-Entra joined` |

Application names mostly come from their vendors rather than from you, so the template does not hold them to a convention. Its pattern reports an application marked as a leftover instead: one with `copy`, `test`, `temp` or `old` as a word in its name, in upper or lower case. Groups and feature update policies are not judged.

### Writing a pattern

A pattern is a .NET regular expression, matched against the object's name as Intune shows it.

- **Anchor it.** A pattern matches anywhere in the name unless it starts with `^` and ends with `$`, which tie it to the start and the end. `WIN-` alone accepts `Old WIN-NET profile`; `^WIN-.+$` does not.
- **Mind the case.** Matching is case sensitive. Start the pattern with `(?i)` to ignore case throughout, or write `(?i:...)` around a part to ignore case in that part alone.
- **Double every backslash.** The file is JSON, so `\b`, a word boundary, is written `\\b`, and `\s`, a space, `\\s`.

Three examples:

1. `^(WIN|MAC|IOS|AND)-[A-Z]{2,5}-.+$` accepts `WIN-NET-Wi-Fi head office`, and reports `Wi-Fi head office`, which has no prefix, and `win-net-Wi-Fi head office`, which is in lower case.
2. `(?i)^win-ring-[0-9]+-.+$` is the template's update ring pattern ignoring case, so it accepts `Win-Ring-1-Pilot users` as well as `WIN-RING-1-Pilot users`.
3. `^(?!.*\b(?i:copy|test|temp|old)\b).+$`, written `^(?!.*\\b(?i:copy|test|temp|old)\\b).+$` in the file, accepts any name without one of those four words in it, so it reports `Google Chrome - Copy` and accepts `Contest Manager`, in which `test` is not a word.

A pattern that takes longer than 100 milliseconds over one name gives up, and that name is taken as following it. A pattern written to match plain text, like these, never comes near that.

### Pilot rings

UPD-006 and UPD-015 tell a pilot update ring from a production one by its name, with a pattern the rule pack carries: a ring whose name holds a word such as pilot, preview, early, test, canary or first, or ring 0 or ring 1, is a pilot. If your pilots are named some other way, say so in the same file with the type `pilot-ring`:

```json
{ "type": "pilot-ring", "pattern": "^WIN-RING-[01]-" }
```

Your pattern then takes the place of the pack's for every ring; leave the entry out to keep the pack's. This pattern recognises a pilot rather than judging a name, so a ring it does not match is treated as production rather than reported.

### When an entry is wrong

- **Each entry stands alone.** An entry without both a `type` and a `pattern`, with a pattern that is not a regular expression .NET can read, or for a type an earlier entry already gave, is ignored, and every other entry still applies. The log names it by its position in `conventions`, counting from 0, and never repeats your pattern: `Entry 2 of the naming conventions was ignored: its pattern is not a regular expression .NET can read (insufficient closing parentheses, at position 14).`
- **A type nothing reads.** An entry whose type is neither in the table above nor `pilot-ring`, usually a misspelling such as `Configuration profiles`, changes nothing, and the log says `Entry 0 of the naming conventions names a type no rule reads, so it changes nothing.`
- **Valid JSON.** A file that is not valid JSON, or has no `conventions` array, is ignored as a whole with a warning, and no name is judged.
- **The tenant's file is used even when it is broken.** A `<tenant>.naming.json` that will not read is not passed over for `naming.json`. Fix it, or delete it to fall back to `naming.json`.

### Checking it took effect

At the start of each run the log says which file it read and how many conventions it took from it, such as `Read 12 naming conventions from naming.json.`, followed by a warning for each entry it ignored. In the technical report, HYG-012 then lists each object whose name does not follow the convention for its type, with the object's name and its type; a type the file gives no pattern for is never listed. With neither file, the log says nothing about naming conventions and HYG-012 raises nothing.
