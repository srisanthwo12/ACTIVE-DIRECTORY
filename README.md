# Active Directory & Group Policy Security Lab

A Windows Server 2019 Active Directory lab demonstrating centralized identity management, OU design, security groups, Group Policy restrictions, file sharing, NTFS permissions, and security auditing.

## Repository Structure

```text
.
├── assets/
│   └── screenshots/     # Lab screenshots and configuration evidence
├── docs/                # Detailed lab report
└── README.md            # Project overview and evidence index
```

## Lab Environment

- Windows Server 2019
- Active Directory Domain Services
- Domain: `adlab.local`
- Department OUs: `ai`, `cs`, `ds`
- CS security groups: `cs_students`, `cs_faculty`
- GPO: `CS_Restrictions`

## Architecture

```text
adlab.local
└── Departments
    ├── ai
    │   ├── computers
    │   ├── groups
    │   └── users
    ├── cs
    │   ├── computers
    │   ├── groups
    │   └── users
    └── ds
        ├── computers
        ├── groups
        └── users
```

## GPO Implementation

`CS_Restrictions` is linked to:

```text
adlab.local/Departments/cs
```

The supplied evidence shows these policies enabled:

- Prohibit access to Control Panel and PC settings
- Prevent access to the command prompt
- All Removable Storage classes: Deny all access

The GPO uses `Authenticated Users` for security filtering and has no WMI filter.

## File Resource Security

A shared `C:\Resources` directory is used for departmental resources. NTFS permissions are assigned through AD security groups, for example:

```text
User
  ↓
Department security group
  ↓
NTFS / Share permissions
  ↓
Department resource
```

This demonstrates group-based authorization rather than maintaining permissions separately for every user.

## Auditing

Windows Security auditing is demonstrated with:

- Event ID `4624` — successful logon
- Event ID `4663` — object/file-system access auditing

## Verification

```cmd
gpupdate /force
gpresult /r
gpresult /h C:\gpresult.html
```

## Evidence

Screenshots are stored in [`assets/screenshots`](assets/screenshots/):

| Evidence | Screenshot |
| --- | --- |
| Active Directory architecture — diagram 1 | ![Active Directory architecture 1](assets/screenshots/ad-architecture-1.png) |
| Active Directory architecture — diagram 2 | ![Active Directory architecture 2](assets/screenshots/ad-architecture-2.png) |
| Group Policy creation | ![Group Policy creation](assets/screenshots/group-policy-creation.png) |
| Group Policy restrictions — view 1 | ![Group Policy restrictions 1](assets/screenshots/gpo-restrictions-1.png) |
| Group Policy restrictions — view 2 | ![Group Policy restrictions 2](assets/screenshots/gpo-restrictions-2.png) |
| Group Policy restrictions — view 3 | ![Group Policy restrictions 3](assets/screenshots/gpo-restrictions-3.png) |
| Control Panel restriction | ![Control Panel restriction](assets/screenshots/disable-control-panel.png) |
| Command Prompt restriction | ![Command Prompt restriction](assets/screenshots/disable-command-prompt.png) |
| Removable Storage restriction | ![Removable Storage restriction](assets/screenshots/disable-removable-storage.png) |
| Resource permissions | ![Resource permissions](assets/screenshots/resource-permissions.png) |
| Resource sharing | ![Resource sharing](assets/screenshots/resource-sharing.png) |
| Event ID 4624 — logon | ![Event ID 4624 logon](assets/screenshots/event-4624-logon.png) |
| Event ID 4663 — event details | ![Event ID 4663 details](assets/screenshots/event-4663-details.png) |

## Documentation

Detailed implementation and evidence documentation: [Active Directory Group Policy Lab report](docs/Active_Directory_Group_Policy_Lab.docx).

## Skills Demonstrated

- Active Directory / AD DS
- Organizational Units
- Security Groups
- Group Policy
- NTFS permissions
- SMB/file sharing
- Windows security auditing
- Event Viewer
- Centralized access control
