# Intune HealthCheck

Intune HealthCheck assesses a Microsoft Intune and Entra ID tenant that manages Windows devices, and writes two Word reports on the computer that runs it:

- **Executive report**, for leadership: the score, the maturity level, what matters most, quick wins and a 90 day plan.
- **Technical findings**, for engineers: every finding with its evidence, the business impact, the remediation steps and what the check could not see.

Each report can also create a PDF version.

The tool is free. It has no licence, no vendor server and no telemetry. It reads your tenant through Microsoft Graph with an app registration that you create and own, using read-only permissions, and evaluates around 225 rules in memory on your workstation. Tenant data is never written to disk and never leaves your environment.

## Start here

![Getting started in five steps: install the tool, register the app in your tenant with read permissions and admin consent, check the permissions, run the assessment, and read the reports; then suppress the findings you accept and run again.](images/getting-started.svg)

1. [Install the tool](Installing) on a Windows 11 workstation.
2. [Create the app registration](App-registration) in your tenant and grant it the read permissions.
3. Check the permissions, from the Setup page of the [interface](Using-the-interface) or with [`intunehc check-permissions`](Command-line#check-permissions).
4. Run the assessment, from the [interface](Using-the-interface) or with [`intunehc run`](Command-line#run).
5. [Read the reports](Reading-the-reports), and [suppress the findings you accept](Suppressions-and-overrides).

## Two ways to run it

| | Interface | Command line |
|---|---|---|
| Program | `IntuneHealthCheck.exe`, from the Start menu | `intunehc.exe`, on the system path |
| Best for | An assessment run by hand, and reviewing the findings afterwards | Scripts, scheduled runs and machines without a desktop session |
| Remembers its setup | Yes, encrypted on the computer it runs on | No, every value is given on every run |

## What a run does

Every run, from the interface or the command line, takes the same eight steps. Steps 4 to 6 hold your tenant's data in memory only, and nothing about the run is sent anywhere.

![What a run does: get the rules, sign in with your app registration, check the permissions, read the tenant from Graph into memory, evaluate each rule in a sandbox, score, write the Word and PDF reports, and record the trend in trends.db.](images/run.svg)

If no rules can be found, or sign-in fails, the run stops with an [error code](Error-codes). A missing permission does not stop it: the rules that need it are skipped and listed on the report's coverage page.

## What the tool never does

- It never changes your tenant. It asks for read permissions only, and the three actions it posts to Intune return reports without changing anything.
- It never writes tenant data to disk. What it reads is held in memory for the run and released at the end; only the reports you asked for are written.
- It never sends anything about your tenant or your run anywhere. Besides Microsoft sign-in and Graph, its only network requests are downloads of the published rules, app version list, and the Windows build list, each list only when you have not named a copy of your own.

[Privacy and security](Privacy-and-security) lists every file the tool writes and every address it calls.

## Where to go next

- [Where rules come from](Where-rules-come-from), for networks that cannot reach GitHub.
- [Adding your own applications](Adding-your-own-applications), so that APP-007 and APP-021 also compare the applications your organisation builds or buys for itself.
- [Rule catalogue](Rule-catalogue), for every check the tool makes.
- [Writing rules](Writing-rules), to change a rule or add one of your own.
- [Troubleshooting](Troubleshooting) and [Error codes](Error-codes), when a run does not go as expected.
