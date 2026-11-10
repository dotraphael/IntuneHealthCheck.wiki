# Reading the reports

Every run writes two Word documents from the same findings, so the executive summary never disagrees with the technical detail.

| File | Written for |
|---|---|
| `Executive report.docx` | Leadership and service owners. Scores, the findings that matter most, quick wins and a 90 day plan. |
| `Technical findings.docx` | The engineers who will fix things. Every finding with its evidence, remediation steps and blind spots. |

A PDF of each can be written beside it. Turn the PDF off with `--no-pdf` on the console or the "Also produce a PDF" switch in Settings.

## Where the reports go

| Shell | Default | To choose |
|---|---|---|
| Console | A new folder per run, `IntuneHC\<tenant> <yyyy-MM-dd HHmm>` on your Desktop, stamped in UTC. Without a Desktop folder, under your user profile instead. | `--output <folder>` |
| Interface | The "Report folder" on the Setup page, which starts as `IntuneHC\{TenantName} {Date} {Time}` on your Desktop: a new folder per run, named in this computer's local time and regional format | The field, or its Browse button |

The folder you name may carry three placeholders, in any letter case, filled in as the run starts:

| Placeholder | Becomes |
|---|---|
| `{TenantName}` | The tenant name as you typed it |
| `{Date}` | This computer's date in its short regional format |
| `{Time}` | This computer's time in its short regional format |

Characters Windows does not allow in a folder name become `-`, so `27/10/2026` becomes `27-10-2026` and `21:03` becomes `21-03`. Any other name in braces stops the run before it starts. For example `C:\Reports\{TenantName} {Date} {Time}`.

> **Warning.** The file names are fixed. A folder without placeholders, such as one picked with the interface's Browse button, is written into directly, so the next run replaces the previous run's reports. Use placeholders, or move the reports, if you want to keep both.

## Executive report

Every chapter starts on a new page.

| Chapter | What it holds |
|---|---|
| Contents | The table of contents |
| Summary | The overall score and maturity, findings counted by severity, and the three findings that matter most |
| Scope and limitations | How many devices were analysed against the tenant's total, the scope, and how many permissions were granted |
| Scores | The overall score and a score for each domain assessed |
| What matters most | The ten highest scoring findings, with severity and the share of devices affected |
| Quick wins | Up to ten findings whose effort is Small, highest score first |
| A 90 day plan | The fifteen highest scoring findings in three groups of five: First 30 days, Days 31 to 60, Days 61 to 90 |
| Since the last assessment | Only from the second run against a tenant: the score movement, up to five earlier runs, and the findings resolved and new since the last run |
| Permissions granted | Every permission, whether it was granted, and what it unlocks |
| What this assessment could not see | The coverage page: permissions not granted, rules not evaluated and why |

## Technical findings

| Chapter | What it holds |
|---|---|
| Contents, Summary, Scope and limitations | As in the executive report |
| One chapter per domain | Only domains with findings. Opens with the finding count and domain score, then one finding card per finding, in identifier order |
| Verify by hand | Only when the pack has manual items: checks this tool cannot make, for a person to verify |
| Suppressed findings | Only when something is suppressed: each suppressed rule and its justification |
| Parameter overrides | Only when the overrides file changes a parameter: rule, parameter, value, and whether the run applied it, with the reason when it did not |
| Permissions granted | As in the executive report |
| What this assessment could not see | As in the executive report |

## A finding card

Each finding in the technical report reads the same way:

1. **Heading**: the rule identifier and the finding title, such as `UPD-008 2 update rings enforce updates too slowly`. The heading's style carries the severity, so a template can colour it.
2. **One line of ratings**: `Severity High, confidence High, effort Small, 2 affected, 40% of the estate.`
3. **Business impact**: what this means for the organisation, written for readers who do not use Intune.
4. **Technical detail**, where the rule has it.
5. **Evidence table**: the objects that raised the finding. A table is cut at the rule's row limit, 25 for most rules.
6. **Remediation**: numbered steps.
7. **What this check cannot see**: the rule's own blind spot, stated plainly.
8. **Supports**: control references, such as `CE:user-access-control`, by scheme and identifier.
9. **Related findings**: other findings in this report that the rule names as related.

> **Note.** A shortened evidence table says "This table was shortened to the rule's row limit. The full list is in the Intune or Entra admin centre." The tool writes the reports and nothing else, so the admin centre is where to see every object the finding describes.

## Ratings

| Rating | Values | Meaning |
|---|---|---|
| Severity | Critical, High, Medium, Low, Info | How much harm the condition can do |
| Confidence | High, Medium, Low | How sure the rule can be from what Microsoft Graph exposes. Lower confidence weighs less in the score |
| Effort | Small, Medium, Large | Roughly how much work the fix is. Small is the quick wins |
| Exposure | 0% to 100% | The share of the estate affected, worked out by each rule: usually devices reached over Windows devices. A tenant-wide setting counts as the whole estate |
| Affected | A count | How many objects matched, which is the number of evidence rows before any cut |

## Finding types

Every rule declares a type.

| Type | Meaning |
|---|---|
| Misconfiguration | Configured, but configured wrongly |
| MissingCapability | A control that should exist does not |
| OperationalFailure | Configured correctly but failing in practice |
| Hygiene | Unused, stale or orphaned objects |
| BestPractice | Works, but diverges from what good looks like |
| Manual | The tool cannot see this, so it is listed under Verify by hand for a person to check |

## How the score is worked out

The weights and thresholds come from the rule pack's `scoring.json`, so a new rule pack can change them. The figures here are the ones the published rule pack carries.

![How the score is worked out: each finding scores its severity weight times its exposure factor, 0.4 plus 0.6 times the share of devices affected, times its confidence weight. Each domain starts at 100 and loses the scores of its findings, never going below 0. The overall score is the average of the domain scores, and its band is the maturity level: Initial below 40, Developing from 40, Defined from 60, Managed from 75 and Optimised from 90.](images/scoring.svg)

**A finding** scores its severity weight, scaled by its exposure and by its confidence:

```text
finding score = severity weight x (0.4 + 0.6 x exposure) x confidence weight
```

| Severity | Weight |
|---|---|
| Critical | 40 |
| High | 20 |
| Medium | 8 |
| Low | 3 |
| Info | 0 |

| Confidence | Weight |
|---|---|
| High | 1.0 |
| Medium | 0.7 |
| Low | 0.4 |

Four tenths of the weight applies whatever the exposure, so a critical finding on one device still counts. A rule written without an exposure has an exposure of 0 and scores exactly that share; every rule in the published pack works one out.

**A domain** starts at 100 and loses the score of every finding raised in it, down to 0. A domain where no rule could be evaluated at all has no score and reads "not evaluated", rather than a perfect 100.

**The overall score** is the average of the domain scores, out of 100. Higher is better.

**Maturity** is read from the overall score:

| Maturity | Overall score |
|---|---|
| Optimised | 90 and above |
| Managed | 75 to below 90 |
| Defined | 60 to below 75 |
| Developing | 40 to below 60 |
| Initial | Below 40 |

Scores are shown to one decimal place.

> **Note.** If you run your own copy of the rules, its `scoring.json` sets these weights and thresholds. A weight or threshold the file leaves out keeps the tool's own default, and a file the tool cannot read stops the run with [HC-PACK-001](Error-codes#hc-pack-001). See [Writing rules](Writing-rules#the-pack-layout).

## Trend history

After each run the tool writes a summary to `trends.db` on the computer it runs on: the tenant ID and display name, the run time, tool and pack versions, whether a scope narrowed the run, whether the run was limited to chosen rules, device count, scores, and for each raised rule its identifier, severity, count, exposure and score. Nothing else; see [Privacy and security](Privacy-and-security#the-trend-file).

From the second run against the same tenant, the executive report gains **Since the last assessment**: the overall score and its movement since the previous run, a table of up to five earlier runs, the rules resolved since then, named by identifier because their titles were never stored, and the findings that are new.

The console's `--no-trends` neither reads nor writes the trend file for that run, so its report has no trend chapter. The interface always keeps trend history.

A run limited to chosen rules, with **Rules to assess** on Setup or `--rules`, is compared with no earlier run, because every rule it left out would look resolved, so its report has no trend chapter either. It is still written to the trend file, marked as limited, and no later run is compared with it. Its cover and its scope page name the rules it assessed and say that the scores cover those rules alone.

## The coverage page

"What this assessment could not see" is where the report is honest about its gaps. It lists:

- the permissions that were not granted, whose rules could not be evaluated;
- **Rules not evaluated**: each rule that could not run at all, with the reason, such as a fact that was unavailable because a permission or endpoint was missing, a rule this tool version is too old for, an expression that failed, or a rule file the tool could not read;
- a count of rules that ran and found they do not apply to this tenant, which is not a gap.

Read this page before taking the score at face value. A tenant that granted few permissions can score well simply because little was checked. See [App registration](App-registration) for the permissions.

## Dates, numbers and language

- Every time in a report is UTC and is labelled UTC.
- Dates use `dd/MM/yyyy HH:mm` by default. On the console, `--date-format` takes any .NET date and time format string, such as `yyyy-MM-dd HH:mm`. A format .NET cannot use is refused before the run starts.
- `--culture`, such as `en-US`, sets how numbers and dates are formatted. Report text is in English whatever the culture.
- The interface uses the defaults and this computer's culture.

## Using your own Word template

Name a `.dotx` or `.docx` with `--template` or in the "Word template" field on Setup. The tool copies it, never writes to your file, and writes the report into the copy, after whatever the template already holds.

- **Its contents.** A table of contents in the template is the report's contents; the report adds no second one.
- **Its last page.** Empty paragraphs at the end of the template are removed. If the template then ends on an empty page, after a page break or a section break, the first chapter starts on that page rather than leaving it blank; every later chapter starts a page of its own.
- **Its headings.** Chapter and section headings use the template's own Heading 1, Heading 2 and Heading 3, whatever language your Word is in.
- **Its document properties.** See [Document properties](#document-properties).

### Styles

The report is written only through these style names. Define them in your template to control the whole appearance, or name your template's own styles in a [report styles file](#naming-your-own-styles).

| Style | Used for | Falls back to |
|---|---|---|
| `HC Title` | Report title on the built-in cover | Title |
| `HC Subtitle` | Tenant name on the built-in cover | Subtitle |
| Heading 1, Heading 2, Heading 3 | Chapter and section headings: Word's own heading styles, so style them as you would in any document | Word's own, added to the report when your template has never used them |
| TOC Heading | The "Contents" title: Word's own style for it, based on Heading 1 but left out of the contents | Word's own TOC Heading, added to the report and based on your Heading 1 |
| `HC Finding Subheading` | "Remediation" inside a finding card | Heading 4 |
| `HC Body` | Paragraphs | Normal |
| `HC Bullet`, `HC Numbered` | Lists | List Paragraph |
| `HC Table`, `HC Table Header` | The text in table cells | Normal |
| `HC Finding Critical`, `HC Finding High`, `HC Finding Medium`, `HC Finding Low`, `HC Finding Info` | The heading of a finding card, by severity | Heading 3 |
| `HC Caption` | Rating lines, captions, cannot-see and supports lines | Caption |
| `HC Code` | Code | Normal |

An `HC` style your template does not define falls back to the Word built-in in the last column, and the log says which: `Neither the template nor Word has a style named 'HC Finding High', used for 'findingHigh', so the closest Word style is used instead.` Word's built-in styles are found whatever language your Word is in.

Tables have no table style unless a [report styles file](#naming-your-own-styles) names one for `tableStyle`: the report draws plain single borders round every cell.

### Naming your own styles

If your template already has styles of its own, such as a house body text style, you do not need to copy them into the `HC` names. Put a report styles file beside the template instead, in the same folder and named after it: `house.styles.json` beside `house.dotx`. The tool reads it whenever it uses that template; there is nothing to switch on.

The file names, for each part of the report, the style to write it in, by its name as Word shows it in the Styles pane. This one lists every part. Each is at its default, so it changes nothing, except `tableStyle`, which has no default and here writes every table in Word's Grid Table 4 - Accent 5; leave it out to keep the report's own borders. Copy the file and replace the names you want to change:

```json
{
  "styles": {
    "title": "HC Title",
    "subtitle": "HC Subtitle",
    "heading1": "heading 1",
    "heading2": "heading 2",
    "heading3": "heading 3",
    "findingSubheading": "HC Finding Subheading",
    "body": "HC Body",
    "bullet": "HC Bullet",
    "numbered": "HC Numbered",
    "table": "HC Table",
    "tableHeader": "HC Table Header",
    "tableStyle": "Grid Table 4 - Accent 5",
    "findingCritical": "HC Finding Critical",
    "findingHigh": "HC Finding High",
    "findingMedium": "HC Finding Medium",
    "findingLow": "HC Finding Low",
    "findingInfo": "HC Finding Info",
    "caption": "HC Caption",
    "code": "HC Code",
    "contentsTitle": "TOC Heading"
  }
}
```

Each value shown is the style that part is written in now, from [Styles](#styles), so `body` is what HC Body is used for and `contentsTitle` is the "Contents" title. Leave out any part you are happy with: it keeps its default. A file with only `"body": "House Body"` in it writes paragraphs in House Body and everything else as before. For Word's own styles, the English name, such as `Heading 1` or `Normal`, works whatever language your Word is in, and so does the name Word shows with a hyphen, such as `Grid Table 4 - Accent 5`.

Each part takes the kind of style it can use:

- **Text.** Every part in the example takes a paragraph style. It also takes a character style, such as Intense Emphasis: the text is then written in your Normal paragraph style with the character style over it. A heading given a character style is no longer a heading, so the contents leaves it out.
- **Tables.** Add `"tableStyle"` with a table style, such as `"tableStyle": "Grid Table 4 - Accent 5"`, to write every table in it, with the header row in the style's header row look and banded rows. The table style then draws the borders. `table` and `tableHeader` still style the text inside the cells, so set them to `Normal` if the table style should decide that too. A table style named for `table` is refused with a warning that points at `tableStyle`.

What happens when something is not right, and what the log says:

- **Any style Word offers.** Your template's own styles and every Word built-in style can be named, whether or not your template has used it yet. A built-in it has never used is added from Word's own definition, as Word adds it the first time you apply it, and the log says so.
- **A style neither your template nor Word has.** The part falls back to the Word built-in in the last column of [Styles](#styles), or a table to the report's own borders, and the log says `Neither the template nor Word has a style named 'House Body', used for 'body', so the closest Word style is used instead.` Every style the file names is checked before the report is written, so the warning appears even for a part this report does not use. Check the spelling against the Styles pane.
- **A style of the wrong kind.** A table style for text, or a paragraph style for `tableStyle`, falls back as a missing style does, with a warning naming its kind.
- **A mistake in the file.** It never stops the run. A file that is not valid JSON, or has no `styles` in it, is ignored with a warning naming the file. A part the report does not have, or one given no style name, is ignored with a warning naming it, and the rest of the file still applies.
- **What was used.** The log names the template, `The Technical report is written on the template house.dotx.`, then the styles file, `Read <n> report styles from house.styles.json.`, or `There is no house.styles.json beside the template, so every element keeps its default style.`, and once the report is written, every part it wrote and the style it was written in: `The Technical report used these styles: heading1 'House Chapter', body 'House Body', caption 'Intense Emphasis' over Normal, tableStyle 'Grid Table 4 Accent 5'.`

The file is only read beside a template you named. Without a template, or when the one you named cannot be found, the built-in template is used with its own styles.

### Content controls

If your template carries content controls with these tags, the tool fills them and does not write its own cover:

| Tag | Filled with |
|---|---|
| `TenantName` | The tenant name |
| `ReportTitle` | `Intune health check, executive report` or `Intune health check, technical findings` |
| `RunDate` | The run time in the chosen date format, followed by UTC |
| `ToolVersion` | The tool version |
| `PackVersion` | The rule pack version, with the cached copy reason when there is one |
| `ScopeSummary` | The scope, or empty for the whole tenant |
| `PreparedFor` | The tenant name |

### Document properties

Word's document properties are filled in for the report, and wherever your template shows one, through Insert, Quick Parts, Document Property, a cover page, or a field, it shows the report's value:

| Property | Becomes |
|---|---|
| Title | `Intune health check, executive report` or `Intune health check, technical findings` |
| Subject | The tenant name |
| Author | Left as your template has it |
| Publish Date, and the `DATE`, `TIME`, `CREATEDATE` and `SAVEDATE` fields | The run time, in the format the control or field asks for, followed by UTC where it shows a time of day |

`DATE` and `TIME` are locked at the run time, so the report keeps its date when it is opened later. A template whose body shows any of these is taken to carry its own cover, and the tool writes none.

### When the template is missing

A template path that does not exist is not an error: the log says `The template could not be found, so the default template was used instead.` and the report uses the built-in template. Check the log if your styling did not appear.
