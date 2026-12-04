# Active Directory Identity Management Lab

## What I Am Building

I have set up an organisational identity environment using Windows Server 2022 and Active Directory. This lets me explore how identity management works in practice, how access should align with business needs, and how to apply security policies consistently. It also serves as the foundation for my PowerShell automation work.

<BR>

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

<BR>

## 1. Infrastructure Deployment

Installed Windows Server 2022 on Oracle VirtualBox, configured a static IP address and installed Active Directory Domain Services (AD DS) and DNS.

Promoted `IAMSTUDIO-DC01` to a domain controller for the `iamstudio.test` domain.

![Domain controller deployment](screenshots/01-domain-controller-deployment.webp)

<details>
<summary><b>View design reasoning (click to expand)</b></summary>

- Centralise identity and access management.
- Establish consistent domain security policies.
- Provide a stable network address for directory and DNS services.

</details>

<BR>

## 2. Organisational Unit Structure

Created four departmental organisational units (OUs) using Active Directory Users and Computers to organise employee accounts according to the business structure.

![Departmental OU structure](screenshots/02-departmental-ou-structure.webp)

<details>
<summary><b>View design reasoning (click to expand)</b></summary>

- Simplify employee account administration.
- Support department-specific policies and delegated administration.
- Separate disabled accounts from active employee accounts.

The Disabled OU was introduced later during the development of the leaver automation workflow.

**OUs organise identities. Security groups manage access through assigned permissions.**

</details>

<BR>

## 3. Role-Based Access Control (RBAC)

Created security groups to represent different business access requirements and assigned ten initial employee accounts to their respective groups.

| Department | Security Group | Intended Access |
|---|---|---|
| Finance | Finance-Readers | Finance read access |
| HR | HR-Admins | HR-related access |
| IT | IT-Helpdesk | IT support access |
| Marketing | Marketing-Editors | Marketing editing access |

![Finance group membership](screenshots/03-finance-group-members.webp)

<details>
<summary><b>View all group memberships and design reasoning (click to expand)</b></summary>

### HR

![HR group membership](screenshots/04-hr-group-members.webp)

### IT

![IT group membership](screenshots/05-it-group-members.webp)

### Marketing

![Marketing group membership](screenshots/06-marketing-group-members.webp)

<BR>

### Design Reasoning

- Manage access through security groups rather than individual permissions.
- Align access with business responsibilities.
- Simplify permission changes when employees move between departments.
- Reduce unnecessary access through least privilege.

The groups represent intended access roles. Permissions to actual business applications and files are outside the scope of this lab.

</details>

<BR>

## 4. Naming Conventions

| Object | Convention | Example |
|---|---|---|
| User account (automated provisioning) | firstname.lastname | ethan.reed |
| Security group | Department-Role | Finance-Readers |
| Organisational unit | Department name | Finance |
| Domain controller | Environment-ServerRole | IAMSTUDIO-DC01 |

Consistent naming makes identities easier to identify, supports access reviews and simplifies automation.

<BR>

## 5. Domain Security Policies

Configured domain-level password and account lockout policies using Group Policy Management.

### Password Policy

![Password policy](screenshots/07-password-policy.webp)

<details>
<summary><b>View password settings and design reasoning (click to expand)</b></summary>

| Setting | Configuration |
|---|---|
| Minimum password length | 14 characters |
| Password complexity | Enabled |
| Password history | 24 passwords |
| Minimum password age | 1 day |
| Maximum password age | 42 days |
| Reversible encryption | Disabled |

### Design Reasoning

Establish consistent credential requirements across the domain and reduce the use of weak passwords.

These settings were configured for lab testing and do not represent a recommended production password policy.

</details>

<BR>

### Account Lockout Policy

![Account lockout policy](screenshots/08-account-lockout-policy.webp)

<details>
<summary><b>View lockout settings and design reasoning (click to expand)</b></summary>

| Setting | Configuration |
|---|---|
| Lockout threshold | 10 invalid logon attempts |
| Lockout duration | 15 minutes |
| Reset lockout counter | 15 minutes |

### Design Reasoning

Account lockout helps limit repeated password guessing.

However, restrictive thresholds can also prevent legitimate employees from accessing their accounts. The policy needs to balance security with business availability.

</details>

<BR>

## 6. Configuration Validation

Used PowerShell to refresh Group Policy and verify the configured domain password and account lockout settings directly in Active Directory.

![Domain policy validation](screenshots/09-domain-policy-validation.webp)

<details>
<summary><b>View PowerShell commands and validation results (click to expand)</b></summary>

```powershell
gpupdate /force

Get-ADDefaultDomainPasswordPolicy
```

| Validation | Result |
|---|---|
| Group Policy update | Successful |
| Minimum password length | 14 characters confirmed |
| Password complexity | Enabled |
| Account lockout threshold | 10 attempts confirmed |
| Account lockout duration | 15 minutes confirmed |
| Lockout observation window | 15 minutes confirmed |
| Reversible encryption | Disabled |

Live account lockout behaviour was not tested as part of this validation.

</details>

<BR>

## Reflections

Building the directory manually helped me understand the distinction between organising identities and managing their access.

I also recognised that security policies involve trade-offs. An account lockout policy can protect against repeated password guessing, but it can also prevent legitimate employees from working.

Creating and managing accounts manually helped me understand why consistency in naming, directory structure and group membership matters before introducing automation.

This lab gave me the practical foundation to move from manual identity administration to automated lifecycle management.

<BR>


## Related Project

### PowerShell Identity Lifecycle Automation

Building on this Active Directory environment, I developed and tested PowerShell scripts to automate:

- Joiner provisioning
- Mover access changes
- Leaver deprovisioning
- Inactive account reporting

[Explore the PowerShell Identity Lifecycle Automation project](https://github.com/itsanitarose/PowerShell-Automation)
