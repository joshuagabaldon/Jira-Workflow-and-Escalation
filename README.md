# Jira Service Management – Workflow and Escalation

## Project Overview

In this lab, I customized a Jira Service Management workflow to support ticket escalation and simulated the escalation of a network connectivity incident from Tier 1 to Tier 2 support.

The objective was to establish a structured escalation process that allows technicians to document initial troubleshooting, communicate technical findings, and transition unresolved incidents to a higher support level.

This project builds upon the [Jira Ticket Lifecycle Management](https://github.com/joshuagabaldon/Jira-Ticket-Lifecycle-Management) lab.

---

## Environments and Technologies Used


<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original-wordmark.svg" width="50" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original-wordmark.svg" width="50" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/powershell/powershell-original.svg" width="50" />
</p>
          

- Jira Service Management (Cloud)
- Jira Workflow Editor
- IT Service Management (ITSM)
- Windows 11
- Windows Defender Firewall
- Windows PowerShell
- VMware Fusion

## Lab Objectives

- Identify limitations within an existing Jira workflow.
- Identify the workflow associated with service requests.
- Configure an Escalated status and ticket transitions.
- Document initial troubleshooting and escalation justification.
- Simulate Tier 1 and Tier 2 support responsibilities.
- Verify escalation functionality and document corrective actions.

---

## Escalation Workflow

The following diagram illustrates the support process demonstrated throughout this lab.

```mermaid
flowchart TD
    A[Customer Submits Ticket] --> B[Tier 1 Investigation]
    B --> C{Issue Resolved?}
    C -->|Yes| D[Document Resolution]
    C -->|No| E[Document Escalation Reason]
    E --> F[Escalated]
    F --> G[Tier 2 Investigation]
    G --> H[Corrective Action and Verification]
    H --> D
    D --> I[Customer Notification]
    I --> J[Resolved]
```

---

# Part 1 – Incident Identification and Escalation

## 1. Initial Ticket Review

A customer submitted a support request reporting that their Windows 11 workstation was connected to the internet but unable to access secure websites required for daily work.

### Ticket Information

| Field | Details |
|---|---|
| Ticket ID | HELP-5 |
| Summary | Unable to access secure websites |
| Reporter | Alex Morgan |
| Request Type | Get IT help |
| Priority | Medium |
| Affected System | Windows 11 |
| Incident Category | Network Connectivity / Firewall |

I assigned the ticket to myself and prepared an initial customer response acknowledging the reported issue and explaining that I would investigate potential network restrictions.

![Initial Customer Response](screenshots/01-initial-response.png)

*Figure 1 — Assigning the ticket and acknowledging the customer's reported issue.*

---

## 2. Tier 1 Investigation and Escalation Justification

I performed initial connectivity testing to determine whether the issue was related to general network connectivity or a specific network restriction.

The investigation produced the following findings:

| Diagnostic Test | Result |
|---|---|
| External IP Connectivity | Successful |
| ICMP Packet Loss | 0% |
| TCP Port 443 Connectivity | Failed |
| Suspected Cause | Outbound firewall restriction |

The workstation maintained external IP connectivity but failed to establish a connection over TCP port 443, which is commonly used for HTTPS traffic.

I documented the investigation within an internal note and requested a simulated Tier 2 review before modifying security-related configurations.

![Escalation Justification](screenshots/02-escalation-reason.png)

*Figure 2 — Documenting initial troubleshooting findings and the reason for escalation.*

### Escalation Decision

The incident was selected for escalation because:

- Initial connectivity testing identified a potential security restriction.
- Further investigation required reviewing Windows Firewall policies.
- Modifying security configurations warranted additional review.
- Technical findings needed to be preserved for the next support level.

---

# Part 2 – Workflow Configuration

## 3. Identifying Workflow Limitations

While attempting to escalate the incident, I reviewed the available transitions associated with the In Progress status.

The existing workflow provided the following options:

- Pending
- Cancel request
- Resolve this issue

An escalation transition was unavailable, preventing the ticket from entering a dedicated Escalated status through this menu.

![Original Workflow](screenshots/03-original-actions.png)

*Figure 3 — Reviewing the original ticket transitions before workflow customization.*

---

## 4. Accessing Jira Workflow Settings

To introduce an escalation process, I accessed the IT Help Desk service space settings.

I navigated through the space administration settings to locate the workflow configurations associated with the service desk.

![Space Settings](screenshots/04-space-settings.png)

*Figure 4 — Accessing the IT Help Desk space settings.*

---

## 5. Identifying the Correct Workflow

The IT Help Desk service space contained multiple workflows associated with different work types.

I reviewed the workflow scheme to determine which workflow controlled the customer-submitted service request.

### Available Workflows

| Workflow | Associated Work Type |
|---|---|
| Incident Management | Incident |
| Jira Service Management Default | Task and Sub-task |
| Service Request Fulfilment with Approvals | Service request with approvals |
| Service Request Fulfilment | Service request |

The workflow associated with the support ticket was:

**HELP: Service Request Fulfilment workflow for Jira Service Management**

I selected this workflow for customization.

![Workflow Mapping](screenshots/05-workflow-mapping.png)

*Figure 5 — Identifying the workflow associated with standard service requests.*

This step reinforced the importance of verifying workflow and work-type associations before making administrative changes.

---

## 6. Customizing the Service Request Workflow

Using the Jira Workflow Editor, I incorporated the Escalated status into the existing service request workflow and configured the transition required to support escalation.

### Workflow Configuration

| Configuration | Value |
|---|---|
| Workflow | Service Request Fulfilment |
| Originating Status | In Progress |
| Transition Name | Escalate Ticket |
| Destination Status | Escalated |
| Purpose | Identify tickets requiring additional technical support |

The updated workflow retained the existing service request statuses while incorporating a dedicated escalation stage.

![Customized Workflow](screenshots/06-service-request-workflow.png)

*Figure 6 — Updated service request workflow incorporating the Escalated status.*

After applying the workflow changes, I returned to the support ticket to validate the new transition.

---

## 7. Validating the Escalation Transition

I reopened the ticket's status menu and verified that the newly configured **Escalate Ticket** transition was available.

![Escalate Ticket Transition](screenshots/07-escalate-ticket.png)

*Figure 7 — Verifying the newly available Escalate Ticket transition.*

### Workflow Comparison

| Transition | Before | After |
|---|---|---|
| Pending | Available | Available |
| Cancel Request | Available | Available |
| Resolve Issue | Available | Available |
| Escalate Ticket | Unavailable | Available |

The successful appearance of the transition confirmed that the workflow customization was applied to the appropriate service request type.

---

# Part 3 – Ticket Escalation and Tier 2 Investigation

## 8. Escalating the Support Ticket

I selected the newly configured Escalate Ticket transition and verified that HELP-5 entered the Escalated status.

![Escalated Ticket](screenshots/08-help5-escalated.png)

*Figure 8 — HELP-5 successfully transitioned to Escalated.*

### Ticket Status Following Escalation

| Field | Details |
|---|---|
| Ticket ID | HELP-5 |
| Previous Status | In Progress |
| Updated Status | Escalated |
| Priority | Medium |
| First-Response SLA | Met |
| Remaining Resolution Time | 7 Hours, 42 Minutes |

The resolution timer remained active following escalation, demonstrating the importance of monitoring service deadlines throughout the escalation process.

The escalation was simulated using a single technician account representing both Tier 1 and Tier 2 responsibilities.

---

## 9. Simulated Tier 2 Investigation

Acting as Tier 2 support, I reviewed the initial troubleshooting findings and investigated the workstation's outbound Windows Firewall configuration.

### Root Cause

An enabled outbound Windows Firewall rule named `LAB - Block Outbound HTTPS` was preventing connections over TCP port 443.

### Corrective Actions

- Identified the outbound firewall rule.
- Confirmed that the rule was enabled and configured to block HTTPS traffic.
- Removed the problematic lab rule.
- Preserved existing Windows Firewall protection.
- Verified successful TCP port 443 connectivity.

I documented the technical findings, corrective actions, and verification results within the ticket.

![Tier 2 Investigation](screenshots/09-tier2-investigation.png)

*Figure 9 — Documenting the simulated Tier 2 investigation and corrective actions.*

> **Related Networking Lab:** Windows Firewall and HTTPS Connectivity Troubleshooting  
> Technical walkthrough link pending publication.

---

## 10. Resolution and Customer Communication

After verifying that HTTPS connectivity had been restored, I prepared a customer-facing resolution response.

The response communicated the identified restriction, confirmed that corrective action had been taken, and encouraged the customer to contact IT Support if the issue returned.

![Customer Resolution](screenshots/10-resolution-reply.png)

*Figure 10 — Preparing the customer resolution response.*

### Incident Summary

| Category | Details |
|---|---|
| Ticket ID | HELP-5 |
| Reported Issue | Unable to access secure websites |
| Root Cause | Outbound Windows Firewall restriction |
| Affected Protocol | HTTPS |
| Affected Port | TCP 443 |
| Escalation Level | Simulated Tier 2 |
| Corrective Action | Removed the blocking firewall rule |
| Verification | Successful TCP port 443 connectivity |
| Technical Outcome | HTTPS connectivity restored |

---

## Validation Results

| Validation Check | Result |
|---|---|
| Correct service request workflow identified | ✅ Verified |
| Escalated status incorporated | ✅ Verified |
| Escalate Ticket transition available | ✅ Verified |
| Ticket transitioned to Escalated | ✅ Verified |
| Initial troubleshooting documented | ✅ Verified |
| Escalation justification documented | ✅ Verified |
| SLA monitoring during escalation | ✅ Verified |
| HTTPS connectivity restored | ✅ Verified |

---

## Skills Demonstrated

### Jira Administration

- Workflow Configuration
- Workflow Scheme Identification
- Status and Transition Management
- Workflow Validation
- Service Request Management

### Help Desk Operations

- Incident Triage
- Tier 1 and Tier 2 Escalation Procedures
- Technical Handoff Documentation
- Customer Communication
- SLA Monitoring
- Root Cause Analysis

### Technical Troubleshooting

- Windows Defender Firewall
- TCP/IP Connectivity Testing
- PowerShell Diagnostics
- HTTPS Connectivity Troubleshooting
- Firewall Rule Management

---

## Conclusion

In this lab, I customized a Jira Service Management workflow to support ticket escalation and successfully verified the new transition using a simulated network connectivity incident.

I documented initial troubleshooting findings, established an escalation justification, performed a simulated Tier 2 investigation, and restored HTTPS connectivity while preserving Windows Firewall protection.

This project strengthened my understanding of Jira workflow administration, technical escalation procedures, security-related troubleshooting, and the importance of maintaining accurate documentation throughout the incident management process.

---

## Related Projects

- [Jira Environment and Portal Setup](https://github.com/joshuagabaldon/Jira-Environment-and-Portal-Setup)
- [Jira Queue and SLA Configuration](https://github.com/joshuagabaldon/Jira-Queue-and-SLA-Configuration)
- [Jira Ticket Lifecycle Management](https://github.com/joshuagabaldon/Jira-Ticket-Lifecycle-Management)
- [Active Directory Home Lab](https://github.com/joshuagabaldon/JoshTech-Active-Directory-Lab)
