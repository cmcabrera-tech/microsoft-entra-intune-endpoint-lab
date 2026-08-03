# Microsoft Entra ID & Microsoft Intune Endpoint Management Lab

![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Windows Client](https://img.shields.io/badge/Windows%2011-Pro-0078D4?logo=windows11&logoColor=white)
![Hypervisor](https://img.shields.io/badge/Hyper--V-Lab-5C2D91?logo=microsoft&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Identity%20Management-0078D4?logo=microsoftazure&logoColor=white)
![Microsoft Intune](https://img.shields.io/badge/Microsoft%20Intune-Endpoint%20Management-0078D4?logo=microsoftintune&logoColor=white)
![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-Cloud%20Services-D83B01?logo=microsoft365&logoColor=white)
![Microsoft Defender](https://img.shields.io/badge/Microsoft%20Defender-Endpoint%20Security-00A4EF?logo=microsoftdefender&logoColor=white)
![Conditional Access](https://img.shields.io/badge/Conditional%20Access-Security-5C2D91?logo=microsoftentra&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?logo=powershell&logoColor=white)

## Overview

This project demonstrates the deployment and management of a cloud-managed Windows 11 corporate endpoint using Microsoft Entra ID and Microsoft Intune.

The lab simulates a small organization that centrally manages employee identities, corporate devices, security configurations, compliance requirements, applications, Windows updates, and access policies through Microsoft cloud services.

A Windows 11 virtual machine named `CLOUDCLIENT01` was created in Hyper-V, joined to Microsoft Entra ID, automatically enrolled in Microsoft Intune, and assigned to a simulated employee account.

## Portfolio Integration

This lab extends the infrastructure implemented in my previous portfolio projects.

- Active Directory Home Lab → On-premises identity and Windows administration
- Help Desk Ticketing Lab → IT support operations and incident management
- Microsoft Entra ID & Intune Lab → Cloud identity, endpoint management, compliance, and security

Together, these projects demonstrate both traditional Windows administration and modern cloud-based endpoint management.

## Objectives

The primary objectives of this lab were to:

- Create a Microsoft cloud tenant for a simulated organization.
- Create and manage employee identities and security groups.
- Assign Microsoft Intune licenses and administrative roles.
- Configure automatic mobile device management enrollment.
- Join a Windows 11 endpoint to Microsoft Entra ID.
- Enroll and manage the endpoint through Microsoft Intune.
- Evaluate the device against corporate compliance requirements.
- Deploy Microsoft Defender Antivirus security settings.
- Deploy Microsoft Company Portal.
- Create a pilot Windows Update Ring.
- Evaluate Conditional Access using device compliance.
- Verify policy deployment through Intune reports and PowerShell.
- Document and troubleshoot the complete implementation.

## Lab Architecture

```mermaid
flowchart TD
    Admin["IT Administrator"] --> Entra["Microsoft Entra ID"]
    Entra --> Users["Cloud Users and Security Groups"]
    Entra --> Intune["Microsoft Intune"]
    Intune --> Endpoint["CLOUDCLIENT01"]
    Intune --> Management["Compliance, Defender, Apps and Updates"]
    Endpoint --> Access["Conditional Access Evaluation"]
```

### Environment Components

| Component | Configuration |
|---|---|
| Organization | Cabrera Technologies Lab |
| Corporate endpoint | CLOUDCLIENT01 |
| Operating system | Windows 11 Pro |
| Virtualization platform | Microsoft Hyper-V |
| Device identity | Microsoft Entra joined |
| Device management | Microsoft Intune |
| Management model | Cloud-native endpoint management |
| Test accounts | Simulated IT and HR employees |

> All company names, users, groups, and departments used in this project belong to a simulated lab environment.

## Implementation

### 1. Lab Infrastructure

- Created a Generation 2 virtual machine in Hyper-V.
- Enabled Secure Boot and virtual TPM.
- Installed and updated Windows 11 Pro.
- Created a pre-enrollment Hyper-V checkpoint.
- Configured a local recovery administrator account.

### 2. Microsoft Entra ID

- Activated the Microsoft cloud tenant.
- Created simulated employee accounts.
- Created security groups for departments and Intune assignments.
- Assigned Microsoft Intune licenses.
- Assigned the Intune Administrator role using least privilege.
- Configured multifactor authentication registration.

### 3. Intune Enrollment

- Configured automatic MDM enrollment.
- Assigned enrollment to the designated user group.
- Joined `CLOUDCLIENT01` to Microsoft Entra ID.
- Automatically enrolled the endpoint in Microsoft Intune.
- Verified the join and enrollment using PowerShell.

PowerShell verification confirmed:

```text
AzureAdJoined: YES
DomainJoined: NO
DeviceAuthStatus: SUCCESS
AzureAdPrt: YES
MdmUrl: Configured
```

### 4. Device Compliance

A Windows compliance policy was created to require:

- BitLocker
- Secure Boot
- Code integrity
- Windows Firewall
- Antivirus
- Antispyware
- Real-time protection

After synchronization, `CLOUDCLIENT01` successfully reported as compliant.

### 5. Endpoint Security

A Microsoft Defender Antivirus policy was deployed with:

- Real-time monitoring
- Behavior monitoring
- Cloud-delivered protection
- Script scanning
- Download and attachment scanning
- Network protection
- Potentially unwanted application protection
- High cloud-blocking level
- Automatic safe-sample submission

The deployment report confirmed that the Defender policy was successfully received by the endpoint.

### 6. Application Deployment

Microsoft Company Portal was deployed as a required application.

Company Portal allows employees to:

- View their managed devices.
- Check compliance status.
- Synchronize devices.
- Access approved corporate applications.
- Obtain organizational support information.

### 7. Windows Update Management

A pilot device group and Windows Update Ring were created.

The update ring included:

- Quality update deferral: 3 days
- Feature update deferral: 30 days
- Feature update uninstall period: 10 days
- Active hours: 8:00 AM–5:00 PM
- Restart checks
- Update deadlines
- Grace periods
- Microsoft product updates
- Windows driver updates

The deployment report confirmed that the Update Ring was successfully applied to `CLOUDCLIENT01`.

### 8. Conditional Access

A Conditional Access policy was configured to require a compliant Windows device when accessing Microsoft cloud resources.

The policy was maintained in **Report-only** mode to safely evaluate its behavior without risking administrative lockout.

The test sign-in successfully satisfied the compliant-device requirement.

## Troubleshooting

### Update Ring Did Not Apply

The Windows pilot device group was accidentally placed under **Excluded groups** instead of **Included groups**.

Intune exclusions take precedence over inclusions, preventing the endpoint from receiving the policy.

#### Resolution

1. Removed the group from the excluded assignment.
2. Added the group to the included assignment.
3. Synchronized the endpoint from Intune.
4. Synchronized the endpoint from Company Portal.
5. Regenerated the deployment report.
6. Confirmed a successful policy check-in.

### Conditional Access Showed “Not Applied”

The initial event selected from the Entra sign-in logs was a `Windows Sign In` event instead of the browser authentication event used to access a Microsoft cloud resource.

#### Resolution

1. Accessed Microsoft My Account from the managed endpoint.
2. Completed MFA registration.
3. Selected the correct browser authentication event.
4. Opened the **Report-only** results.
5. Confirmed that the compliant-device requirement succeeded.

### Intune Reporting Delay

Some policies did not immediately display their deployment results.

#### Resolution

- Forced synchronization from the Intune Admin Center.
- Synchronized from Company Portal.
- Kept the endpoint powered on and connected.
- Regenerated the Intune deployment reports.
- Verified the final device check-in status.

## Validation

The completed environment was validated by:

- Successfully joining CLOUDCLIENT01 to Microsoft Entra ID.
- Confirming automatic Microsoft Intune enrollment.
- Verifying PowerShell device registration.
- Confirming device compliance.
- Validating Microsoft Defender policy deployment.
- Verifying Company Portal installation.
- Confirming successful Windows Update Ring deployment.
- Evaluating Conditional Access in Report-only mode.
- Reviewing deployment reports within Microsoft Intune.

## Skills Demonstrated

Microsoft Entra ID administration
Microsoft Intune administration
Microsoft 365 administration
Windows endpoint management
Windows 11 Entra Join
Automatic MDM enrollment
Endpoint compliance
Microsoft Defender
Conditional Access
Application deployment
Windows Update management
Role-based access control
PowerShell verification
Hyper-V
Troubleshooting
Technical documentation

## Evidence

The following screenshots document the project in logical implementation order, beginning with the Microsoft Entra environment and ending with the successful Conditional Access evaluation.

### 1. Microsoft Entra Tenant Overview

The Microsoft Entra tenant was configured to represent Cabrera Technologies Lab. This tenant provides the cloud identity foundation used to manage users, groups, devices, authentication, and access.

![Microsoft Entra tenant overview](screenshots/07-entra-tenant-overview.png)

---

### 2. Security Groups Created

Security groups were created to organize users and devices by department and management purpose. These groups were later used to assign Intune licenses, enrollment settings, applications, compliance policies, and update policies.

![Microsoft Entra security groups](screenshots/08-entra-security-groups-created.png)

---

### 3. Lab Users Created

Simulated employee accounts were created for the IT and HR departments. These accounts represent users with different organizational responsibilities and access requirements.

![Microsoft Entra lab users](screenshots/09-entra-lab-users-created.png)

---

### 4. Automatic Intune Enrollment Configured

Automatic MDM enrollment was enabled for the designated Intune user group. This configuration allows eligible Windows devices to enroll automatically in Microsoft Intune when joined to Microsoft Entra ID.

![Intune automatic enrollment](screenshots/12-intune-automatic-enrollment-configured.png)

---

### 5. Microsoft Entra Join Verified

PowerShell was used on `CLOUDCLIENT01` to verify its identity and enrollment state.

The results confirmed:

- `AzureAdJoined: YES`
- `DomainJoined: NO`
- `DeviceAuthStatus: SUCCESS`
- `AzureAdPrt: YES`
- Intune MDM enrollment URL configured

![Microsoft Entra join verification](screenshots/13-cloudclient-entra-join-verified.png)

---

### 6. Device Compliance Verified

The Windows 11 endpoint was evaluated against the corporate compliance policy. The device successfully met the required security conditions and reported as compliant in Microsoft Intune.

The evaluated requirements included Secure Boot, BitLocker, code integrity, Windows Firewall, antivirus, antispyware, and real-time protection.

![Windows device compliance](screenshots/16-cloudclient-compliance-verified.png)

---

### 7. Microsoft Defender Policy Deployment Succeeded

A Microsoft Defender Antivirus policy was assigned to the managed endpoint. The Intune deployment report confirmed that the policy was successfully received by `CLOUDCLIENT01`.

The policy enabled real-time monitoring, cloud protection, behavior monitoring, script scanning, network protection, and potentially unwanted application protection.

![Microsoft Defender policy deployment](screenshots/18-defender-policy-deployment-succeeded.png)

---

### 8. Company Portal Installed

Microsoft Company Portal was deployed as a required application and successfully installed on the Windows 11 endpoint.

Company Portal provides users with access to approved applications, device compliance information, synchronization controls, and organizational support resources.

![Microsoft Company Portal installed](screenshots/20-company-portal-installed-on-cloudclient.png)

---

### 9. Windows Update Ring Deployment Succeeded

The Windows 11 endpoint was assigned to a pilot update group. The Intune report confirmed that the Windows Update Ring was successfully deployed to `CLOUDCLIENT01`.

This pilot approach allows updates to be tested on a limited group of devices before a broader organizational deployment.

![Windows Update Ring deployment](screenshots/23-update-ring-deployment-succeeded.png)

---

### 10. Conditional Access Evaluation Succeeded

A Conditional Access policy was evaluated in **Report-only** mode. The sign-in report confirmed that the managed and compliant Windows device satisfied the policy requirements.

Report-only mode allowed the policy to be tested without blocking the user or risking administrative lockout.

![Conditional Access report-only evaluation](screenshots/25-conditional-access-report-only-evaluation.png)

---

### Complete Evidence Gallery

The complete implementation process is documented through 25 screenshots, including the virtual machine configuration, Windows installation, tenant activation, licenses, administrative roles, policy creation, assignments, and deployment results.

### ➜ [View All 25 Project Screenshots](screenshots/)
## Lessons Learned

- Excluded groups take precedence over included assignments.
- Intune policy deployment and reporting are separate processes.
- Policy reports may require synchronization and manual regeneration.
- Conditional Access must be tested using the correct authentication event.
- Report-only mode allows policies to be evaluated without interrupting access.
- Device compliance information can be used to make cloud-access decisions.
- Pilot groups reduce risk before organization-wide deployments.

## Security Considerations

- Conditional Access remained in Report-only mode during testing.
- Administrative permissions followed least-privilege principles.
- No Microsoft Defender exclusions were configured.
- Recurring billing was disabled for trial subscriptions.
- Screenshots were reviewed to avoid exposing passwords, QR codes, payment information, addresses, and sensitive identifiers.

## Author

**Carlos Cabrera**

CompTIA A+ Certified
IT Support | Windows Administration | Microsoft 365 | Microsoft Entra ID | Microsoft Intune
