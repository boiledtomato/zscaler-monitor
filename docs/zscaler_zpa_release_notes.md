# ZPA リリースノート

最終更新日時: 2026-12-15T23:17:02 UTC
ソースURL: https://help.zscaler.com/zpa/release-upgrade-summary-2026

---

Private Access (ZPA) Help 
Release Notes 
ZPA Service Release Notes 
Release Upgrade Summary (2026)
Private Access (ZPA)
Release Upgrade Summary (2026)
Ask Zscaler

This article provides a summary of all new features and enhancements per Zscaler cloud for the Zscaler Admin Console. To see scheduled maintenance updates for your cloud, visit the Trust Portal.

When Zscaler cloud and the Zscaler Admin Console updates are deploying, some functionality will not be available until the deployment process completes.

Select your Zscaler cloud:
private.zscaler.com
zpatwo.net
Select a deployment date:
All
December 11, 2026
December 10, 2026
December 08, 2026
December 07, 2026
December 02, 2026
December 01, 2026
November 30, 2026
November 25, 2026
November 24, 2026
November 19, 2026
November 17, 2026
November 16, 2026
November 12, 2026
November 09, 2026
November 06, 2026
November 05, 2026
November 02, 2026
October 30, 2026
October 27, 2026
October 21, 2026
October 19, 2026
October 13, 2026
October 09, 2026
October 06, 2026
October 05, 2026
October 01, 2026
September 30, 2026
September 25, 2026
September 21, 2026
September 18, 2026
September 16, 2026
September 15, 2026
September 04, 2026
September 03, 2026
September 01, 2026
August 31, 2026
August 27, 2026
August 25, 2026
August 21, 2026
August 14, 2026
August 10, 2026
August 07, 2026
August 06, 2026
August 05, 2026
July 31, 2026
July 23, 2026
July 20, 2026
July 16, 2026
July 14, 2026
July 13, 2026
July 10, 2026
July 01, 2026
June 29, 2026
June 24, 2026
June 23, 2026
June 17, 2026
June 12, 2026
June 11, 2026
June 08, 2026
June 02, 2026
June 01, 2026
May 29, 2026
May 28, 2026
May 26, 2026
May 22, 2026
May 20, 2026
May 19, 2026
May 18, 2026
May 11, 2026
May 08, 2026
May 04, 2026
May 01, 2026
April 21, 2026
April 16, 2026
April 14, 2026
April 09, 2026
April 02, 2026
April 01, 2026
March 31, 2026
March 26, 2026
March 20, 2026
March 19, 2026
March 18, 2026
March 09, 2026
March 06, 2026
March 05, 2026
March 03, 2026
February 25, 2026
February 24, 2026
February 17, 2026
February 11, 2026
February 06, 2026
February 03, 2026
January 16, 2026
January 13, 2026
January 09, 2026
January 08, 2026

The following service updates were deployed to private.zscaler.com on the following dates.

December 11, 2026
Feature in Limited Availability
Support for User Behavior Anomaly Detections in Log Types

You can forward User Behavior Anomaly detections and associated metadata to your SIEM via the Log Streaming Service (LSS). You can customize the log stream with an option to include high-level alerts, detailed metadata, or both. This enhancement provides you with the essential context needed to validate and respond to potential threats identified by user behavior analytics.

See image.

To learn more, see Configuring Log Receivers.

December 10, 2026
Feature Available
Added Language for International Keyboard Support for Privileged Remote Access

Privileged Remote Access (PRA) has added support for Japanese language keyboards. You can change the keyboard language in the PRA Portal under Settings.

See image.

To learn more, see Accessing a Privileged Remote Access Portal.

December 08, 2026
Feature in Limited Availability
Updated Limit for App Connectors per Tenant

The default number of App Connectors has been updated to 200 per tenant.

To learn more, see Ranges & Limitations.

December 07, 2026
Feature in Limited Availability
Enforce Policies Based on FQDN and Server IP Address in Application Segments

When adding or editing an application segment, you can enable the FQDN-to-IP Policy Evaluation option that forces all Microtunnels (M-Tunnels) to undergo dual evaluation—first for the FQDN, and then for the resolved IP address. When the evaluation is complete, the most relevant policy is applied. If disabled, the second evaluation for the resolved IP address is not performed.

This feature is available with the Segmentation add-on. To learn more, contact your Zscaler Account team.

This option is disabled by default. Enabling this option can have a slight impact on performance due to M-Tunnels undergoing a dual evaluation, and might result in longer access times for applications.

See image.

To learn more, see Configuring Defined Application Segments.

Feature in Limited Availability
Script Session Command

Private Access (ZPA) has a Script session command for App Connectors that allows you to run scripts set up by Zscaler. This script provides efficiency with daily tasks without requiring a manual command set up with a virtual machine.

To learn more, see Accessing and Viewing Support Information.

December 02, 2026
Feature in Limited Availability
Microtenant Support for VPN (for Legacy Apps)

Role-based administration control via a Microtenant is supported for VPN (for Legacy Apps). Additionally, you can enable approval-based access without an authentication domain when adding a Microtenant.

See image.

Contact Zscaler Support to enable this feature for your organization.

To learn more, see:

About Microtenants
Configuring Microtenants
Moving Resources from a Microtenant
Feature in Limited Availability
VPN Service Edge Update

This release of VPN Service Edge supports VPN (for Legacy Apps) in each Microtenant.

December 01, 2026
Feature Available
Privileged Remote Access (PRA) Portal Timeout Enhancement

You can configure portal idle timeout for user portals and privileged portals, including the idle timeout duration and when the timeout warning appears. Users can delay timeout up to three times. The maximum portal session duration is 7 days, regardless of whether the portal is in use or is idle. Reauthentication is required when the portal expires and when the maximum portal session duration is reached.

See image.

To learn more, see:

Configuring Privileged Portals
Editing Privileged Portals
Configuring User Portals
Editing User Portals
November 30, 2026
Feature in Limited Availability
Business Continuity Insights Planner

The Business Continuity Insights Planner is an infrastructure planning sizing tool for Private Cloud Controllers and Private Service Edges. The tool provides vCPU, RAM, storage, and instance count recommendations based on user load and throughput, and includes N+1 redundancy guidance to support resilient failover deployments.

See image.

To learn more, see Viewing the Business Continuity Insights Planner.

Feature in Limited Availability
Direct Traffic Forwarding to Private Access from Zero Trust Browser

Zero Trust Browser supports direct traffic forwarding to Private Access (ZPA) from the Enterprise Browser and Browser Extension, securing endpoints and closing security gaps in cases where traditional kernel agents cannot be deployed (e.g., unmanaged bring-your-own devices, contractors, and third-party vendors).

As part of this feature, you can enable Enterprise Browser and Browser Extension client types in Access or Timeout policies. These client types are logged in both User Activity and User Status Diagnostics.

See image.

To learn more, see Forwarding Traffic to Internet & SaaS and Private Access from Zero Trust Browser.

November 25, 2026
Feature Available
Enhancements to AI-Powered Recommendations Filters

You can filter recommendations on the AI Powered Recommendations page by Application Types, User Groups, Hosts, Observed User Name, ASR, # of Observed Users, # of Hosts, Name, Server Group, and Policy Rule. These options help you quickly target and prioritize specific application segment recommendations.

See image.

To learn more, see About AI-Powered Recommendations for Application Segments and Configuring AI-Powered Recommendations.

Feature in Limited Availability
KVM QCOW2 Image for App Connector

A new Red Hat Enterprise Linux 9 App Connector image is available for KVM Quick Emulator Copy-On-Write v2 (QCOW2).

To learn more, see App Connector Software by Platform.

November 24, 2026
Feature in Limited Availability
VMware Image Available for App Scanner

A new App Scanner image for Autonomous Application Shield is available for VMware.

To learn more, see App Scanner Software by Platform.

November 19, 2026
Feature Available
Canada Isolation Region Updated to Montreal

The Canada region, available when configuring Private Access (ZPA) isolation profiles, was updated to Montreal.

See image.

To learn more, see Creating Isolation Profiles for Private Access.

November 17, 2026
Feature Available
Support for VPN (For Legacy Apps) Border Gateway Protocol Configuration

You can configure enhanced Border Gateway Protocol (BGP) routing options including support for summary routes and the ability to advertise local network segments while BGP is enabled. These enhancements are designed to streamline network deployments and provide greater routing flexibility, especially for organizations with large address spaces.

See image.

To learn more, see About Summary Routes.

November 16, 2026
Feature in Limited Availability
User Behavior Anomalies

User behavior anomalies provide insight into unusual or suspicious user access patterns and behaviors so you can proactively defend against and reveal outliers.

See image.

To learn more, see Viewing User Behavior Anomalies and About Usage Insights.

November 12, 2026
Feature Available
Entitlement Orchestration for Private Applications

Private Access (ZPA) supports Entitlement Orchestration, enabling Just-in-Time (JIT) access to private applications. This workflow allows an external, customer-managed orchestration client or workflow to dynamically grant and revoke user access by calling Private Access APIs.

By programmatically updating user memberships in Authentication Service local user groups referenced by Private Access access policies, you can provision temporary access without modifying your core Private Access access policies or application segments. This is ideal for time-bound or event-driven scenarios, such as contractor onboarding, break-glass administration, and temporary project assignments.

The Entitlement Orchestration workflow includes the following features:

Drives the request, approval, and API-based provisioning of access.
Houses the temporary group memberships updated via API.
Defines the private applications secure access is granted to.
Controls access permissions based on Authentication Service local user group criteria.

To learn more, see Entitlement Orchestration for Private Access.

November 09, 2026
Feature Available
Manager Software Updates

A recommended update was released that includes updated App Connector and Private Service Edge for Private Access (ZPA) RPM packages for Red Hat Enterprise Linux 8.x and 9.x, and Private Cloud Controller and Network Connector RPM packages for Red Hat Enterprise Linux 9.x.

You can download the Manager software for App Connectors, Private Service Edges, Private Cloud Controllers, or Network Connectors from our repository. The Manager software version is 26.59.1.

To learn more, see Understanding the Manager Software.

Feature in Limited Availability
Wildcard Support for Network Segments

You can define Network segments in VPN (for Legacy Apps) using wildcard entries (e.g., *.domain.com). This streamlines configuration for environments with FQDNs.

This feature is only supported on Zscaler Client Connector version 5.0 and later for Windows.

See image.

To learn more, see Configuring Network Segments.

November 06, 2026
Feature in Limited Availability
Enhancements for End User Isolation Experience

Enhancements have been made to several features of the end user isolation experience. Depending on your isolation profile settings, you can explore the following features and functionalities in the Zero Trust Mode menu during an isolated session:

Clipboard: Use clipboard functions (e.g., copy and paste) and view notifications about clipboard restrictions. To learn more, see Using Clipboard in Isolation.
Translate: Translate the entire web page or selected text from the web page into your preferred language. To learn more, see Understanding Language Translate for Isolation.
Find: Search text within the web page.
Troubleshoot: View network latency and export isolation session logs. To learn more, see Accessing Network Latency in Isolation.

See image.

To learn more, see Using the Zero Trust Mode Menu in Native Browser Experience.

November 05, 2026
Feature in Limited Availability
Smaller Hardware Appliances for App Connectors

Smaller form factor ZPA appliances are available for App Connectors with 1G throughput. This hardware appliance can be rack mounted or wall mounted (available upon request).

To learn more, see:

Understanding ZPA Appliances
ZPA Appliance Wall and Rack Mount Instruction Manual
ZPA Appliance Physical Port Mapping
November 02, 2026
Feature in Limited Availability
Autonomous Application Shield

The Autonomous Application Shield feature allows you to scan private applications for vulnerabilities that you can apply AppProtection controls to. You can schedule scans based on frequency and intensity. You can review the protection analytics and the scan specifics in the Zscaler Admin Console.

To learn more, see:

About Autonomous Application Shield
About App Connectors
Editing a Deployed App Connector
About AppProtection Controls
Feature in Limited Availability
Support for Nested Criteria, NOT Operators, and Bulk Actions in Global Rules and Policy Groups

Private Access (ZPA) added the following updates for global rules and policy groups to simplify the management of application access policies:

Added support for building nested criteria sets when configuring rules with SAML or SCIM Attributes or Client Connector Posture Profiles.
Added support for applying AND NOT and OR NOT logic operators when configuring rules with SAML or SCIM Attributes or Client Connector Posture Profiles.
Added support for bulk move and delete rules within policy groups.

To learn more, see:

About Access Policies for Global Rules
About Access Policies for Policy Groups
Configuring Access Policies for Global Rules and Policy Groups
October 30, 2026
Feature Available
Hardware Security Module Support for Enrollment Certificates

You can store both public and private keys for enrollment certificates and certificate signing requests (CSRs) in hardware security modules (HSMs) when generating an enrollment certificate or creating a CSR.

See image.

To learn more, see About Enrollment (CA) Certificates, Generating Zscaler-issued Enrollment (CA) Certificates, and Creating Certificate Signing Requests for Enrollment (CA) Certificates.

Feature in Limited Availability
Enterprise Browser for Mobile

Enterprise Browser for Zero Trust Browser is available as a native mobile application for iOS, iPadOS, and Android. On a personal or corporate phone or tablet, the Enterprise Browser mobile app provides a governed workspace that enforces policy, prevents data loss, and protects users from everyday browser-based threats.

See image.

Distribution of the app depends on whether the device is personal, corporate managed, or enrolled in a bring-your-own-device (BYOD) program. Users can install the app from the App Store or Google Play, or admins can push the app to users via your organization's Mobile Device Management (MDM) or Mobile Application Management (MAM) platform.

To learn more, see Understanding Enterprise Browser for Mobile.

October 27, 2026
Feature in Limited Availability
Share Applications with the Default Microtenant

You can share applications that are defined within a Microtenant to the Default Microtenant. Applications that are shared with the Default Microtenant are not inherited by other Microtenants.

See image.

In addition, you can create privileged consoles from application segments shared across Microtenants. These consoles are available to end users on the My Consoles page in the Privileged Remote Access (PRA) Portal.

See image.

To learn more, see:

Sharing Defined Application Segments
About Applications
Understanding Privileged Remote Access
Configuring Privileged Consoles
Accessing a Privileged Remote Access Portal
October 21, 2026
Feature Available
B2B Access Policy Timeout Resolved Issue

Resolved an issue where the default timeout access policy wasn't evaluated when Business-to-Business (B2B) host-based access policy authorization was disabled.

Feature Available
Manager Software Updates

A recommended update was released that includes updated App Connector and Private Service Edge for Private Access (ZPA) RPM packages for Red Hat Enterprise Linux 8.x and 9.x, and Private Cloud Controller and Network Connector RPM packages for Red Hat Enterprise Linux 9.x.

You can download the Manager software for App Connectors, Private Service Edges, Private Cloud Controllers, or Network Connectors from our repository. The Manager software version is 26.58.5.

To learn more, see Understanding the Manager Software.

Feature Available
Software Upgrade for Viewing Files in Isolation

The software used to render and view files in isolation was upgraded to Apryse WebViewer 12.1.1.

To learn more, see Transferring and Viewing Files in Isolation.

October 19, 2026
Feature Available
Azure Local Image for App Connector

A new Red Hat Enterprise Linux 9 App Connector image is available for Microsoft Azure Local.

To learn more, see App Connector Software by Platform.

Feature Available
Azure Local Image for Private Service Edge

A new Red Hat Enterprise Linux 9 Private Service Edge for Private Access (ZPA) image is available for Microsoft Azure Local.

To learn more, see Private Service Edge Software by Platform.

Feature Available
Hyper-V Image for App Connector

A new Red Hat Enterprise Linux 9 App Connector image is available for Microsoft Hyper-V.

To learn more, see App Connector Deployment Guide for Microsoft Hyper-V and App Connector Software by Platform.

Feature Available
Hyper-V Image for Private Service Edge

A new Red Hat Enterprise Linux 9 Private Service Edge image is available for Microsoft Hyper-V.

To learn more, see Private Service Edge Deployment Guide for Microsoft Hyper-V and Private Service Edge Software by Platform.

October 13, 2026
Feature Available
Get Network Interfaces Support for Private Service Edges and Private Cloud Controllers

Private Access (ZPA) supports the Get Network Interfaces command for Private Service Edge for Private Access and Private Cloud Controller to collect a list of network interfaces used by these software components for remote troubleshooting.

See image.

To learn more, see Accessing and Viewing Support Information.

Feature Available
Network Settings Configuration for Private Service Edges, Private Cloud Controllers, and Network Connectors

Network settings help improve administrative efficiency and support secure integration. You can configure settings to perform remote commands that enable SSH on the OS, and also update software settings across Private Access (ZPA) virtual machines, such as AWS, Azure, and GCP.

See image.

To learn more, see:

About Private Service Edge Groups
About Private Cloud Controller Groups
About Network Connector Groups
October 09, 2026
Feature Available
Enhancements to ML Recommendations for Resource Groups in Microsegmentation

The following enhancements have been made to the machine learning (ML) Recommendations for Resource Groups page for Microsegmentation in the Zscaler Admin Console:

ML-recommended resource groups are named based on the Dynamic Membership criteria (e.g., ML-RG-DEV-US-EAST-1). This replaces the previous naming convention of ML-RG-<Date>.

See image.

The Member Count column has been restored to show the number of resources in the ML-recommended resource group.

See image.

To learn more, see About ML Recommendations for Resource Groups.

Feature Available
Resource Group Filter Added to Microsegmentation Application Map

The Resource Group filter has been added to the Microsegmentation Application Map in the Zscaler Admin Console, enabling you to view data for a single resource group or all resource groups.

See image.

To learn more, see Viewing the Application Map.

Feature Available
Zero Trust Browser Client Type Support for Microtenants

Zero Trust Browser is supported as a client type for Microtenants.

To learn more, see About Microtenants and What Is Zero Trust Browser?

Feature in Limited Availability
Adaptive Traffic Steering

Adaptive Traffic Steering automatically redirects application traffic to healthier network paths when network degradation affects connectivity or performance. This helps maintain application availability and minimize service disruptions caused by network congestion, packet loss, increased latency, and regional network outages.

You can enable Adaptive Traffic Steering for application segments in organizations that have Business Continuity configured. When enabled, Private Access (ZPA) uses real-time network health metrics to identify degraded paths and redirect traffic to alternative paths.

For more information, see Understanding Adaptive Traffic Steering⁠.

Feature in Limited Availability
Support for Adaptive Traffic Steering

An update was released to support Adaptive Traffic Steering to help prioritize and redirect traffic for mission-critical applications at the Application segment level.

To learn more, see Adaptive Traffic Steering.

October 06, 2026
Feature in Limited Availability
Support for Browser Extensions in Isolation for Private Access

Zero Trust Browser supports the use of browser extensions, such as Okta Browser Plugin, 1Password, and Grammarly, during an isolation session. Administrators can enable browser extensions for users when configuring isolation profiles for Private Access in the Zscaler Admin Console. Admins can configure up to five browser extensions for a single isolation profile.

See image.

When enabled, users can access their configured browser extensions in the Zero Trust Mode menu while in an isolation session.

See image.

To learn more, see Using Browser Extensions in Isolation, Creating Isolation Profiles for Private Access, and Using the Zero Trust Mode Menu in Native Browser Experience.

October 05, 2026
Feature Available
Business Continuity Insights

A new Usage page is available in the Zscaler Admin Console to provide insights into Private Access (ZPA) Business Continuity configurations and Private Cloud Controller data. You can select a time range to view counts and trends for users, Private Service Edges, Private Cloud Controllers, and App Connectors in Business Continuity, as well as transaction trends (i.e., Total Allowed, Total Blocked, Total Errors, Total Info, and Total Transactions).

See image.

To learn more, see Viewing Business Continuity Insights.

Feature Available
Support for Business Continuity Updates

An update was released to support a centralized analytics view on the Insights page that gives organizations complete visibility into the health and performance of their Business Continuity operations across their entire tenants. You can also download reports for evidence of firedrill execution to satisfy regulatory and compliance requirements.

To learn more, see Business Continuity Insights.

Feature in Limited Availability
Closest App Connector to UDP Applications Available in App Segments

Application segments that use User Datagram Protocol (UDP) can select an App Connector that is closest to the application. Contact Zscaler Support to enable this feature for your organization.

See image.

To learn more, see Configuring Defined Application Segments.

Feature in Limited Availability
Global Rules and Policy Groups for Application Access

Private Access (ZPA) supports global rules and policy groups to simplify the management of application access policies.

Global rules let you define common rule logic once and apply it consistently across application access policies, reducing repetitive configuration and helping maintain consistent policy enforcement.

See image.

To learn more, see About Access Policies for Global Rules.

Policy groups provide a logical way to organize related application access policies by grouping rules that share common access requirements. Common criteria configured at the policy group level are automatically applied to every rule in the group and combined with each rule's criteria. This simplifies policy management, reduces repetitive configuration, and improves scalability as your deployment grows.

See image.

To learn more, see About Access Policies for Policy Groups.

Feature in Limited Availability
ZPA API Support for Policy Groups

The Private Access (ZPA) API includes the following endpoints to extend programmatic access to various Private Access features and functionalities:

Policy Groups
Policy Group Rules
Policy Group Sets

After global rules and policy groups are enabled, the legacy access policy ZPA API calls are not supported for managing policies. If you manage access policies through the legacy ZPA API or Infrastructure as Code (IaC), you must update your ZPA API automation and IaC workflows to use the new API before enabling this feature.

To learn more, see:

Global Rules and Policy Groups for Application Access
Configuring Policy Groups Using API
Configuring Policy Group Rules Using API
Obtaining Policy Group Set Details Using API
October 01, 2026
Feature Available
IdP Attribute Support in VPN (for Legacy Apps) Access Policy

The access policy in VPN (for Legacy Apps) supports SAML and SCIM attributes for identity providers (IdP).

To learn more, see Support for IdP Attribute-Based VPN Access Policy.

September 30, 2026
Feature Available
Notification Service Updates for VPN (for Legacy Apps)

The Notifications service supports Network Connector and VPN Service Edge notifications for the VPN (for Legacy Apps) category for the following Border Gateway Protocol (BGP) events:

Established peers count dropped: Indicates when the total number of active, established BGP sessions falls below a specified threshold.
Network routes count dropped: Indicates when there is a significant decrease in the number of network routes (prefixes) being received.
Peer disconnected: Indicates when a specific BGP session with a peer transitions to disconnected.
Peer extended downtime: Indicates when a BGP peer remains disconnected for a prolonged period.
Peer flapping: Indicates when a BGP peer's session repeatedly and rapidly cycles between up and down.

VPN Service Edge also supports notifications for the System Resource category for a CPU starvation event.

To learn more, see Support for VPN (for Legacy Apps) Notifications.

Feature Available
Support for IdP Attribute-Based VPN Access Policy

Attribute objects distinguish between network-based IP address objects and identity provider (IdP) attribute objects. This allows you to create more powerful, identity-aware access policies by using SAML and SCIM attributes from your IdP directly in your rules.

See image.

To learn more, see About IP Address Objects and About IdP Attribute Objects.

Feature in Limited Availability
Support for VPN (For Legacy Apps) Notifications

You can select VPN (for Legacy Apps) when adding a notification event. This allows you to receive targeted alerts for events related to legacy application VPNs, helping you monitor service health more effectively.

See image.

To learn more, see Configuring Notifications.

Feature in Limited Availability
Zscaler DNS Record Generator Tool Support for ZPA Business Continuity Cloud

You can generate signed and unsigned DNS TXT records with the Zscaler DNS Record Generator for ZPA Business Continuity Cloud.

To learn more, see Understanding and Installing the Zscaler DNS Record Generator and Creating DNS TXT Records.

September 25, 2026
Feature Available
Crypto Ping Command for Troubleshooting VPN Sessions

A new Crypto Ping command is available to enhance troubleshooting capabilities for VPN sessions. This diagnostic tool allows you to directly verify the health and connectivity of encrypted tunnels between the VPN Service Edge and Network Connector.

See image.

To learn more, see Configuring VPN Diagnostic Sessions.

Feature Available
VPN (for Legacy Apps) Diagnostics

An update was released to support a Crypto Ping command for VPN Service Edge to help you troubleshoot connectivity issues.

To learn more, see Crypto Ping Command for Troubleshooting VPN Sessions.

September 21, 2026
Feature in Limited Availability
Unified RBAC for Private Access

Private Access (ZPA) supports Unified Role-Based Access Control (RBAC). Administrators can now view, create, and manage Private Access roles centrally on the Role Management page (Administration > Role Management > Role Management).

See image.

The existing Private Access Role Management page is deprecated if you use Unified RBAC.

To access Unified RBAC, contact your Zscaler Account team.

To learn more, see:

About Role Management
About Private Access Roles
Configuring Administrator Roles
September 18, 2026
Feature Available
Actions for Upgrading Agent Groups in Microsegmentation

You can take the following actions when upgrading virtual machine (VM) agent groups for Microsegmentation in the Zscaler Admin Console:

Halt an upgrade that is in progress from the Upgrade Status column on the Agent Groups page.

See image.

Set the upgrade window when configuring an agent group. For example, if you start the upgrade at 8:00 AM and set the upgrade window to 12 hours, then the final agent upgrade required for the group starts no later than 8:00 PM.

See image.

Select the upgrade sequence (Serial or Parallel) and strategy (Halt next agent upgrade or Skip to next agent) when initiating an on-demand upgrade.

See image.

To learn more, see About Agent Groups, Configuring Agent Groups, and Managing Agent Groups.

Feature Available
Filter Resource Groups by Type in Microsegmentation

You can filter user-defined resource groups in Microsegmentation by type (i.e., managed or unmanaged) on the Resource Groups page in the Zscaler Admin Console.

See image.

To learn more, see About Resource Groups.

Feature Available
Flow Log Aggregations for Microsegmentation

The Flow Log Aggregations page for Microsegmentation in the Zscaler Admin Console provides insight into your organization's aggregated network flows. You can view flows within a specific time period (up to the last 14 days) and filter the flows by AppZone and further by the source and destination resource groups within that AppZone.

See image.

To learn more, see About Flow Log Aggregations.

Feature Available
Perimeter Policies for Resource Groups in Microsegmentation

Perimeter policies allow you to systematically secure managed resource groups in Microsegmentation. You can create perimeter policies to easily define how Microsegmentation handles the resource group's inbound, outbound, and internal traffic (e.g., Block, Sim Block, Allow).

You can create a perimeter policy from the new Perimeter Policies page in the Zscaler Admin Console or from the Resource Groups page when creating a resource group.

See image.

To learn more, see About Perimeter Policies, Adding a Perimeter Policy, and Configuring Resource Groups.

Feature Available
Policy Recommendations for Resource Groups in Microsegmentation

Microsegmentation provides policy recommendations for resource groups based on historical network flows. When selecting a resource group on the Application Map in the Zscaler Admin Console, you can view managed and unmanaged flows in a table. At the same time, a drawer opens with the option to review policy recommendations based on these flows.

See image.

Recommendations are listed on a page within the resource group. You can filter managed and unmanaged flows by direction (i.e., inbound and outbound). You can review and accept a recommendation as is, quickly applying the new policy and protecting flows. Alternatively, you can edit the recommendation, resolving conflicts as required, before applying it as a new policy or merging it with an existing policy for your organization.

See image.

To learn more, see Viewing the Application Map, About Policy Recommendations for Resource Groups, and Reviewing Policy Recommendations for Resource Groups.

September 16, 2026
Feature Available
Updates to ZPA API

The Private Access (ZPA) API is accessible via OneAPI and via legacy API endpoints. The following new endpoints extend programmatic access to various ZPA features and functionalities:

AI-Powered Recommendations
Border Gateway Protocol (BGP) Configurations
Business Continuity
IP Address Objects
Network Connectors
Network Segments
Remote Assistance
Session Recording for Privileged Remote Access (PRA)
VPN Access Policy
VPN Service Edges
VPN Support Information

To learn more about the ZPA API endpoints accessed via OneAPI, refer to the ZPA API Reference Guide and ZPA API Use Cases on Automation Hub.

To learn more about these endpoints if accessed via the legacy API, see:

Understanding the ZPA API
ZPA API Reference Guide
ZPA API Use Cases
September 15, 2026
Feature Available
Manager Software Updates

A recommended update was released that includes updated App Connector and Private Service Edge for Private Access (ZPA) RPM packages for Red Hat Enterprise Linux 8.x and 9.x, and Private Cloud Controller and Network Connector RPM packages for Red Hat Enterprise Linux 9.x.

You can download the Manager software for App Connectors, Private Service Edges, Private Cloud Controllers, or Network Connectors from our repository. The Manager software version is 26.57.3.

To learn more, see Understanding the Manager Software.

Feature in Limited Availability
Business Continuity Support with Authentication Service

Business Continuity supports Authentication Service when the failover identity provider (IdP) is set to another IdP such as Okta, Microsoft Entra ID, etc.

To learn more, see What Is Authentication Service? and Understanding Business Continuity.

September 04, 2026
Feature in Limited Availability
AppProtection Policy Support for B2B Federation

Host partners can apply AppProtection policies to federated applications to enforce protection controls on guest partner users who are accessing those applications.

See image.

To learn more, see Configuring AppProtection Policies and Understanding Business-to-Business (B2B) Federation.

September 03, 2026
Feature in Deployment
Manager Software Updates

A recommended update was released that includes updated App Connector and Private Service Edge for Private Access (ZPA) RPM packages for Red Hat Enterprise Linux 8.x and 9.x, and Private Cloud Controller and Network Connector RPM packages for Red Hat Enterprise Linux 9.x.

You can download the Manager software for App Connectors, Private Service Edges, Private Cloud Controllers, or Network Connectors from our repository. The Manager software version is 26.56.9.

To learn more, see Understanding the Manager Software.

September 01, 2026
Feature Available
LSS Support for VPN (for Legacy Apps)

Log Streaming Service (LSS) support is available for the following data types to enable end-to-end tracing of user connectivity, provide per-session flow details with policy decisions, and ensure log streaming to centralized systems for the VPN (for Legacy Apps) service:

User Status - VPN Service Edge (IP Address Reservation)
User Status - VPN Service Edge
Traffic Flow - VPN

You can allow your SIEM servers to link and correlate user status logs generated from User Status - VPN Service Edge (IP Address Reservation) and User Status - VPN Service Edge by using the shared ConnectionID key field to merge and integrate the data.

See image.

To learn more, see:

About the Log Streaming Service
Configuring a Log Receiver
Understanding User Status - VPN Service Edge (IP Address Reservation) Log Fields
Understanding User Status - VPN Service Edge Log Fields
Understanding Traffic Flow Log Fields - VPN for Legacy Apps
Feature in Limited Availability
SAML and SCIM Support for Microtenants

Administrators can create Microtenants based on SAML attributes, SCIM attributes, or SCIM group criteria. Microtenants can be created using logical operators (i.e., AND and OR) to combine SAML and SCIM criteria. The same functionality is also supported via the Private Access (ZPA) API.

See image.

To learn more, see About Microtenants and Configuring Microtenants.

August 31, 2026
Feature Available
Chrome Enterprise Browser Support for Privileged Remote Access

Chrome Enterprise browser is supported for Privileged Remote Access (PRA).

To learn more, see Configuring Chrome Enterprise Browser Connector Settings.

Feature Available
Manager Software Updates

A recommended update was released that includes an updated Network Connector RPM package for Red Hat Enterprise Linux 9.x.

You can download the Manager software for Network Connectors from our repository. The Manager software version for Network Connector is 26.56.8.

To learn more, see Understanding the Manager Software.

August 27, 2026
Feature Available
Emergency Access Integration with Authentication Service

Emergency access for Privileged Remote Access (PRA) is supported for tenants subscribed to Authentication Service for users. As part of this change, the IdP API Token field is hidden, and the User Group Name field is disabled on the Emergency Access page.

Authentication Service must be used as an identity provider (IdP) instead of Okta after migrating Private Access (ZPA) tenants to Authentication Service. Additionally, tenants subscribed to Authentication Service must add a guest domain with Arbitrary Guest Domains enabled, and must ensure that the guest user is assigned to the Zscaler Emergency Access User Group in Authentication Service.

To learn more, see:

Configuring Emergency Access
Adding Guest Domains
Adding Users
Assigning Entitlements to Users and Groups
What Is Authentication Service?
August 25, 2026
Feature Available
Business Continuity Updates

This Business Continuity version supports streaming logs directly to the SIEM log receiver using the Log Streaming Service (LSS) App Connectors.

To learn more, see Log Streaming Service (LSS) Support for Business Continuity events.

Feature Available
Log Streaming Service (LSS) Support for Business Continuity Events

An update was released in the LSS to provide unique logs for Business Continuity events. The new log type can be selected when configuring a log receiver.

To learn more, see Understanding Business Continuity Event Log Fields.

Feature Available
Privileged Remote Access Portal Enhancements

The following enhancements have been made to the Privileged Remote Access (PRA) File Transfer System My Files feature in the PRA Portal:

You can upload up to 10 files at once, up to the 10 GB storage limit. This helps reduce wait time when staging files across both destinations.

See image.

Stats on used storage and total storage are available to view on the My Files page.

See image.

You can select and delete multiple files at once.

See image.

This feature is only available with the PRA Advanced subscription. Contact your Zscaler Account team for more information.

To learn more, see:

About the Privileged Remote Access (PRA) File Transfer System
Accessing Privileged Remote Access Files
Uploading and Transferring Files for the PRA File Transfer System
Feature in Limited Availability
Business Continuity Events Log Type in the Private Access (ZPA) API

A new log type (zpn_siem_type_bc_event_log) for Business Continuity Events is returned when sending a GET request to /mgmtconfig/v2/admin/customers/{customerId}/lssConfig using the Private Access API.

To learn more, see Managing Log Streaming Service Configurations Using API.

August 21, 2026
Feature in Limited Availability
Support for Internet & SaaS Inspection with Multimatch

You can configure application segments to inspect traffic with Internet & SaaS (ZIA) and Multimatch.

To learn more, see Configuring Defined Application Segments and Using Application Segment Multimatch.

August 14, 2026
Feature Available
RHEL Support for Microsegmentation

Microsegmentation supports Red Hat Enterprise Linux (RHEL) distribution version 10.

To learn more, see Supported Versions & OS Compatibility for Microsegmentation.

Feature Available
SLES 16 Support for Microsegmentation

Microsegmentation supports SUSE Linux Enterprise Server (SLES) 16.

To learn more, see Supported Versions & OS Compatibility for Microsegmentation.

August 10, 2026
Feature Available
LSS App Connector-based Log Streaming Support in Business Continuity Cloud

An update was released to support Log Streaming Service (LSS) App Connector-based log streaming to SIEM servers during Business Continuity.

See image.

To learn more, see Configuring Private Clouds.

Feature Available
Manager Software Updates

A recommended update was released that includes updated App Connector and Private Service Edge for Private Access (ZPA) RPM packages for Red Hat Enterprise Linux 8.x and 9.x, and Private Cloud Controller and Network Connector RPM packages for Red Hat Enterprise Linux 9.x.

This Manager software release also includes the following updates for App Connectors:

Support for using high ciphers for microdnf calls for Docker images. To learn more, see App Connector Software by Platform or Private Service Edge Software by Platform.
Support for managing Autonomous Application Shield scans for App Connector RPM installs on Linux. To learn more, see Autonomous Application Shield.

You can download the Manager software for App Connectors, Private Service Edges, Private Cloud Controllers, or Network Connectors from our repository. The Manager software version is 26.56.5.

To learn more, see Understanding the Manager Software.

August 07, 2026
Feature Available
Export Diagnostics Logs

You can export diagnostics logs as CSV files for offline troubleshooting, auditing, and reporting.

See image.

For smaller exports, the CSV file is generated immediately. Larger exports are processed as background jobs and become available for download after processing completes.

To learn more, see Exporting Diagnostics Logs.

August 06, 2026
Feature Available
Updated OVA Image for Network Connector

Updated Red Hat Enterprise Linux 9 Network Connector images are available for VMware. This image update includes a 4 GB boot partition that exceeds Red Hat's recommendations to help support seamless updates.

To learn more, see Network Connector Software by Platform.

August 05, 2026
Feature Available
Enhancements for End User Isolation Experience for Clipboard Functions

If an admin configures restrictions to clipboard actions for a user's profile and the user attempts those actions, the user sees a notification appear in the Zero Trust Mode menu. If clicked, the Clipboard sidebar opens and shows the details of the notification for the restriction attempt.

See image.

To learn more, see Using the Zero Trust Mode Menu in Native Browser Experience.

Feature Available
Enhancements for End User Isolation Experience for File Transfers

The following updates have been made to the end user isolation experience for Zero Trust Browser:

Download Completion: When a user downloads a file while in isolation, a temporary notification appears to confirm when the file has completed downloading. The user can click the View button from the notification to see the file name and location in the Protected Storage. Additionally, they can click the Protected Storage icon from the Zero Trust Mode menu to open the Protected Storage section and view all file transfer notifications.
See image.
Upload Options: A user can upload a file in multiple different ways while in isolation, such as using the Upload File button in the Protected Storage and uploading files from their local machine to a website.
See image.

To learn more, see Using the Zero Trust Mode Menu in Native Browser Experience and Transferring and Viewing Files in Isolation.

Feature Available
Enhancements for End User Isolation Experience Session Indicator & Menu

The Zero Trust Mode icon that indicates a live isolation session for Zero Trust Browser hides an expandable menu for the user to access different functions:

The Protected Storage icon allows users to view all file transfers for the isolation session.
The Clipboard icon allows users to view notifications about clipboard functions and restrictions.
The Print icon allows users to view options and information for printing settings.
The Troubleshoot icon allows users to start a debug session, view network latency, access ip.zscaler.com, or export isolation session logs.
The Information icon allows users to view the settings configured by admins for an isolation profile. This includes user restrictions and disabled tools.

Clicking the checkmark Zero Trust Mode icon at the bottom of the menu collapses the options back under the floating icon.

See image.

To learn more, see Using the Zero Trust Mode Menu in Native Browser Experience.

July 31, 2026
Feature Available
Canada Region Added to Isolation Profiles in Private Access

Canada has been added as an isolation region in Zero Trust Browser. You can select the region when configuring isolation profiles for Private Access (ZPA).

See image.

To learn more, see Creating Isolation Profiles for Private Access.

July 23, 2026
Feature Available
Updated Docker Image for App Connector

The App Connector Docker image has been updated to use high ciphers for microdnf calls.

To learn more, see App Connector Software by Platform.

Feature Available
Updated Docker Image for Private Service Edge

The Private Service Edge for Private Access (ZPA) Docker image has been updated to use high ciphers for microdnf calls.

To learn more, see Private Service Edge Software by Platform.

Feature Available
Updated Images for App Connector, Private Service Edge, Private Cloud Controller, and Network Connector

Updated images for Red Hat Enterprise Linux 9 App Connector, Private Service Edge for Private Access (ZPA), Private Cloud Controller, and Network Connector are available for the following:

Amazon Web Services (AWS)
Google Cloud Platform (GCP)
Microsoft Azure
Nutanix AHV for App Connector and Private Service Edge
VMware for App Connector, Private Service Edge, and Private Cloud Controller

These image updates include a 4 GB boot partition that exceeds Red Hat's recommendations to help support seamless OS updates.

To learn more, see:

App Connector Software by Platform
Private Service Edge Software by Platform
Private Cloud Controller Software by Platform
Network Connector Software by Platform
July 20, 2026
Feature Available
Step-Up Authentication for Privileged Remote Access

Step-up authentication is supported for Privileged Remote Access (PRA) and enhances security by only allowing access to applications after users complete additional authentication. Conditional access is supported for step-up authentication in the Zscaler Admin Console.

To learn more, see Configuring Access Policies and Understanding Step-Up Authentication.

Feature in Limited Availability
Adaptive Access Engine Support for Diagnostics and Access Policies

An update was released to provide Adaptive Access Engine support for User Activity diagnostics and access policies. You can filter the User Activity diagnostics page by user profiles and adaptive access device profiles, and you can select Adaptive Access Profiles as a criteria when configuring access policies.

To learn more, see:

Understanding Adaptive Access Engine
Accessing User Activity Diagnostics
Configuring Access Policies
Feature in Limited Availability
Business-to-Business (B2B) Federation

B2B Federation supports secure sharing of resources between business partners, and allows organizations to establish trusted cross-partner relationships. You can create Partner Federation requests, manage incoming and outgoing requests, and manage federated partners that have established trust. After establishing trust between two organizations, admins can federate application segments to partners and enforce Zero Trust granular controls for shared resources and users. The same functionality is supported via the Private Access (ZPA) API.

See image.

To learn more, see:

Understanding Business-to-Business (B2B) Federation
About Federated Partners
About Pending Requests for Partners
Configuring Business-to-Business Federation
Federating Partners Using API
Federating Applications Using API
Obtaining Access Policy Details for Federating Applications Using API
July 16, 2026
Feature Available
Update App Connector Groups for Where Your Apps Are Served

You can edit App Connector groups on the Where are my apps being served from? page to resolve unknown app hosting and location details.

See image.

To learn more, see Viewing Where Your Apps Are Served.

July 14, 2026
Feature Available
journalctl Support for Remote Troubleshooting

Private Access (ZPA) supports the journalctl command for App Connectors, Private Service Edges, Private Cloud Controllers, and Network Connectors to collect service logs or full system logs for remote troubleshooting.

See image.

To learn more, see Accessing and Viewing Support Information or Configuring VPN Diagnostic Sessions.

July 13, 2026
Feature Available
Get Network Interfaces Support for App Connectors

Private Access (ZPA) supports the Get Network Interfaces command to collect a list of network interfaces used by an App Connector to help with remote troubleshooting.

See image.

To learn more, see Accessing and Viewing Support Information.

Feature Available
Network Settings Configuration for App Connectors

Network settings for App Connectors help improve administrative efficiency and support secure integration. You can configure settings to perform remote commands that enable SSH on the OS, and also update software interface settings across Private Access (ZPA) virtual machines, such as AWS, Azure, and GCP.

See image.

To learn more, see About App Connector Groups.


