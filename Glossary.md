# Glossary

| Term | Meaning |
|---|---|
| App registration | The application your organisation creates in Microsoft Entra ID for this tool. It holds the read permissions and the client secret the tool signs in with. See [App registration](App-registration) |
| Business impact | The part of a finding written for readers who do not use Intune: what the condition means for the organisation |
| Cannot see | The part of a finding that states the rule's blind spot: what it cannot observe and where it may be wrong |
| Confidence | How sure a rule can be from what Microsoft Graph exposes: High, Medium or Low. Lower confidence weighs less in the score |
| Coverage page | The last chapter of both reports, "What this assessment could not see": permissions not granted and rules not evaluated, with the reason for each |
| Domain | One of the twelve areas the rules are grouped in, such as Windows updates or Endpoint security. Each has a three letter code used in rule identifiers |
| Domain score | 100, less the scores of the findings raised in that domain, down to 0 |
| Effort | Roughly how much work a fix is: Small, Medium or Large |
| Exposure | The share of the estate a finding affects, from 0% to 100% |
| Fact | A piece of collected tenant data a rule reads, such as the update rings or the device list. A rule names the facts it needs in `requires` |
| Finding | A rule that raised: its title, ratings, evidence, remediation and blind spot |
| Finding type | Misconfiguration, MissingCapability, OperationalFailure, Hygiene, BestPractice or Manual. See [Reading the reports](Reading-the-reports#finding-types) |
| Local pack | A rules folder or zip named with `--pack` or in the Setup page, used instead of downloading the rules. It is never cached |
| Manual | A finding type for checks the tool cannot make. They are listed under Verify by hand for a person to check |
| Maturity | A five level rating read from the overall score: Initial, Developing, Defined, Managed, Optimised |
| Naming convention file | `overrides\naming.json`, or `<tenant>.naming.json` for one tenant: a pattern for each kind of object whose names HYG-012 judges. See [Naming conventions](Suppressions-and-overrides#naming-conventions) |
| Not applicable | A rule that ran and found that what it checks does not exist in this tenant. Not a gap in the assessment |
| Not evaluated | A rule that could not run, for example because a permission was missing. Listed on the coverage page |
| Overall score | The average of the domain scores, out of 100 |
| App name override | An entry in `overrides\apps.json` that says which app list entry an application Intune names is, with placeholders such as `{version}`. See [Adding your own applications](Adding-your-own-applications#telling-the-tool-which-entry-an-application-is) |
| Overrides file | The file of one tenant's suppressions and parameter changes. See [Suppressions and overrides](Suppressions-and-overrides) |
| Parameter | A value in a rule that a customer may change in the overrides file, within the range the rule declares |
| Quick win | A finding whose effort is Small. The executive report lists up to ten |
| Rule | One check: a JSON file in the rule pack holding the condition, thresholds and report text. See [Writing rules](Writing-rules) |
| Rule identifier | A rule's fixed name, such as `UPD-008`: the domain code and a number. Never reused |
| Rule pack, pack | The rules, reference tables and manifest, as a folder or a zip. Published publicly, neither signed nor encrypted |
| App list | `AppListVersion.json`, the latest version of each application, published beside the rules and used by APP-007 and APP-021. See [Where rules come from](Where-rules-come-from#the-app-list), and [Adding your own applications](Adding-your-own-applications) for your organisation's own |
| Rules address | The https address of the published rules zip, `rulesUrl` in `appsettings.json`, downloaded on every run. See [Where rules come from](Where-rules-come-from) |
| Rules cache | The last rules zip that downloaded and read cleanly, or the one the installer placed there, at `%ProgramData%\rflsystems\intuneHC\pack\rules.zip`. Used, and said to be used, when the download fails or no address is set |
| Sandbox | The restricted evaluator rules run in, with no file, network or reflection access and a time budget per rule |
| Scope filters | Options that narrow the devices a run counts: group, operating system, ownership, name, last check-in and sample |
| Severity | How much harm a condition can do: Critical, High, Medium, Low or Info |
| Support bundle | A zip of your own log files made with `intunehc support-bundle`, for you to send to whoever supports you if you choose |
| Suppression | An entry in the overrides file that stops a rule raising for one tenant, with a justification and usually an expiry date |
| Template contract | The named `HC` styles and content-control tags a Word template uses to style the reports, or the template's own styles that a report styles file beside it names. See [Reading the reports](Reading-the-reports#using-your-own-word-template) |
| Tier | A rule's priority group: 1 for security exposure and things that are broken, 2 for hygiene, 3 for refinement |
| Trend history | The run summaries kept in `trends.db`, from which the executive report says what changed since the last assessment |
| Windows build list | `windows-builds.json`, each Windows build with its name, release date and end of service, published beside the rules and used by CMP-004, DEV-006, UPD-011 and UPD-013. See [Where rules come from](Where-rules-come-from#the-windows-build-list) |
