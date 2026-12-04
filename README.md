# Active Directory Identity Management Lab

## What I Am Building

I have set up an organisational identity environment using Windows Server 2022 and Active Directory. This lets me explore how identity management works in practice, how access should align with business needs and how to apply security policies consistently.

It also serves as the foundation for my PowerShell automation work.

## Business Scenario

A simulated organisation with four departments, where employee access is determined by business roles and responsibilities.

```mermaid
flowchart TD
    A["Organisation<br/>iamstudio.test"] --> B[Finance]
    A --> C[HR]
    A --> D[IT]
    A --> E[Marketing]

    B --> F[Finance-Readers]
    C --> G[HR-Admins]
    D --> H[IT-Helpdesk]
    E --> I[Marketing-Editors]
```

## 1. Infrastructure Deployment

Installed Windows Server 2022 on Oracle VirtualBox, configured a static IP address and installed Active Directory Domain Services (AD DS) and DNS.

Promoted `IAMSTUDIO-DC01` to a domain controller for the `iamstudio.test` domain, creating a central environment for managing identities and security policies.

![Domain controller deployment](screenshoots/01-domain-controller-deployment.png)

<BR>

## 2. Organisational Unit Structure

Created four departmental organisational units (OUs) using Active Directory Users and Computers.

This structure simplifies account administration and supports department-specific policies and delegated administration.

![Departmental OU structure](screenshoots/02-departmental-ou-structure.png)

A dedicated Disabled OU was introduced later during the development of the leaver automation workflow.

<BR>

## 3. Role-Based Access Control (RBAC)

Created four security groups and assigned ten initial employee accounts according to their business responsibilities.

Managing access through groups makes it easier to assign, review and remove permissions as employees change roles.

| Department | Security Group | Intended Access |
|---|---|---|
| Finance | Finance-Readers | Finance read access |
| HR | HR-Admins | HR-related access |
| IT | IT-Helpdesk | IT support access |
| Marketing | Marketing-Editors | Marketing editing access |

<BR>

### Finance-Readers

![Finance group membership](screenshoots/03-finance-group-members.png)

<details>
<summary><b>View remaining group memberships (click to expand)</b></summary>

### HR-Admins

![HR group membership](screenshoots/04-hr-group-members.png)

### IT-Helpdesk

![IT group membership](screenshoots/05-it-group-members.png)

### Marketing-Editors

![Marketing group membership](screenshoots/06-marketing-group-members.png)

</details>

The groups represent intended access roles. Permissions to actual business applications and files are outside the scope of this lab.

<BR>

## 4. Naming Conventions

| Object | Convention | Example |
|---|---|---|
| User account (automated provisioning) | firstname.lastname | ethan.reed |
| Security group | Department-Role | Finance-Readers |
| Organisational unit | Department name | Finance |
| Domain controller | Environment-ServerRoleNumber | IAMSTUDIO-DC01 |

Consistent naming makes identities easier to identify, supports access reviews and simplifies automation.

<BR>

## 5. Domain Security Policies

Configured domain-level password and account lockout policies using Group Policy Management.

### Password Policy

Established consistent password requirements across the domain to reduce the use of weak credentials.

![Password policy](screenshoots/07-password-policy.png)

| Setting | Configuration |
|---|---|
| Minimum password length | 14 characters |
| Password complexity | Enabled |
| Password history | 24 passwords |
| Minimum password age | 1 day |
| Maximum password age | 42 days |
| Reversible encryption | Disabled |

These settings were configured for lab testing and do not represent a recommended production password policy.

<BR>

### Account Lockout Policy

Configured account lockout to limit repeated password guessing while considering the impact on legitimate users.

![Account lockout policy](screenshoots/08-account-lockout-policy.png)

| Setting | Configuration |
|---|---|
| Lockout threshold | 10 invalid logon attempts |
| Lockout duration | 15 minutes |
| Reset lockout counter | 15 minutes |

<BR>

## 6. Configuration Validation

Used PowerShell to refresh Group Policy and verify the configured domain password and account lockout settings directly in Active Directory.

```powershell
gpupdate /force

Get-ADDefaultDomainPasswordPolicy
```

![Domain policy validation](screenshoots/09-domain-policy-validation.png)

The returned settings matched the intended configuration.



<BR>

## Reflections



I found setting up Active Directory quite straightforward. Most of the difficulties I had were actually with the virtual environment. It was great to put what I had learned into practice and really understand how Active Directory works compared to Microsoft Entra ID especially how it is structured around domains. Doing everything manually also showed me just how much careful work is involved.Attention for detail is imperative. Having built and verified the environment, I was ready to move on to PowerShell automation.

<BR>

## Related Project

### PowerShell Identity Lifecycle Automation

Building on this Active Directory environment, I developed and tested PowerShell scripts to automate:

- Joiner provisioning
- Mover access changes
- Leaver deprovisioning
- Inactive account reporting

[Explore the PowerShell Identity Lifecycle Automation project](https://github.com/itsanitarose/PowerShell-Automation)
