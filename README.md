# Microsoft Entra ID and Intune Endpoint Management Lab

## Project Overview

This project demonstrates the deployment and management of a cloud-native Windows 11 endpoint using Microsoft Entra ID and Microsoft Intune.

The lab simulates a small organization that centrally manages employee identities, corporate devices, security settings, compliance requirements, applications, Windows updates, and access decisions from the Microsoft cloud.

A Windows 11 virtual machine named `CLOUDCLIENT01` was created in Hyper-V and configured as a corporate endpoint assigned to a simulated employee.

## Business Scenario

Cabrera Technologies Lab requires a centralized solution for managing company-owned Windows devices.

The organization needs to:

- Create and manage employee cloud identities.
- Organize users and devices through security groups.
- Assign administrative roles using least privilege.
- Join corporate devices to Microsoft Entra ID.
- Automatically enroll Windows devices in Intune.
- Evaluate device compliance.
- Configure Microsoft Defender Antivirus.
- Deploy Company Portal.
- Manage Windows updates through a pilot deployment ring.
- Evaluate access based on device compliance.

## Lab Architecture

```mermaid
flowchart TD
    Admin["IT Administrator"] --> Entra["Microsoft Entra ID"]
    Entra --> Users["Users and Security Groups"]
    Entra --> Intune["Microsoft Intune"]
    Intune --> Device["CLOUDCLIENT01"]
    Intune --> Security["Compliance, Defender, Apps and Updates"]
    Device --> CA["Conditional Access Evaluation"]
```

## Technologies Used

- Microsoft Entra ID
- Microsoft Intune
- Microsoft 365 Admin Center
- Microsoft Entra Conditional Access
- Microsoft Defender Antivirus
- Microsoft Company Portal
- Windows Update for Business
- Windows 11 Pro
- Microsoft Hyper-V
- PowerShell

## Lab Environment

| Component | Configuration |
|---|---|
| Organization | Cabrera Technologies Lab |
| Endpoint | CLOUDCLIENT01 |
| Operating system | Windows 11 Pro |
| Virtualization | Microsoft Hyper-V |
| Device identity | Microsoft Entra joined |
| Device management | Microsoft Intune |
| Primary test user | Simulated HR employee |
| Management model | Cloud-native endpoint management |

> All users, groups, departments, and company information used in this project are part of a simulated lab environment.

## Implementation

### 1. Windows 11 Corporate Endpoint

A Generation 2 Windows 11 virtual machine was created in Hyper-V with Secure Boot and virtual TPM support.

The operating system was installed, updated, and prepared for Microsoft Entra ID and Intune enrollment. A Hyper-V checkpoint was created before enrollment to provide a recovery point.

![Windows 11 cloud client](screenshots/04-cloudclient-security-readiness.png)

### 2. Microsoft Entra Tenant

A Microsoft cloud tenant was configured to represent the organization. Cloud identities, security groups, licenses, and administrative roles were created and assigned.

The security groups included:

- Intune lab users
- IT department
- HR department
- Windows device pilot group

![Microsoft Entra tenant](screenshots/07-entra-tenant-overview.png)

![Entra security groups](screenshots/08-entra-security-groups-created.png)

### 3. User and Role Administration

Simulated employee accounts were created for different departments.

An Intune Administrator role was assigned to the appropriate IT account instead of granting unnecessary Global Administrator access. This demonstrates basic role-based access control and least-privilege administration.

![Lab users](screenshots/09-entra-lab-users-created.png)

![Intune administrator role](screenshots/10-intune-administrator-role-assigned.png)

### 4. Automatic Intune Enrollment

Automatic MDM enrollment was configured for the designated Intune user group.

When the employee joined `CLOUDCLIENT01` to Microsoft Entra ID, the device automatically enrolled in Microsoft Intune.

![Automatic enrollment configuration](screenshots/12-intune-automatic-enrollment-configured.png)

PowerShell verification confirmed:

- `AzureAdJoined: YES`
- `DomainJoined: NO`
- `DeviceAuthStatus: SUCCESS`
- `AzureAdPrt: YES`
- A valid Intune MDM enrollment URL

![Entra join verification](screenshots/13-cloudclient-entra-join-verified.png)

The endpoint then appeared in Intune as a managed Windows device.

![Intune enrollment verification](screenshots/14-cloudclient-intune-enrollment-verified.png)

### 5. Device Compliance

A Windows compliance policy was created to evaluate the security condition of the endpoint.

The policy required:

- BitLocker
- Secure Boot
- Code integrity
- Windows Firewall
- Antivirus
- Antispyware
- Real-time protection

After synchronization and evaluation, `CLOUDCLIENT01` reported as compliant.

![Device compliance result](screenshots/16-cloudclient-compliance-verified.png)

### 6. Microsoft Defender Antivirus

A Microsoft Defender Antivirus policy was deployed through Intune.

Configured protections included:

- Real-time monitoring
- Behavior monitoring
- Cloud-delivered protection
- Downloaded file and attachment scanning
- Script scanning
- Network protection
- Potentially unwanted application protection
- High cloud-blocking level
- Automatic submission of safe samples

No antivirus exclusions were configured.

![Defender policy](screenshots/17-defender-antivirus-policy-created.png)

The deployment report confirmed that the endpoint successfully received the policy.

![Defender deployment success](screenshots/18-defender-policy-deployment-succeeded.png)

### 7. Company Portal Deployment

Microsoft Company Portal was deployed as a required application.

Company Portal provides employees with a centralized interface for:

- Viewing device status
- Synchronizing the device
- Accessing approved corporate applications
- Receiving organizational support information

![Company Portal installed](screenshots/20-company-portal-installed-on-cloudclient.png)

### 8. Windows Update Pilot Ring

A pilot device group was created to test Windows updates before a broader production deployment.

The update ring was configured with:

- Quality update deferral: 3 days
- Feature update deferral: 30 days
- Feature update uninstall period: 10 days
- Active hours: 8:00 AM–5:00 PM
- Restart checks enabled
- Update deadlines and grace periods
- Microsoft product and driver updates allowed

![Windows pilot update ring](screenshots/22-windows-pilot-update-ring-created.png)

After correcting the group assignment and synchronizing the endpoint, Intune confirmed successful deployment.

![Update ring deployment success](screenshots/23-update-ring-deployment-succeeded.png)

### 9. Conditional Access Evaluation

A Conditional Access policy was created to require a compliant Windows device when accessing cloud resources.

The policy was kept in **Report-only** mode to safely evaluate its behavior without risking administrative lockout.

The test confirmed that the sign-in from the compliant, Intune-managed endpoint satisfied the policy requirements.

![Conditional Access evaluation](screenshots/25-conditional-access-report-only-evaluation.png)

## Troubleshooting Performed

### Update Ring Initially Showed No Results

The Windows pilot group was accidentally placed under **Excluded groups** instead of **Included groups**.

Because exclusions take precedence, the endpoint did not receive the update-ring policy.

Resolution:

1. Removed the device group from the excluded assignment.
2. Added it to the included assignment.
3. Synchronized the endpoint from Intune and Company Portal.
4. Regenerated the deployment report.
5. Verified a successful policy check-in.

### Conditional Access Initially Showed “Not Applied”

The first sign-in log selected was a `Windows Sign In` event rather than the browser authentication event used to access a Microsoft cloud resource.

Resolution:

1. Signed in to Microsoft My Account from the managed endpoint.
2. Completed multifactor authentication registration.
3. Selected the correct browser sign-in event.
4. Opened the **Report-only** evaluation results.
5. Verified that the compliant-device policy reported success.

## Skills Demonstrated

- Microsoft Entra user and group administration
- Role-based access control
- Cloud identity management
- Windows 11 Entra join
- Automatic Intune enrollment
- Mobile device management
- Endpoint compliance
- Microsoft Defender administration
- Application deployment
- Windows update management
- Conditional Access testing
- MFA registration
- PowerShell verification
- Policy troubleshooting
- Technical documentation

## Security Considerations

- Conditional Access remained in Report-only mode during testing.
- Administrative access followed least-privilege principles.
- No Defender exclusions were configured.
- Screenshots were reviewed to avoid exposing passwords, QR codes, payment information, addresses, and sensitive identifiers.
- Trial subscriptions were configured with recurring billing disabled.

## Key Takeaways

This project demonstrates how Microsoft Entra ID and Intune work together:

- Entra ID manages cloud identities and authentication.
- Intune manages endpoint configuration, compliance, applications, security, and updates.
- Conditional Access uses identity and device information to evaluate access.
- A compliant device can be distinguished from an unmanaged or insecure endpoint.
- Pilot groups allow IT departments to test changes before broad deployment.

## Future Improvements

- Configure an emergency access account before enabling Conditional Access.
- Test a noncompliant-device access scenario.
- Deploy additional Win32 applications.
- Configure BitLocker recovery-key management.
- Add Windows Local Administrator Password Solution.
- Implement security baselines.
- Integrate an on-premises Active Directory environment using Microsoft Entra Connect.
- Expand the pilot and production update-ring model.

## Project Status

**Completed**

The Windows 11 endpoint was successfully joined to Microsoft Entra ID, enrolled in Intune, evaluated as compliant, secured with Microsoft Defender, provided with Company Portal, assigned to a Windows Update pilot ring, and tested against a Conditional Access policy.
