# App registration

The tool signs in to your tenant as an application, with an app registration that you create, own and can delete at any time. It never asks for a user's credentials and holds no access of its own.

You need:

- an administrator who can register applications, and
- an administrator who can grant tenant-wide consent to Microsoft Graph application permissions, such as a Privileged Role Administrator or a Global Administrator.

## Create the registration

1. Sign in to the Microsoft Entra admin centre, `https://entra.microsoft.com`, and open **App registrations**.
2. Select **New registration**.
3. Name it so its owner is obvious later, for example `Intune HealthCheck`.
4. Under **Supported account types**, choose **Single tenant only**.
5. Leave **Redirect URI** empty. The tool signs in as the application, with no user and no browser.
6. Select **Register**, and copy the **Application (client) ID** from the overview. This is the client ID the tool asks for.

Microsoft's own walkthrough is [Register an application in Microsoft Entra ID](https://learn.microsoft.com/entra/identity-platform/quickstart-register-app).

## Add the permissions

1. In the registration, open **API permissions** and select **Add a permission**.
2. Choose **Microsoft Graph**, then **Application permissions**, not delegated permissions.
3. Search for and tick each permission in the table below, then select **Add permissions**.
4. Select **Grant admin consent for** your organisation, and confirm. Each permission's status changes to granted.
5. Remove **User.Read**, the delegated permission a new registration starts with, if you want the list to hold only what the tool uses. The tool does not use it.

| Permission | What it unlocks |
|---|---|
| `DeviceManagementConfiguration.Read.All` | Configuration profiles, Settings Catalog, compliance policies, endpoint security policies and baselines, update policies, assignment filters |
| `DeviceManagementManagedDevices.Read.All` | The basic device list: name, operating system build, last check-in, compliance state, ownership, primary user, device category, and the categories the tenant defined |
| `DeviceManagementApps.Read.All` | Apps, assignments, install summaries, app protection and configuration policies |
| `DeviceManagementScripts.Read.All` | Platform scripts and remediations with run summaries, and custom compliance scripts |
| `DeviceManagementRBAC.Read.All` | Intune roles, role assignments, scope tags, multi-admin approval policies |
| `DeviceManagementServiceConfig.Read.All` | Enrolment restrictions and limits, Enrollment Status Page, Windows Hello for Business, Autopilot profiles and devices, notifications, terms, tenant settings, cleanup rules, branding |
| `Device.Read.All` | Entra device objects for join type, activity and duplicates, and machines holding a directory identity with no Intune record |
| `Group.Read.All` | Group names, types, dynamic rules and members for assignment resolution |
| `Organization.Read.All` | Tenant name, verified domains, subscribed licences |
| `RoleManagement.Read.Directory` | Entra role assignments and PIM eligibility |
| `Application.Read.All` | Applications holding Graph permissions, and which of those permissions can change Intune |
| `Policy.Read.All` | Conditional Access, MDM enrolment scope and URLs, Entra device registration settings, default user permissions such as reading BitLocker keys |

Every one of them is a read permission.

The [Rule catalogue](Rule-catalogue) names the facts each rule needs, so you can see which checks a missing permission costs. Microsoft describes each permission in the [Microsoft Graph permissions reference](https://learn.microsoft.com/graph/permissions-reference).

### Every permission is optional

A permission you leave out is not an error. The rules that need it are skipped, the run carries on, and the report's coverage page, **What this assessment could not see**, lists every rule that was not evaluated and why. A report built on very few permissions is thin, and `intunehc check-permissions` says so when a third or fewer are granted.

Earlier versions also asked for `User.Read.All` and `WindowsUpdates.ReadWrite.All`. Nothing the tool reads needs either, so it no longer asks for them or checks them, and you can remove them from a registration made for an earlier version.

### The three actions that are posts

The tool reads with GET requests, with three exceptions, all Intune actions that return a report and change nothing in the tenant:

| Action | Permission | Why |
|---|---|---|
| `evaluateAssignmentFilter` | `DeviceManagementConfiguration.Read.All` | Counts the devices an assignment filter matches, so a filter that matches no device can be reported |
| `reports/getAppsInstallSummaryReport` | `DeviceManagementApps.Read.All` | Reads per-application install counts, which Intune no longer offers through a GET. The request body is fixed in the tool and carries nothing about your tenant |
| `reports/getConfigurationPolicyNonComplianceSummaryReport` | `DeviceManagementConfiguration.Read.All` | Reads Intune's assignment failures report: for each Settings Catalog profile, endpoint security policy and security baseline, how many devices succeeded, errored, failed, conflicted, did not apply or are pending, so CFG-004 can report a policy failing on a significant share of devices. The request body is fixed in the tool, its columns, its filter and the page position only, and carries nothing about your tenant. No permission beyond the one the tool already asks for |

No other post is made.

### Application permissions ignore scope tags

Intune scope tags limit what a delegated administrator sees in the console. They do not limit an application permission: the tool reads the whole tenant, whatever delegation you have built. If that matters to your organisation, decide who may hold the client secret accordingly.

## Create a client secret

1. In the registration, open **Certificates & secrets**, **Client secrets**, and select **New client secret**.
2. Give it a description and an expiry. A short expiry, matched to how often you assess the tenant, limits the harm of a leaked secret.
3. Select **Add**, then copy the **Value** at once. It is shown only this once. The **Secret ID** beside it is not the secret.

Treat the value like a password. Anyone who holds it, with the client ID, can read everything the permissions above allow.

### When the secret expires

A run with an expired secret stops with [HC-COL-002](Error-codes#hc-col-002) and the message `The client secret has expired. Create a new one on the app registration.` Create a new secret, then:

- in the interface, type it into **Client secret** on Setup; the next run or permission check saves it in place of the old one;
- on the command line, pass it as before, or update the `INTUNEHC_CLIENT_SECRET` variable your scheduled task uses.

Delete the old secret from the registration once nothing uses it.

## Or use a certificate

A certificate can take the place of the secret. The tool reads it, with its private key, from your own personal certificate store on the computer that runs the assessment: the store `certmgr.msc` shows as **Personal**. The computer's own store is not read, because using its private keys usually needs an administrator.

1. Create a certificate in your personal store and export its public part:

   ```powershell
   $cert = New-SelfSignedCertificate -Subject 'CN=Intune HealthCheck' -CertStoreLocation 'Cert:\CurrentUser\My' `
       -KeyAlgorithm RSA -KeyLength 2048 -KeySpec Signature -KeyExportPolicy NonExportable `
       -NotAfter (Get-Date).AddMonths(12)
   Export-Certificate -Cert $cert -FilePath .\healthcheck.cer | Out-Null
   $cert.Thumbprint
   ```

   A certificate you already hold as a `.pfx` file works too: import it into **Current User**, **Personal**, with its private key.
2. In the registration, open **Certificates & secrets**, **Certificates**, select **Upload certificate**, and choose `healthcheck.cer`. Only the public part leaves your computer.
3. Give the tool the thumbprint instead of a secret: in **Certificate thumbprint** on Setup, or with `--certificate-thumbprint`. The spaces Windows shows between the pairs are fine.

Give one or the other. On Setup the secret box is closed while a thumbprint is typed, and the thumbprint box while a secret is. On the command line a secret and a thumbprint together are refused, whether each was typed or came from `INTUNEHC_CLIENT_SECRET` and `INTUNEHC_CERTIFICATE_THUMBPRINT`.

A certificate that is not in your personal store, has no private key or has expired stops the run with [HC-COL-002](Error-codes#hc-col-002) and says which. When it expires, create a new one, upload it, and give the tool its thumbprint.

## Create it with PowerShell

The same registration can be made with the Microsoft Graph PowerShell module. Run it as an administrator who can grant tenant-wide consent, and copy the secret it prints.

```powershell
Connect-MgGraph -Scopes 'Application.ReadWrite.All', 'AppRoleAssignment.ReadWrite.All'

$names = @(
    'DeviceManagementConfiguration.Read.All', 'DeviceManagementManagedDevices.Read.All',
    'DeviceManagementApps.Read.All', 'DeviceManagementScripts.Read.All',
    'DeviceManagementRBAC.Read.All', 'DeviceManagementServiceConfig.Read.All',
    'Device.Read.All', 'Group.Read.All', 'Organization.Read.All',
    'RoleManagement.Read.Directory', 'Application.Read.All', 'Policy.Read.All'
)

# Microsoft Graph's own service principal holds the permissions, as application roles.
$graph = Get-MgServicePrincipal -Filter "appId eq '00000003-0000-0000-c000-000000000000'"
$roles = $graph.AppRoles | Where-Object { $_.Value -in $names -and $_.AllowedMemberTypes -contains 'Application' }

$app = New-MgApplication -DisplayName 'Intune HealthCheck' -SignInAudience 'AzureADMyOrg' -RequiredResourceAccess @{
    ResourceAppId  = $graph.AppId
    ResourceAccess = @($roles | ForEach-Object { @{ Id = $_.Id; Type = 'Role' } })
}
$principal = New-MgServicePrincipal -AppId $app.AppId

# Granting each role to the new service principal is the admin consent.
foreach ($role in $roles) {
    New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $principal.Id `
        -PrincipalId $principal.Id -ResourceId $graph.Id -AppRoleId $role.Id | Out-Null
}

$secret = Add-MgApplicationPassword -ApplicationId $app.Id -PasswordCredential @{
    DisplayName = 'Intune HealthCheck'
    EndDateTime = (Get-Date).AddMonths(6)
}

"Client ID:     $($app.AppId)"
"Client secret: $($secret.SecretText)"
```

`$names` is the twelve permissions in the table. Each is optional, so one left out of it costs only the rules that need it.

## Check the permissions

Before the first run, confirm what the tool can see:

- In the interface, fill in **Tenant name**, **Client ID** and **Client secret**, or **Certificate thumbprint**, on Setup and select **Check permissions**. Each permission is listed as `Granted` or `Missing`, with what it unlocks.
- On the command line, run `intunehc check-permissions --tenant contoso.com --client-id <client ID>` and type the secret when asked. See [Command line](Command-line#check-permissions).

The check probes each of the twelve permissions once, with one small read, and lists each once. It does not download the rules or assess anything.

A tenant that will not issue a token at all stops the check with [HC-COL-002](Error-codes#hc-col-002) and a message naming the cause, such as a wrong client ID or a mistyped tenant name, rather than reporting every permission as missing.
