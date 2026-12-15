# ZIA リリースノート

最終更新日時: 2026-12-15T23:17:02 UTC
ソースURL: https://help.zscaler.com/zia/release-upgrade-summary-2026

---

Internet & SaaS (ZIA) Help 
Release Notes 
Internet & SaaS Service Release Notes 
Release Upgrade Summary (2026)
Internet & SaaS (ZIA)
Release Upgrade Summary (2026)
Ask Zscaler

This article provides a summary of all new features and enhancements per Zscaler cloud for Zscaler Internet Access (ZIA). Zscaler will email a notification to your organization's registered support contacts approximately one week before your cloud is upgraded. To see scheduled maintenance updates for your cloud, visit the Trust Portal.

Select your Zscaler cloud:
zscaler.net
zscalerone.net
zscalertwo.net
zscalerthree.net
zscloud.net
zscalerbeta.net
Select a deployment date:
All
December 14, 2026
December 09, 2026
December 08, 2026
December 04, 2026
December 02, 2026
December 01, 2026
November 30, 2026
November 27, 2026
November 26, 2026
November 20, 2026
November 19, 2026
November 18, 2026
November 17, 2026
November 12, 2026
November 09, 2026
November 06, 2026
November 04, 2026
October 30, 2026
October 28, 2026
October 27, 2026
October 21, 2026
October 19, 2026
October 15, 2026
October 14, 2026
October 09, 2026
October 07, 2026
October 06, 2026
September 24, 2026
September 23, 2026
September 22, 2026
September 21, 2026
September 18, 2026
September 11, 2026
August 31, 2026
August 26, 2026
August 21, 2026
August 14, 2026
August 07, 2026
August 05, 2026
July 31, 2026
July 17, 2026
July 13, 2026
July 06, 2026
July 01, 2026
June 29, 2026
June 26, 2026
June 24, 2026
June 23, 2026
June 19, 2026
June 18, 2026
June 16, 2026
June 08, 2026
June 05, 2026
June 04, 2026
June 03, 2026
June 02, 2026
June 01, 2026
May 26, 2026
May 25, 2026
May 22, 2026
May 18, 2026
May 15, 2026
May 08, 2026
May 07, 2026
May 05, 2026
May 01, 2026
April 17, 2026
April 15, 2026
April 14, 2026
April 10, 2026
April 03, 2026
April 02, 2026
March 31, 2026
March 26, 2026
March 20, 2026
March 17, 2026
March 16, 2026
March 13, 2026
March 11, 2026
March 09, 2026
March 06, 2026
February 27, 2026
February 23, 2026
February 17, 2026
February 16, 2026
February 12, 2026
February 06, 2026
February 02, 2026
January 30, 2026
January 21, 2026
January 15, 2026
January 13, 2026
January 12, 2026
January 09, 2026
January 07, 2026

The following service updates were deployed to zscaler.net on the following dates.

December 14, 2026
Feature Available
Virtual Service Edge Support for KVM

Zscaler Virtual Service Edge support is extended to KVM-based hypervisors. You can deploy Virtual Service Edges on KVM, including Red Hat OpenShift and Proxmox VE in both cluster and standalone modes. As part of this update, you can download the KVM VM image from the Virtual Service Edges page.

To learn more, see Configuring Virtual Service Edge for Internet & SaaS: KVM.

December 09, 2026
Feature Available
Email Delivery Diagnostics and Alerting for Email DLP Insights

Email DLP Insights is enhanced to provide monitoring and data about email rejection and failure events from the next-hop email gateway for Outbound Email DLP (e.g., Mimecast, Proofpoint).

The following new filters and columns are added to the Email DLP Insights Logs to detect and alert for next-hop delivery failures and smart host errors:

Delivery Status
Error Code
Error Description
Failure Point

See image.

To learn more, see Email DLP Insights Logs: Columns and Email DLP Insights Logs: Filters.

December 08, 2026
Feature Available
Advanced SSPM Support for PingOne

Advanced SSPM supports a new platform, PingOne. You can onboard a PingOne tenant from the 3rd-Party App Governance Admin Portal.

See image.

To learn more, see Integrating with PingOne and Connecting Your Platforms to Advanced SSPM.

December 04, 2026
Feature Available
Google Cloud Platform Destinations for Advanced Traffic Capture

With Zscaler Traffic Capture Advanced, you can configure Google Cloud Platform (GCP) destinations for the Traffic Capture policy.

See image.

To learn more, see Configuring Settings for the Traffic Capture Policy.

December 02, 2026
Feature Available
Enhancement to EUN Templates for End User Notifications

Zscaler provides multiple language support for customized end user notification (EUN) messages. You can customize the Block and Caution notification messages that appear when an end user's activity triggers a Cloud App Control policy, URL Filtering rule, or File Type Control policy. English is the default language, but you can select your preferred language from the Language drop-down menu.

See image.

To learn more, see Configuring Browser EUN Template.

Feature Available
Support for Unknown File Type in Email DLP

The Outbound Email Data Loss Prevention (DLP) policy supports the Unknown file type as a value in the File Type criterion when you configure DLP rules. This option allows you to identify email attachments whose file type Zscaler cannot recognize and prevent those files from bypassing the configured DLP policies.

See image.

You can also filter and view the Unknown file type in Email DLP Insights Logs.

See image.

To learn more, see Configuring Outbound Email Policy Rules and Email DLP Insights Logs: Filters.

Feature Available
Support for User Offboarding

The User Offboarding feature helps reduce the risk of losing important documents or exposing sensitive information when an employee leaves the organization. It provides a structured process to manage shared access and transfer ownership of the departing employee’s documents.

Currently, this feature is available only for Google Drive.

To use this feature, select User Off-boarding at the time of onboarding your Google Drive tenants.

See image.

To learn more, see About User Off-Boarding, Configuring Ownership Transfer with User Off-Boarding, About SaaS Workflows, Adding SaaS Application Tenants, and Authorizing a Custom Zscaler Connector for Google Applications.

December 01, 2026
Feature Available
Support for Dedicated Geolocalized IP

The Dedicated Geolocalized IP feature allows global organizations to subscribe to dedicated geo IP addresses that are unique to the organization as well as mapped to the country of their choice. This feature enables users to forward traffic via dedicated source IP addresses to destinations that require the country's local source IP address for access. The dedicated geolocalized IP feature leverages Geo IP forwarding policies to forward traffic.

To learn more, see Configuring Forwarding Policy and Understanding Dedicated Geolocalized IP.

As part of this feature, the following enhancements are available in the Zscaler Admin Console:

Geolocalized IP

A new tab, Geolocalized IP, is added to the Infrastructure > Internet & SaaS > Dedicated IP page. This page lists the dedicated geo IP addresses provisioned for your organization by Zscaler for the countries you have selected.

To learn more, see About Dedicated Geolocalized IP.

Update to Forwarding Control Policy Endpoint

The Forwarding Control Policy endpoint category in the cloud service API includes a new endpoint, GET /geoLocalized, that enables you to retrieve a list of geolocalized IP addresses for an organization.

To learn more about each endpoint, see the API Reference and API Rate Limit Summary.

Feature Available
Support for New SSPM Controls for Microsoft 365

The number of SaaS Security Posture Management (SSPM) controls for Microsoft 365 in Advanced SSPM has been increased. There are 44 new SSPM controls supported for Microsoft 365.

You must add additional scopes for the new controls. Reauthorize the Zscaler defined or custom connector, so the scopes take effect on the controls.

To learn more, see Authorizing a Custom Zscaler Connector for Microsoft Applications and Permissions for Onboarding SaaS Apps for SSPM.

November 30, 2026
Feature in Limited Availability
Direct Traffic Forwarding to Internet & SaaS from Zero Trust Browser

Zero Trust Browser supports direct traffic forwarding to Internet & SaaS (ZIA) from the Enterprise Browser and Browser Extension, securing endpoints and closing security gaps in cases where traditional kernel agents cannot be deployed (e.g., unmanaged bring-your-own devices, contractors, and third-party vendors).

To learn more, see Forwarding Traffic to Internet & SaaS and Private Access from Zero Trust Browser.

November 27, 2026
Feature Available
Configure Alerts for Suspicious Detections

You can enable alerts for traffic that is identified as suspicious. When a detection occurs, the service generates a detection event and records the configured action. A suspicious detection alert does not mean that the traffic is confirmed malicious. To learn more, see Configuring the Advanced Threat Protection Policy.

Feature Available
New Advanced Threat Protection Controls for MCP Servers and Agentic AI Communication

You can now detect and block outbound requests when configuring Advanced Threat Protection policies in the Unauthorized Communication Protection section using the following fields:

Rogue or Vulnerable MCP Servers
Agentic AI Downloads

To block MCP servers and the use of Agentic AI tools, go to Cyberthreat Protection > Policy > Advanced Threat Protection > Unauthorized Communication Protection.

See image.

To learn more, see Configuring the Advanced Threat Protection Policies.

November 26, 2026
Feature Available
MTLS Inspection Policy Enhancement

When configuring advanced settings, you can enable the mTLS Inspection policy and select the URL categories to which the mTLS Inspection policy applies.

See image.

To learn more, see Configuring Advanced Settings.

November 20, 2026
Feature Available
Advanced SaaS Security Posture Management Support for Zoho

You can configure Advanced SaaS Security Posture Management (SSPM) for Zoho tenants. Select the SSPM Scan checkbox when onboarding a tenant to enable the Advanced SSPM scan capability for the specific tenant.

See image.

The SSPM Scan checkbox is available only when you have Advanced SSPM enabled for your tenant.

To learn more, see What Is Advanced Posture Management? and Adding SaaS Application Tenants.

Feature Available
DLP and Malware Support for Claude

You can create DLP and Malware Scanning policies for Claude under the Gen AI category.

To onboard your Claude application, go to Data Security > DSPM > SaaS Application Tenants, then click Add and choose Claude as a tenant.

See image.

To create DLP policies, go to Data Security > DSPM > SaaS DLP > Gen AI and define the policy criteria for your Claude application.

To create Malware Scanning policies, go to Data Security > DSPM > Malware Scanning > Gen AI and define the policy criteria for your Claude application.

To learn more, see:

Understanding SaaS Security Supported Capabilities
Adding SaaS Application Tenants
Configuring the Data at Rest Scanning DLP Policy with Content Inspection
Configuring the Data at Rest Scanning Malware Detection Policy
Feature Available
DLP Support for QR Code Dictionary

DLP supports the QR Code predefined dictionary, which detects images of QR codes in supported file types such as JPEG and PNG.

See image.

To learn more, see Understanding Predefined DLP Dictionaries.

Feature Available
Expanded File Type Support for File Type Control & Data Loss Prevention (DLP)

The following predefined file types have been added to File Type Control and Data Loss Prevention (DLP) policies for Inline, Endpoint, Outbound Email, and Data at Rest Scanning:

ABAP Behavior Definition Language (.abdl)
ABAP Core Data Services (CDS) (.acds)
ABAP Source Code (.abap)
ASP.NET Web Source (.asp, .aspx, .ascx, .asax)
Class Module File (.cls)
C++ Source (.cxx)
Electronic Business Card (.vcf)
Java Server Faces Script (.jsf)
Java Server Page (.jsp)
Java Server Pages Fragment (.jspf)
JVM Apache Groovy (.gsh, .groovy, .gvy)
Kotlin Script (.kts)
Kotlin Source (.kt)
PHP Source (.php)
R Statistical Script (.r)
TypeScript (.ts)
TypeScript+JSX (.tsx)

In addition to the common file types, the following file types are also supported in File Type Control and specific DLP policies:

File Type Control
DLP Rules without Content Inspection
DLP Rules with Content Inspection

To learn more, see Configuring the File Type Control Policy, Configuring DLP Policy Rules with Content Inspection, Configuring DLP Policy Rules without Content Inspection, Configuring Outbound Email Policy Rules, Configuring Endpoint DLP Policy Rules, and Configuring the Data at Rest Scanning DLP Policy with Content Inspection.

Feature Available
Filter SaaS Security Insights Logs for Deleted Activity

The Is Deleted filter is added to SaaS Security Insights Logs to help filter transactions associated with the Delete activity.

See image.

To learn more, see Understanding the Assets Report: Assets with Incidents, About the Activities Report, and About SaaS Security Insights Logs.

Feature Available
Metered API Labeling Support for Microsoft OneDrive and SharePoint

You can override an existing lower-priority MIP label to a higher-priority MIP label or vice versa with the Metered APIs for Labeling support.

To enable this, onboard your OneDrive and SharePoint tenants with the Metered APIs for Labeling option.

See image.

Further, create policies with the action, Apply MIP Label (Metered API), to apply a new label or override an existing one to your Microsoft Excel, Microsoft Word, and PDF file types.

Tenants onboarded with a Zscaler Defined connector can change their connector type to Custom and revalidate their tenant account to use this functionality.

To learn more, see Adding SaaS Application Tenants, Configuring the Data at Rest Scanning DLP Policy with Content Inspection, and Understanding the Assets Report: Assets with Incidents.

Feature Available
Support for New Predefined DLP Dictionaries

The following predefined Data Loss Prevention (DLP) dictionaries are supported for use in DLP policy rules:

Argentina National Identity Document (DNI)
Czech Republic Personal Identification Number
Kenya Passport Number
KRA Tax Registration PIN (Kenya)
Latvia Personal Identification Number
National Identification Number (Kenya)
Portugal Social Security Number (SSN)
Romanian Personal Identification Number
Tax Identification Number (Cyprus)
Telephone Number (Asia)
Venezuela Personal Identification Number

To learn more, see Understanding Predefined DLP Dictionaries.

November 19, 2026
Feature Available
Canada Isolation Region Updated to Montreal

The Canada region, available when configuring Internet & SaaS (ZIA) isolation profiles, was updated to Montreal.

See image.

To learn more, see Creating Isolation Profiles for Internet & SaaS.

Feature in Limited Availability
Zero Trust Exchange Agentic Operations

Zscaler introduces Zero Trust Exchange Agentic Operations, which exposes a Model Context Protocol (MCP) server over streamable HTTP to connect AI assistants with Zscaler services and perform various operations. Admins can inspect, troubleshoot, and manage Internet & SaaS (ZIA) policies and configurations using compatible AI assistants (e.g., Claude, ChatGPT, Devin, Cursor, Codex, and custom agents) through natural language interactions. API client registration and role assignment are managed using Authentication Service, with access governed by a two-layer role model that enforces the least privilege.

To learn more, see About Agentic Operations, Using Agentic Operations, and Administration and Reference.

November 18, 2026
Feature Available
Enhancements to Non-RFC Compliant HTTP Traffic

You can exempt URL categories, cloud applications, or cloud application categories from being blocked when traffic is not compliant with RFC HTTP protocol standards using the URL Category Exemptions for Non-RFC HTTP and Exempted Cloud Applications for Non-RFC HTTP fields respectively, on the Advanced Settings page.

See image.

To learn more, see Configuring Advanced Settings.

Enhancements to Advanced Settings APIs

New fields nonRfcHttpBypassUrlCategories and nonRfcHttpBypassWebApp are available for the AdvancedSettings model referenced by the /advancedSettings APIs.

To learn more, see Advanced Settings.

November 17, 2026
Feature Available
Support for New SSPM Controls for Docusign

The number of SaaS Security Posture Management (SSPM) controls for Docusign in Advanced SSPM has been increased. There are 17 new SSPM controls supported for Docusign.

Existing tenants must reauthenticate the connector for these additional posture controls.

Feature Available
Zscaler Default Intermediate CA Certificate: EC-256 Hybrid Support

The Zscaler Default Intermediate CA Certificate chain now supports EC-256 for SSL/TLS Inspection. The short-lived issuing CA and server certificate have been migrated to EC-256, while the Zscaler root certificate and Zscaler Default Intermediate CA Certificate remain RSA 2K and are unchanged.

During SSL/TLS Inspection, clients that support EC-256 automatically receive an EC-256 server certificate. Clients that do not support EC-256 continue to receive an RSA 2K server certificate; no action or configuration changes are required.

This update provides stronger security while maintaining full backward compatibility with the existing Zscaler Default RSA 2K certificate chain, ensuring a seamless experience with no disruption to SSL/TLS Inspection.

To learn more, see About Intermediate CA Certificates, and Choosing the CA Certificate for SSL/TLS Inspection.

November 12, 2026
Feature in Limited Availability
Support for SSL/TLS Inspection on PQC KEM Algorithms

Zscaler supports real-time inline inspection for Post-Quantum Cryptography (PQC) traffic. Zscaler's cloud-native solution ensures full visibility and threat protection for quantum-safe algorithms without performance impact. It supports hybrid PQC Key Encapsulation Mechanism (KEM) algorithms for full SSL/TLS decryption and deep inspection in TLS 1.3:

SecP256r1MLKEM768
SecP384r1MLKEM1024
X25519MLKEM768

You can view insights and logs for traffic based on hybrid PQC KEM algorithms and further filter them to see if they were SSL/TLS inspected on the Web Insights and Web Insights Logs pages.

See image in Insights.

See image in Logs.

To learn more, see Understanding the Post-Quantum Cryptography Visibility Report, Viewing the Post-Quantum Cryptography Visibility Report, About Insights and About Insights Logs for Web.

November 09, 2026
Feature in Limited Availability
Zscaler Data Security Add-in for Outlook

To enable this feature for your organization, contact Zscaler Support.

The Zscaler Data Security Add-in for Outlook (aka Zscaler Outlook Add-in) protects outbound email content before messages ever leave a user's inbox. By identifying sensitive content and enforcing Outbound Email Data Loss Prevention (DLP) policies in real time, the add-in helps your organization prevent data loss and support compliance. Unlike legacy SMTP relay or Component Object Model (COM) plug-in approaches, the Zscaler Outlook Add-in is a SaaS-based solution that delivers immediate inline enforcement, reducing rework and improving user experience. The add-in supports the Outlook Windows application, as well as Exchange Online.

You can use the following basic workflow to enable the Outlook Add-in for your organization:

1. Contact Zscaler Support to enable the add-in.
2. Add an Exchange tenant.
3. Install Zscaler Endpoint DLP on endpoints.
4. Configure the Exchange server.
5. Configure policy rules.
6. Use the Outlook app or Exchange Online.
Email DLP Insights Logs

The following filters and columns are available in the Email DLP Insights Logs:

Filters: Outlook Addin Logs and Justification Reason
Column: Justification Reason

See image.

To learn more, see Configuring the Zscaler Data Security Add-in for Outlook, Email DLP Insights Logs: Columns, and Email DLP Insights Logs: Filters.

Enhancements to Outbound Email DLP Policy Endpoints

New fields outlookAddInMode, recipientScopes, and externalRecipientThreshold are available in the EmailDlpRule model referenced by the Outbound Email DLP Policy APIs.

To learn more, go to EmailDlpRule from Outbound Email DLP Policy.

November 06, 2026
Feature Available
Bandwidth Control Support for the HTTP/2 Protocol

Bandwidth Control takes effect for HTTP/2 protocol traffic in addition to the existing protocols already supported.

To enable this feature, contact Zscaler Support.

To learn more, see About Bandwidth Control, Configuring the Bandwidth Control Policy, and Adding Rules to the Bandwidth Control Policy.

Feature in Limited Availability
Enhancements for End User Isolation Experience

Enhancements have been made to several features of the end user isolation experience. Depending on your isolation profile settings, you can explore the following features and functionalities in the Zero Trust Mode menu during an isolated session:

Clipboard: Use clipboard functions (e.g., copy and paste) and view notifications about clipboard restrictions. To learn more, see Using Clipboard in Isolation.
Translate: Translate the entire web page or selected text from the web page into your preferred language. To learn more, see Understanding Language Translate for Isolation.
Find: Search text within the web page.
Troubleshoot: View network latency and export isolation session logs. To learn more, see Accessing Network Latency in Isolation.

See image.

To learn more, see Using the Zero Trust Mode Menu in Native Browser Experience.

November 04, 2026
Feature Available
Advanced SSPM Support for Adobe Acrobat Sign

Advanced SSPM supports a new platform, Adobe Acrobat Sign. You can onboard an Adobe Acrobat Sign tenant from the 3rd-Party App Governance Admin Portal.

See image.

To learn more, see Integrating with Adobe Acrobat Sign and Connecting Your Platforms to Advanced SSPM.

Feature Available
Advanced SSPM Support for Kintone

Advanced SSPM supports a new platform, Kintone. You can onboard a Kintone tenant from the 3rd-Party App Governance Admin Portal.

See image.

To learn more, see Integrating with Kintone and Connecting Your Platforms to Advanced SSPM.

October 30, 2026
Feature Available
Increased Archive Scan Depth with Advanced Sandbox

With Advanced Sandbox, you can scan archive files with up to 10 nested archives for threats. To increase the archive scan depth, contact your Zscaler Account team.

To learn more, see About Sandbox.

Feature in Limited Availability
Enterprise Browser for Mobile

Enterprise Browser for Zero Trust Browser is available as a native mobile application for iOS, iPadOS, and Android. On a personal or corporate phone or tablet, the Enterprise Browser mobile app provides a governed workspace that enforces policy, prevents data loss, and protects users from everyday browser-based threats.

See image.

Distribution of the app depends on whether the device is personal, corporate managed, or enrolled in a bring-your-own-device (BYOD) program. Users can install the app from the App Store or Google Play, or admins can push the app to users via your organization's Mobile Device Management (MDM) or Mobile Application Management (MAM) platform.

To learn more, see Understanding Enterprise Browser for Mobile.

October 28, 2026
Feature Available
Test Domains for DNS Control Policy Validation

Zscaler provides a set of standardized, immutable test FQDNs to validate DNS Control policies. These FQDNs maintain persistent categorization, allowing users to verify that DNS Control policies are applied as intended.

To learn more, see DNS Test Domains.

October 27, 2026
Feature Available
Enhancement to Key Length for Custom Certificate

On the Intermediate CA Certificates page (Internet Access > Resources > SSL Intermediate Certificate), you can configure the Software Protection Intermediate CA Certificate and Cloud HSM Intermediate CA Certificate with the key sizes RSA 2048 and EC P-256.

See image.

To learn more, see Configuring Software Protection Intermediate CA Certificate, and Configuring Cloud HSM Intermediate CA Certificate.

You can create an SSL/TLS Inspection policy with RSA 2K and ECDSA certificates under the Intermediate CA Certificate category (Internet Access > Policy > SSL/TLS Inspection > Add Rule > Action > Intermediate CA Certificate).

To learn more, see Configuring SSL Inspection Policy.

October 21, 2026
Feature Available
Configuring Outbound Email DLP Policy Rules to Match Only Specified Engines

The Zscaler Outbound Email Data Loss Prevention (DLP) policy supports the Match Only option to specify whether the Zscaler service takes action on sensitive content based on the engines associated with a single rule or on multiple overlapping rules.

When you enable this option, the Zscaler service takes action on message content only when it contains sensitive data that exclusively matches the engines selected for the rule. When you disable this option, the Zscaler service takes action on message content based on the engines associated with the rule, but it can also consider additional content that matches engines in other rules so that more or less restrictive policies can take effect.

See image.

To learn more, see Configuring Outbound Email Policy Rules and DLP Policy Configuration Example: Match Only.

Feature Available
Software Upgrade for Viewing Files in Isolation

The software used to render and view files in isolation was upgraded to Apryse WebViewer 12.1.1.

To learn more, see Transferring and Viewing Files in Isolation.

October 19, 2026
Feature Available
Azure Cloud Storage Destinations for Traffic Capture for NDR

With Zscaler Traffic Capture for Network Detection and Response (NDR), you can configure Microsoft Azure cloud storage destinations for the Traffic Capture policy.

See image.

To learn more, see Configuring Settings for the Traffic Capture Policy.

Feature Available
Traffic Capture Settings Endpoints

You can create, update, and retrieve Traffic Capture settings for an organization, and validate connectivity to a cloud storage provider before creating or updating your organization's Traffic Capture settings using the following endpoints:

GET /pcapSettings
POST /pcapSettings
PUT /pcapSettings/{id}
POST /pcapSettings/testConnection

To learn more about each endpoint, see the API Reference and API Rate Limit Summary.

October 15, 2026
Feature Available
Increased File Size Support for Advanced Detections

With the Advanced Detections package for Advanced Sandbox, you can analyze EXE and DLL files with sizes up to 200 MB.

To learn more, see About Sandbox.

October 14, 2026
Feature Available
Granular Action for Cloud Applications

You can granularly control login access for specific cloud applications. The Login granular action has been added to the following Cloud App Control policy rules:

AI & ML Applications: Controls ChatGPT login for either all domains or specific domains (using domain profiles).
Collaboration and Online Meetings: Controls login access for:
Slack: Either all domains or specific domains (using domain profiles).
Nulab: All domains.
System & Development: Controls GitHub login for all domains.
File Sharing: Controls Box login for all domains.
IT Services: Controls logins for either all domains or specific domains (using domain profiles) for:
Gmail, Google Drive, Google Gemini, and YouTube (via Google Login Services)
Yahoo Mail (via Yahoo Login Services)
Social Networking: Controls logins for all domains for X (formerly Twitter) and Facebook.
Productivity and CRM Tools: Controls Zendesk login for all domains.

See image.

To learn more, see Adding Rules to the Cloud App Control Policy.

Feature Available
Outbound Email DLP Support for Scanning Email Headers

Zscaler Outbound Email Data Loss Prevention (DLP) supports scanning email headers to look for sensitive data. As part of your outbound email DLP policy rules, you can specify Email Headers as one of the Content Locations scanned by the Zscaler service.

See image.

To learn more, see Configuring Outbound Email Policy Rules.

Feature Available
SaaS Authenticated Username and Email Recipients Information in Logs

Two new columns, SaaS Authenticated Username and Email Recipients, are available on the Web Insights Logs page.

See image.

To learn more, see Web Insights Logs: Columns.

Feature Available
Support for Docusign in Tenant Profile

The Tenant Profiles feature is extended to the Docusign application. This allows you to provide access to specific application IDs for Docusign.

See image.

To learn more, see Adding Tenant Profiles.

Docusign Application Support to Tenancy Restriction Profile APIs

A new enum, DOCUSIGN, is added to the appType field of the TenancyRestrictionProfile model referenced by the GET /tenancyRestrictionProfile and GET /tenancyRestrictionProfile/{profileId} APIs.

To learn more, go to TenancyRestrictionProfile model from Cloud App Control Policy.

Feature Available
Support for Israel National ID Endpoint DLP Dictionary

The Israel National Identification Number predefined Data Loss Prevention (DLP) dictionary is now supported for use in Endpoint DLP policy rules.

To learn more, see Understanding Predefined DLP Dictionaries.

Feature Available
Support for New Predefined DLP Dictionaries

The following predefined Data Loss Prevention (DLP) dictionaries are now supported for use in Endpoint DLP policy rules:

National Identification Number (Turkey)
Permanent Account Number (India)
United Kingdom Tax Identification Number

To learn more, see Understanding Predefined DLP Dictionaries.

October 09, 2026
Feature Available
Transaction Message in SaaS Insights Logs

A new filter and column, Transaction Message, is available on the SaaS Insights Logs page for File application category to view and filter failed SaaS application transactions based on error type.

See image.

To learn more, see About SaaS Security Insights Logs.

October 07, 2026
Feature Available
Enhancement to Filters in 3rd-Party App Governance and Advanced SSPM

The Notes filter is added to the Posture and Apps pages. You can use this filter option to filter the controls and apps displayed on these pages based on whether they have notes added to them.

See image.

To learn more, see About Posture and About the App Inventory.

October 06, 2026
Feature Available
Endpoint DLP 26.08 Enhancements and Fixes
Expanded Device Control Support for Portable Devices, CD/DVD, and Floppy Disks
DLP Intent Visibility Into Suspicious User Behavior
Inbound Visibility for Sensitive Files Entering Endpoints
Refreshed User Investigation Overview
CSV Export for Application Inventory
DLP Operational Visibility for macOS Full Disk Access Gaps
IDM Enhancements for DLP Engine Selection and Full-Folder Indexing
Configuration Options for OCR, Exclusions, Scan Throttling, and Reporting
Feature Available
Enhancements to Shadow IT Report

The Shadow IT Report shows information about the application's hostname and when it was first and last accessed under three new columns:

Hostnames
First Accessed
Last Accessed

See image.

To learn more, see About the Shadow IT Report.

September 24, 2026
Feature Available
Increased Sublocations Limit for a Location

You can add up to 16K sublocations per location.

To learn more, see Configuring Sublocations and Ranges and Limitations.

September 23, 2026
Feature Available
Support for New SSPM Controls for Google Workspace

The number of SaaS Security Posture Management (SSPM) controls for Google Workspace has been increased. There are 53 new cloud identity controls and 7 new mobile device controls that are supported for Google Workspace.

You must add additional OAuth scopes for the new controls.

To learn more, see Authorizing a Custom Zscaler Connector for Google Applications.

September 22, 2026
Feature Available
Support for Personal Email Detection in Outbound Email DLP Policy

The Zscaler service supports configuring your Outbound Email Data Loss Prevention (DLP) policy rules to include detection of personal email addresses. When you select this option, the rule detects when end users attempt to send sensitive data to their personal email address by matching the user’s organizational name with recipient names on external email domains (e.g., Gmail or Yahoo). This option ensures that the rule is enforced only when the recipient is the sender’s personal email address.

See image.

A filter and column, Personal Email, is added to the Email DLP Insights Logs page to display the user’s personal email address when the email is sent to the user's personal email address.

See image.

To learn more, see Configuring Outbound Email Policy Rules, Email DLP Insights Logs: Filters, and Email DLP Insights Logs: Columns.

September 21, 2026
Feature Available
Support for Selective Monitoring for Slack Workspaces

You can choose to monitor specific workspaces within your Slack enterprise account for DLP and Malware scanning using a custom connector. While onboarding your Slack tenant, authorize Zscaler service via a custom connector with necessary permissions.

See image.

Additionally, on the Scan Configuration page, you can see a new option, Chat Bots. You can choose to either include or exclude chatbots from the scan.

See image.

To learn more, see Adding SaaS Application Tenants, Authorizing a Custom Zscaler Connector for Slack, About SaaS Security Scan Configuration, and Configuring SaaS Security Scan Schedules.

Feature in Limited Availability
Unified Role-Based Access Control for Internet & SaaS

Internet & SaaS (ZIA) supports Unified Role-Based Access Control (RBAC). Administrators can now view, create, and manage Internet & SaaS roles centrally on the Role Management page (Administration > Role Management > Role Management).

The existing Internet & SaaS Role Management page is deprecated if you use Unified RBAC.

To access Unified RBAC, contact your Zscaler Account team.

To learn more, see About Role Management.

September 18, 2026
Feature Available
DLP and EDM Support for NFKC Normalization

To enable this feature for your organization, contact Zscaler Support.

As part of Zscaler Data Loss Prevention (DLP) phrase matching and Exact Data Match (EDM) indexing, the Zscaler service supports Normalization Form Compatibility Composition (NFKC). During DLP processing and EDM indexing, the Zscaler service converts all recognized unicode full-width characters into half-width characters, as in the following examples:

Original Full-Width Characters	Converted Half-Width Characters
テラシマハルカ	ﾃﾗｼﾏﾊﾙｶ
①	1
ＡＢＣＤＥ	ABCDE
ＣＤＥＦ　ＡＢＣ　３４５	CDEF ABC 345

To learn more, see About Data Loss Prevention and About Exact Data Match.

Feature Available
Enhancement to Browser Control Policy

You can create policies, configure browser control, and configure HTTP header control for the Brave browser. As part of this update, the Brave browser is supported in the following locations:

Cloud App Control Policy: In the User Agent criterion of the Add Rule page.

See image.

SSL/TLS Inspection Policy: In the User Agent criterion of the Add Rule page.

See image.

URL Filtering Policy: In the User Agent criterion of the Add Rule page.

See image.

Browser Control: In the Browser Blocking section.

See image.

HTTP Header Control: In the Browser field of the User Agent HTTP header.

See image.

Feature Available
Security Fixes

The Internet & SaaS (ZIA) File Type Control evaluation rule no longer allows a potential evasion of File Type Control policies (CVE-2026-25684).

Feature Available
Support for AI Transcript and Summary for a Zoom Tenant

You can onboard a Zoom tenant enabled with the Data at Rest Scanning Data Loss Prevention (DLP) and Malware functionality to scan two additional content types: AI transcript and AI meeting summary.

You must enable AI Companion for your Zoom account to generate transcripts and summaries.

To enable the AI Transcripts and Summaries capability for an existing tenant, you must add additional scopes, subscribe to additional transcript and summary webhook events, and reauthorize the tenant.

To learn more, see Adding SaaS Application Tenants.

Feature Available
Support for User Group Filter in Logs

You can filter logs for specific user groups. As part of the update, the following changes are available in the Zscaler Admin Console:

The User Group filter is added to the following Insights Logs pages:

Web Insights Logs
Firewall Insights Logs
DNS Insights Logs
SaaS Security Insights Logs
Endpoint DLP Insights Logs
Email DLP Insights Logs

See image.

The User Group filter is available when configuring Dashboard and Interactive Report widgets.

See image.

The following data types are available under the Web data class in the Interactive Reports:

URL Filtering Policy
Cloud App Control Policy

To learn more, see Web Data Types and Filters, Mobile Data Types and Filters, Firewall Data Types and Filters, and DNS Data Types and Filters.

September 11, 2026
Feature Available
Update to Add SaaS Application Tenant Page

When onboarding a Software as a Service (SaaS) application tenant, you can no longer select the App Governance functionality. If you select the SaaS Security Posture Management (SSPM) Scan checkbox for applications that support App Governance, you can scan both SSPM security checks and SSPM 3rd-party add-ons.

See image.

To learn more, see Adding SaaS Application Tenants.

August 31, 2026
Feature Available
Cloud App Control Policy: Upload Action for Google Gemini

The Cloud App Control policy supports granular upload action for the Google Gemini application. This allows you to control the upload action for Google Gemini or instances of it. As part of this change, the Uploading granular action is added to the Allow application access in the Add/Edit AI & ML Rule window.

See image.

To learn more, see Adding an AI & ML Applications Rule for Cloud App Control.

August 26, 2026
Feature Available
Support for New Match Type on Custom DLP Dictionaries

Custom Data Loss Prevention (DLP) dictionaries support near and not near proximity. This functionality helps you define how close (in bytes) phrases from phrase groups must be for a dictionary to detect and count them as a match.

See image.

To learn more, see Adding Custom DLP Dictionaries.

August 21, 2026
Feature Available
Added Support for Enhanced Dictionaries and Sub-Dictionaries

The Zscaler service supports the following predefined Data Loss Prevention (DLP) dictionaries:

Enhanced Credentials and Secrets
Enhanced International Bank Account Number (IBAN)
Enhanced Passport Number (Asia)
Enhanced Passport Number (European Union)

The parent dictionaries contain predefined sub-dictionaries, and each sub-dictionary can be individually referenced in your DLP engines.

On the DLP Dictionaries & Engines page (Policies > Data Protection > Common Resources > DLP Dictionaries & Engines), you can expand each dictionary's section to see its sub-dictionary. You can configure each of the individual sub-dictionaries to set the Confidence Score Threshold, Proximity Length, and any Custom High Confidence Phrases.

See image.

The Enhanced dictionaries for Credentials and Secrets, Driver License (US), International Bank Account Number, Passport Number (Asia), and Passport Number (European Union) are not supported for Endpoint DLP.
The legacy dictionaries for Credentials and Secrets, Driver License (US), International Bank Account Number, Passport Number (Asia), and Passport Number (European Union) have been replaced, but not deprecated, by the Enhanced Credentials and Secrets, Enhanced Driver License (US), Enhanced International Bank Account Number, Enhanced Passport Number (Asia), and Enhanced Passport Number (European Union) predefined dictionaries.

To learn more, see Understanding Predefined DLP Dictionaries.

Feature Available
Cloning of Predefined DLP Sub-Dictionaries

You can clone predefined Data Loss Prevention (DLP) sub-dictionaries. Predefined DLP sub-dictionaries are hierarchical child dictionaries associated with predefined DLP dictionaries. Cloning a predefined DLP sub-dictionary creates a separate copy that you can customize with different confidence score thresholds and other dictionary-specific parameters without modifying the original sub-dictionary.

See image.

To learn more, see Cloning Predefined DLP Dictionaries.

Feature Available
DLP Support for Credit Card Image Dictionary

DLP now supports the Credit Card Image predefined dictionary, which detects images of credit cards in supported file types such as JPEG and PNG.

See image.

To learn more, see Understanding Predefined DLP Dictionaries.

Feature Available
New File Type Support for Outbound Email DLP Policy

The Outbound Email Data Loss Prevention (DLP) policy now supports Microsoft TNEF files. The file type is available when creating Outbound Email DLP policies without content inspection:

See image.

To learn more, see Configuring Outbound Email Policy Rules.

Feature Available
Secure Email Gateway Support in Outbound Email DLP Policies

You can use Zscaler Outbound Email Data Loss Prevention (DLP) policies with your secure email gateway (SEG) to prevent the exfiltration of sensitive data by enforcing policy rules on email content sent to external domains, including content in subject lines, body text, and attachments. As part of your larger DLP strategy, Zscaler Outbound Email DLP for SEGs lets you use the same DLP policy tools that you already use across other channels (i.e., Inline Web DLP, Endpoint DLP, and SaaS Security Data at Rest Scanning DLP), eliminating the need for different DLP point solutions and the operational overhead involved in maintaining those solutions. Additionally, you can monitor outbound email activity with dashboards, reports, and NSS feeds. This enhancement supplements existing Outbound Email DLP support for Microsoft Exchange and Gmail.

Because of recent enhancements to next-hop validation that enforce stricter security checks during SMTP connections, the Zscaler service:

Strictly enforces SSL/TLS for secure SMTP connections.
Performs server certificate validation that requires the presented certificate to be valid and trusted.
Does not allow self-signed, expired, or otherwise invalid certificates.

As you set up Email tenants in the Zscaler Admin Console (Policies > Data Protection > Policy > Email Tenants), you have the option to select an SEG tenant.

See image.

To learn more, see Adding Email Tenants and Configuring SEGs for Zscaler Outbound Email DLP.

Feature Available
Support for Claude in Tenant Profile

The Tenant Profiles feature is extended to the Claude application. This allows you to provide access to specific workspace IDs for Claude.

See image.

To learn more, see Adding Tenant Profiles.

Claude Application Support to Tenancy Restriction Profile APIs

A new enum, CLAUDE_AI, is added to the appType query parameter in the GET /tenancyRestrictionProfile/app-item-count/{appType}/{itemType} endpoint. CLAUDE_AI is also added to the appType field of the TenancyRestrictionProfile model referenced by the tenancy restriction profile APIs.

To learn more, go to TenancyRestrictionProfile model and GET /tenancyRestrictionProfile/app-item-count/{appType}/{itemType} from Cloud App Control Policy.

August 14, 2026
Feature Available
Configure DLP Cloud-to-Cloud Incident Forwarding for Microsoft Azure with Private Key

You can now authenticate Microsoft Azure using a private key when configuring DLP Cloud-to-Cloud Incident Forwarding. Private key authentication uses an Azure app registration certificate to authenticate without storing a client secret.

See image.

To learn more, see Configuring DLP Cloud-to-Cloud Incident Forwarding for Microsoft Azure.

Feature Available
Enhancements to Cloud-to-Cloud DLP Incident Receiver Endpoints

A new query parameter excludeDisabledC2CForwarding is available for the GET /cloudToCloudIR, GET /cloudToCloudIR/lite, and GET /cloudToCloudIR/count APIs. Also, a new field, featuresSupported is added to the C2CIncidentReceiver referenced by the Cloud-to-Cloud DLP Incident Receiver APIs, providing the list of features supported by the Cloud-to-Cloud DLP Incident Receiver endpoints.

To learn more, go to /cloudToCloudIR from Data Loss Prevention.

Feature Available
Support for External Link Expiration in Google Drive

You can set a periodic or custom expiration period for your Google Drive links (internal or external). Access to the files is automatically revoked after the expiration period.

In the Edit DLP rule window, four new actions with expiration have been added:

Remove Collaborators After Expiry
Remove External Sharing Links After Expiry
Remove Internal Sharing Links After Expiry
Remove Sharing After Expiry

See image.

Additionally, you can also set manual expiration for Google Drive under Remediation Actions on the SaaS Assets with Incidents page.

To learn more, see:

Configuring the Data at Rest Scanning DLP Policy with Content Inspection
Configuring the Data at Rest Scanning DLP Policy without Content Inspection
Understanding SaaS Security API Supported Capabilities Draft
Understanding the Assets Report: Assets with Incidents
Enhancements to the SaaS Security Data at Rest Scanning Data Loss Prevention (DLP) APIs

Enum values OFLCASB_DLP_REMOVE_COLLABORATORS_EXPIRY, OFLCASB_DLP_REMOVE_SHARING_EXPIRY, OFLCASB_DLP_REMOVE_INTERNAL_LINK_SHARE_EXPIRY, and OFLCASB_DLP_REMOVE_EXTERNAL_LINK_SHARE_EXPIRY are added to the action field in the CASBDlpRule model referenced by the /casbDlpRules APIs. For a Google Drive tenant, these enum values allow you to:

remove collaborators after expiration
remove sharing after expiration
remove internal sharing links after expiration
remove external sharing links after expiration

Additionally, two new fields, fileSharingExpiryTimeType and fileSharingExpiryTime are available in the CASBDlpRule model referenced by the /casbDlpRules APIs. These fields are required to set the file sharing expiration period. To learn more, go to the CASBDlpRule model from SaaS Security API.

August 07, 2026
Feature Available
Enhancement to IDM Profile Endpoints

The profileId field in the IdmProfile object used by the /idmprofile APIs provides an enhanced limit to the Indexed Document Match (IDM) profile index tool template, increasing from 64 to 512.

Feature Available
New Network Applications in Firewall Control

The Zscaler service extends support to identify the following new network applications:

WARP under the Tunneled Traffic category
DOQ, DOH3, STOMP, and AMQP under the Network Service category

You can view these apps on the Network Applications page and configure them in Firewall Filtering rules to identify and manage associated traffic.

To learn more, see About Network Applications.

Feature Available
Support for Go to File Action for Salesforce

The Go to File action enables you to easily navigate to the location of a violated file in Salesforce.

See image.

To learn more, see Understanding the Assets Report: Assets with Incidents.

Feature Available
Support for Jira Application Label in SaaS Security Data at Rest Scanning DLP Policies

The SaaS Security Data at Rest Scanning DLP Policies support a new action that allows you to apply Jira Application Labels when creating SaaS Security Data at Rest Scanning DLP Policy rules in the Zscaler Admin Console by going to Policies > Data Protection > Policy > Out-of-Band CASB and selecting the Data Loss Prevention tab. Tenants support the Apply Jira Classification Label Action for DLP rules with the ITSM Application.

To learn more, see Configuring the Data at Rest Scanning DLP Policy with Content Inspection Configuring the Data at Rest Scanning DLP Policy without Content Inspection, and Understanding SaaS Security Supported Capabilities.

Feature Available
WebSocket Inspection Enhancements

Zscaler inspects bidirectional WebSocket traffic across applications, allowing you to extend security and data protection controls to these communications. This inspection applies to WebSocket traffic carrying supported content. Advanced inspection scenarios, including support for other payload types, might require application-specific support (e.g., Microsoft Copilot or Grammarly).

To learn more, see Configuring the URL Filtering Policy, Adding Rules to the Bandwidth Control Policy, Web Insights Logs: Filters, Mobile Insights Logs: Filters, and Configuring the Firewall Filtering Policy.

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

The Protec
