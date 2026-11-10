# Writing rules

Every check the tool makes is a rule: a JSON file holding the condition, the thresholds and the words the report prints. Nothing about a rule is compiled into the tool, so you can change one, switch one off or write a new one with a text editor, and run the result with `--pack`.

This page is for administrators and consultants who want to do that. You need to be comfortable reading JSON and simple C#-style expressions.

## Override or edit?

Most changes do not need a rule edited at all.

| You want to | Do this |
|---|---|
| Accept a finding for one tenant | Suppress it in the tenant's overrides file. See [Suppressions and overrides](Suppressions-and-overrides) |
| Change a threshold for one tenant | Override the parameter in the overrides file |
| Leave named accounts out of a count | Override the rule's list parameter, such as ACC-001's `excludeAccounts` |
| Change the wording every report prints | Edit the rule |
| Stop a rule running for every tenant you assess | Edit the rule: set its `status` to `disabled` |
| Check something no rule checks | Write a new rule |

> **Important.** A run with `--pack` uses your copy and nothing else: it does not download the published rules and does not touch the rules cache. Your copy does not change when the published rules do. Keeping it current is your job.

## Get a working copy

**From the rules on this computer.** Every installation holds the last rules zip it downloaded, or the one the installer placed there:

```text
%ProgramData%\rflsystems\intuneHC\pack\rules.zip
```

Copy it somewhere of your own and extract it. Do not edit or replace the cached file itself: the next successful download overwrites it.

**From the source.** Clone the public repository the rules are published from. The rule pack is the `pack` folder. See [Where rules come from](Where-rules-come-from) for the address your installation uses.

## The pack layout

```text
my-pack/
  manifest.json      name, version, minTool, and optionally notBefore and expires
  scoring.json       the weights and maturity thresholds the score is worked out with
  Rules/             one JSON file per rule
  reference/         lookup tables the rules read: baselines, ASR rules, Defender and
                     encryption settings, roles, patterns and more
  schema/            rule.schema.json, the rule format; see Anatomy of a rule
```

The tool reads `manifest.json`, `scoring.json`, every `.json` file directly inside `Rules`, and every `.json` file directly inside `reference`. `scoring.json` holds `severityWeights`, `confidenceWeights`, `exposureFloor` and `maturity`; [Reading the reports](Reading-the-reports#how-the-score-is-worked-out) shows what each does with the published values. A member you leave out keeps the tool's default, and a file the tool cannot read stops the run with [HC-PACK-001](Error-codes#hc-pack-001). A file in `Rules` with no `id` member is not a rule and is passed over. File names do not matter to the tool; by convention a rule file is named for its identifier and title, such as `UPD-008-update-ring-deadline-or-grace-period-is-too.json`.

## Run your copy

```powershell
intunehc run --tenant contoso.com --client-id <guid> --pack "C:\Rules\my-pack"
```

`--pack` takes the pack folder, its `Rules` folder, or a zip of either. In the interface, put the same path in **Rules zip or folder** on the Setup page. The log says where the rules came from, and the report cover gives the version in your `manifest.json`. A pack with no `manifest.json` reads as version `0.0.0-unversioned`.

## Anatomy of a rule

UPD-008 as it ships, with its lab tests left out:

```json
{
  "id": "UPD-008",
  "version": 1,
  "minTool": "1.0.0",
  "status": "active",
  "tier": 1,
  "domain": "UPD",
  "title": "Update ring deadline or grace period is too permissive",
  "type": "Misconfiguration",
  "severity": "High",
  "confidence": "High",
  "effort": "Small",
  "requires": [ "UpdateRings", "Devices" ],
  "scope": "Facts.UpdateRings",
  "where": "!it.IsAutopatchManaged",
  "when": "(it.DeadlineDays == null && it.InstallsAndRestartsAutomatically != true) || it.DeadlineDays > params.maxDeadlineDays || it.GraceDays > params.maxGraceDays",
  "params": {
    "maxDeadlineDays": { "default": 7, "range": [ 0, 30 ], "text": "Days allowed before installation is enforced" },
    "maxGraceDays": { "default": 2, "range": [ 0, 7 ], "text": "Days allowed after the deadline before a forced restart" }
  },
  "report": {
    "mode": "aggregate",
    "title": "{Items.Count} update {Plural(Items.Count, 'ring enforces', 'rings enforce')} updates too slowly",
    "columns": {
      "Ring": "it.Name",
      "Deadline days": "it.DeadlineDays",
      "Grace days": "it.GraceDays",
      "Installs": "it.AutomaticUpdateMode",
      "Assigned to": "it.AssignmentSummary",
      "Devices": "it.TargetedDeviceCount"
    },
    "exposure": "Share(Items.Sum(i => i.TargetedDeviceCount), Facts.Devices.WindowsCount)",
    "maxRows": 25
  },
  "messages": {
    "businessImpact": "Security updates can sit uninstalled for weeks after release, extending the window in which known vulnerabilities are exploitable on those devices.",
    "remediation": [
      "Set the quality update deadline between three and seven days and the grace period to two.",
      "Keep automatic restart outside active hours, and check the active hours window is twelve hours or less."
    ],
    "technicalDetail": "Without a deadline the user decides when an update installs, and many will keep deferring.",
    "cannotSee": "A ring that installs updates and restarts on its own is passed over where it sets no deadline ..."
  },
  "frameworks": [ "CE:security-update-management" ],
  "related": [ "UPD-007", "UPD-016" ]
}
```

| Member | Required | Meaning |
|---|---|---|
| `id` | Yes | `DOMAIN-NNN`. The domain is one of TEN, ACC, ENR, CFG, CMP, CAD, UPD, SEC, DEV, APP, SCR, HYG, and the number has three digits |
| `version` | Yes | Whole number from 1. Raise it when you change the rule's meaning |
| `minTool`, `maxTool` | `minTool` | The tool versions the rule works with, such as `1.0.0`. Outside the range the rule is skipped and listed on the coverage page |
| `status` | Yes | `active`, `disabled` or `deprecated`. Only active rules run |
| `tier` | Yes | 1 for security exposure and things that are broken, 2 for hygiene, 3 for refinement |
| `domain` | Yes | The three letters of the identifier |
| `title` | Yes | 10 to 120 characters. Used when the report gives no title of its own, and on the coverage page |
| `type` | Yes | `Misconfiguration`, `MissingCapability`, `OperationalFailure`, `Hygiene`, `BestPractice` or `Manual` |
| `severity` | Yes | `Critical`, `High`, `Medium`, `Low` or `Info` |
| `confidence` | Yes | `High`, `Medium` or `Low` |
| `effort` | Yes | `Small`, `Medium` or `Large`. Small findings are the quick wins |
| `requires` | Yes | The facts the rule reads. The tool collects only what the run's rules require, and skips a rule whose fact could not be collected |
| `applies` | No | A condition on the whole tenant. False marks the rule not applicable, which is not a gap |
| `scope` | No | The collection to look through, such as `Facts.UpdateRings`. Leave it out, or write `Tenant`, to evaluate `when` once against the tenant |
| `where` | No | Which items of the scope the rule is about. Items it rules out are not counted at all |
| `when` | No | The condition that makes an item a finding |
| `raiseWhen` | No | Whether the matched items make a finding. The default is "at least one matched" |
| `params` | No | Values a customer may override. See [Parameters](#parameters) |
| `report` | Yes | How the finding is presented. See [The report block](#the-report-block) |
| `messages` | Yes | The words the report prints. See [Messages](#messages) |
| `frameworks` | No | Control references by scheme and identifier, such as `CE:user-access-control`. Never paste a framework's own wording |
| `related` | No | Identifiers of related rules. The report links them when they also raised |
| `learnMore` | No | A documentation link |
| `tests` | No | Expected results against the lab tenants. Ignored by a run |

The rule format is defined by `rule.schema.json`, in the pack's `schema` folder. Every rule names it with `"$schema": "../schema/rule.schema.json"`, so an editor that understands JSON schema, such as Visual Studio Code, checks a rule in your copy's `Rules` folder against it as you type. Give a new rule the same line. The tool itself ignores `$schema`.

The installer also puts a copy in the documentation folder, beside these pages:

```text
<install folder>\docs\rule.schema.json
```

## How a rule is evaluated

1. `applies` is evaluated once. False, and the rule is not applicable.
2. `scope` gives the items. `where` keeps the ones the rule is about: these are `Scoped`.
3. `when` picks the scoped items that are wrong: these are `Items`.
4. `raiseWhen` decides whether `Items` makes a finding. Without it, any item does.
5. The report block builds the title, evidence table and exposure from `Items`.

`raiseWhen` replaces the default rather than adding to it, so it must ask about `Items` or `Scoped`. A ratio rule reads `Pct(Items.Count, Scoped.Count) > params.maxStalePct`. A condition about the tenant belongs in `applies`.

## The expression language

Expressions are C#-like and are compiled once per rule. Write strings in single quotes, which saves escaping double quotes in JSON: `it.ProfileType == 'Template'`.

| Name | What it is |
|---|---|
| `Facts` | Everything collected: `Facts.Devices`, `Facts.UpdateRings`, `Facts.Derived.EncryptionPolicies` |
| `Ref` | The reference tables in the pack's `reference` folder |
| `params` | This rule's parameters, after the tenant's overrides |
| `it` | The current item in `where`, `when` and report columns |
| `Items`, `Scoped` | The matched items and the items in scope, in `raiseWhen`, the report title, `exposure` and messages |
| `Now` | The time of the run, in UTC |
| `Exposure` | The finding's exposure, in messages |

Comparisons, `&&`, `||`, `!`, `?:`, `== null`, and lambdas over lists work as in C#: `Items.Sum(i => i.TargetedDeviceCount)`, `it.Assignments.Any()`, `Items.Count()`.

| Function | Returns |
|---|---|
| `DaysSince(date)` | Days from `date` to the run time. A missing date counts as never |
| `Pct(part, whole)` | A percentage, 0 to 100. A whole of zero gives zero |
| `Share(part, whole)` | A share, 0 to 1, for `exposure`. Write every exposure with it: `Items.Count / Facts.Devices.WindowsCount` divides whole numbers and gives 0 |
| `Plural(count, 'one', 'many')` | The singular or plural word |
| `MatchName(name, 'pattern*')` | A wildcard match with `*` and `?`, ignoring case |
| `AnyMatch(list, name)` | `MatchName` over a list; an empty list matches nothing |
| `Matches(text, 'regex')` | A regular expression match. One that takes longer than 100 milliseconds counts as no match |
| `VersionBefore(a, b)` | True when version `a` is an earlier release than `b`. Each part between the dots is compared as a number and a missing part counts as zero, so `3.8.601` and `3.8.601.0` are the same release and `9` comes before `10`. A version that is not plain dotted numbers is never before anything |
| `Overlaps(listA, listB)` | True when the two lists share an entry |

`Ref` offers accessors such as `Ref.WindowsBuilds.IsSupported`, `Ref.Asr.MissingRecommended`, `Ref.AppList.Latest`, `Ref.Patterns.AnyMatch`, `Ref.Roles.IsPrivileged`, `Ref.Approval.HighImpactOperations`, `Ref.Platforms.IsRetired`, `Ref.DeprecatedSettings.Contains` and `Ref.SettingsCatalog.HasEquivalent`, and `Ref.Table('name')` for any table without one. A table the pack does not carry makes the rules reading it find nothing rather than fail. `Ref.WindowsBuilds` is the exception: it reads the Windows build list, published beside the rules rather than inside them, so a rule that uses it lists `WindowsBuilds` in `requires` and is not assessed when no list can be read. See [The Windows build list](Where-rules-come-from#the-windows-build-list).

## Facts you can use

`requires` names facts from this list:

`Tenant`, `Devices`, `DeviceCategories`, `UpdateRings`, `ConfigurationProfiles`, `EndpointSecurityPolicies`, `LegacyIntents`, `LegacyTemplates`, `CompliancePolicies`, `Apps`, `AppInstallStatus`, `Groups`, `EntraRoleAssignments`, `IntuneRoleDefinitions`, `IntuneRoleAssignments`, `ScopeTags`, `ServicePrincipals`, `Filters`, `AssignmentListsComplete`, `RingRestartConflictCoverage`, `FilterEvaluations`, `FilterGroupEvaluations`, `CaPolicies`, `PrivilegedRoleStrengthCoverage`, `Baselines`, `PolicyTemplates`, `FeatureUpdatePolicies`, `DriverUpdatePolicies`, `QualityUpdatePolicies`, `Scripts`, `Remediations`, `ComplianceScripts`, `AutopilotDevices`, `ApprovalPolicies`, `EntraDevices`, `EnrolmentConfigs`, `AutopilotProfiles`, `EntraDeviceSettings`, `DefaultUserPermissions`.

The tool also works out derived facts from these, under `Facts.Derived`: `Assignables`, `AllScripts`, `SecuritySettings`, `EncryptionPolicies`, `DefenderPolicies`, `DuplicateDevices`, `DuplicateGroups`, `DeviceRecords`, `GroupUsage`, `CompliancePolicyOverlaps`, `RingCoverage`, `BaselineReach`, `LapsReach`, `FeatureUpdateReach`, `AntivirusAsrReach`, `AsrPolicyStacks`, `AsrRuleSets`, `RingRestartConflicts`, `DuplicateIntuneRoles`, `SettingOverlaps`, `CompliancePolicyCoverage`, `UpdatePolicies`, `Autopatch`, `AppFamilies`, `OfficeDeployments`, `ConflictingIntentApps`, `UnassignedApps`. A rule over a derived fact lists the facts it is built from in `requires`.

The members of each fact, such as `DeadlineDays` on an update ring, are best learnt from existing rules: the pages of the [Rule catalogue](Rule-catalogue) show every rule's logic, its facts and the Graph permissions behind them. The full model is in `src/HealthCheck.Core/Domain/Facts` in the source repository.

> **Note.** Many facts carry a member saying whether they could be read, such as `StatusKnown`, `ContentKnown`, `SettingsKnown` or `MembersKnown`. Ask it before raising a finding on a zero or an absence: a count nobody read is zero too, and a rule must not accuse a tenant of something it never looked at.

## The report block

| Member | Meaning |
|---|---|
| `mode` | `single`, `aggregate` or `perObject`. Required. `single` and `aggregate` produce one finding with one evidence table. `perObject` produces one finding for each matched item, with `Items` holding only that item, so `{Items.First().Name}` in the title names it; each finding is scored on its own, so a rule raised on ten items costs its domain ten times over. Keep it for problems that each need their own action, such as a script holding a credential |
| `title` | The finding title. Placeholders in braces are expressions: `{Items.Count}`, `{Plural(Items.Count, 'ring', 'rings')}` |
| `columns` | Evidence table columns, header to expression over `it`. A format may follow a colon: `"Modified": "it.LastModified:d"` |
| `exposure` | An expression giving the share of the estate affected, 0 to 1. Without one, exposure is 0 and the finding scores its minimum, the exposure floor `scoring.json` sets |
| `maxRows` | The most evidence rows printed, 25 by default |
| `table` | Optional evidence from another collection |

## Messages

| Member | Meaning |
|---|---|
| `businessImpact` | Required. What the finding means for the organisation, for readers who do not use Intune. State the consequence, not the configuration |
| `technicalDetail` | What an engineer needs to understand the finding |
| `remediation` | Required list. Numbered steps to fix it |
| `cannotSee` | The rule's blind spot, stated honestly: what it cannot observe and where it may be wrong. Do not leave it empty |

`businessImpact`, `technicalDetail` and each remediation step may carry placeholders, such as `{Exposure:P0}` for the exposure as a percentage. `cannotSee` is printed as written.

Write British English, plain and short. No em dashes.

## Parameters

```json
"params": {
  "staleDays": { "default": 30, "range": [ 7, 180 ], "text": "Days without contact before a device is treated as stale" },
  "maxStalePct": { "default": 5, "range": [ 0, 100 ], "text": "Share of the estate before this is worth reporting" }
}
```

These are DEV-001's. Its `when` compares a device's last contact with `params.staleDays`, and its `raiseWhen` is `Pct(Items.Count, Scoped.Count) > params.maxStalePct`.

A default is a number, `true` or `false`, a string, or a list of strings. Numbers carry a `range`; a list carries none. Parameters are the only values a customer can change in an overrides file, so anything that differs from one organisation to the next belongs in one rather than in the condition.

## Recipes

### Change the wording

Edit `messages` or `report.title`, raise `version`, and run your copy. The words appear in the next report exactly as written.

### Switch a rule off

Set `"status": "disabled"`. The rule is not evaluated for any tenant you assess with this copy, and the coverage page lists it as "the pack marks it disabled". For one tenant only, suppress the finding instead, which records a reason.

### Write a new rule from a copy

1. Copy the closest existing rule file and give the copy a new name.
2. Change `id` to an identifier no rule in the pack uses. Identifiers are never reused, so never take the number of a deleted or deprecated rule.
3. Set `version` to 1 and rewrite `title`, the expressions, `report` and `messages`.
4. Remove `tests`, which belong to the vendor's lab tenants.

> **Tip.** The published pack takes identifiers in order within each domain. Number your own rules well above the published range, such as from `900` upwards, so a later published rule never shares an identifier with yours. The trend history is keyed by rule identifier, and a clash would mix two rules' history.

### Try one rule on its own

Run your copy with `--rules` and the rule's identifier, such as `--rules UPD-008`, or tick that rule alone in **Rules to assess** on Setup. The score then covers that rule alone. See [Check your changes](#check-your-changes).

## When a rule is wrong

A mistake in one rule never stops a run, with one exception: a rule file that is not valid JSON makes the whole pack unreadable, and the run stops with [HC-PACK-001](Error-codes#hc-pack-001).

| Mistake | What happens | Where to look |
|---|---|---|
| A value the tool cannot read, such as `"severity": "Severe"` or `"status": "on"` | The rule is left out of the run | Coverage page: "the tool could not read it:" and the reason. The log: `Rule <id> was not readable: <reason>` |
| A fact name the tool does not know | The rule is skipped | Coverage page: "it needs the fact X, which this version of the tool does not collect" |
| An expression that does not compile or fails | The rule is skipped | Coverage page: "an expression in it failed:" and the error |
| A rule that takes longer than 2 seconds | The rule is skipped | Coverage page: "it exceeded its time budget" |
| `minTool` newer than the tool | The rule is skipped | Coverage page: "it needs tool <version>" |

Run with `--loglevel debug` and the log carries one line per rule: raised, with its count and exposure, clear, not applicable, suppressed, or skipped and why.

## Check your changes

The tool checks each rule as a run reads it. Run your copy against a tenant, limited with `--rules` to the rules you changed, or with **Rules to assess** on Setup, so the run is quick:

```powershell
intunehc run --tenant contoso.com --client-id <guid> --pack "C:\Rules\my-pack" --rules "UPD-008,UPD-900" --loglevel debug
```

A rule file that is not valid JSON stops the run with [HC-PACK-001](Error-codes#hc-pack-001), naming the file. Any other mistake leaves the rule out and lists it on the coverage page and in the log, as [When a rule is wrong](#when-a-rule-is-wrong) describes, and at `--loglevel debug` the log carries each rule's outcome. A run limited this way is kept in the trend history marked as limited, so no later run is compared with it.

## Version the pack

`manifest.json` names the pack:

```json
{ "name": "rulepack", "version": "2026.10.25-contoso.1", "minTool": "1.0.0" }
```

- `version` is printed on the report cover and stored in the trend history. Change it whenever you change the rules, so a report says which rules assessed it.
- `minTool` applies to the whole pack. A tool older than it stops with [HC-PACK-003](Error-codes#hc-pack-003). Raise it only when a rule needs a newer tool.
- `notBefore` and `expires`, both optional dates, limit when the pack may be used. Outside them the run stops with [HC-PACK-002](Error-codes#hc-pack-002).

## Share your rules

Every installation that should use your rules can download them, as it downloads the published ones:

1. Zip the pack folder, so the zip holds `manifest.json` and `Rules` at its root or inside one folder.
2. Publish the zip at an https address, such as a release asset on your own GitHub repository. Keep the asset name the same from release to release so a "latest" address keeps working.
3. Point the installations at it with `rulesUrl` in `appsettings.json`, or for one run with `--rules-url`.

See [Where rules come from](Where-rules-come-from) for the address forms and the cache.

## What a rule cannot do

Rules are evaluated in a sandbox. An expression can read the facts, the reference tables and its parameters, and nothing else: no file, no network, no reflection and no type outside an approved list. Each rule has a time budget. The worst a wrong or tampered rule can do is report something untrue, which is why the report states which pack assessed it.
