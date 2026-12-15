# ZDX リリースノート

最終更新日時: 2026-12-15T23:17:02 UTC
ソースURL: https://help.zscaler.com/zdx/release-upgrade-summary-2026

---

Digital Experience (ZDX) Help 
Release Notes 
Release Upgrade Summary (2026)
Digital Experience (ZDX)
Release Upgrade Summary (2026)
Ask Zscaler

This article provides a summary of all new features and enhancements per Zscaler cloud for Digital Experience (ZDX). Zscaler will email a notification to your organization's registered support contacts approximately one week before your cloud is upgraded. To see scheduled maintenance updates for your cloud, visit the Trust Portal.

Select your Zscaler cloud:
zdxcloud.net
zdxbeta.net
Select a deployment date:
All
December 01, 2026
November 30, 2026
November 18, 2026
October 19, 2026
October 06, 2026
September 28, 2026
September 21, 2026
September 04, 2026
September 02, 2026
August 21, 2026
August 11, 2026
August 07, 2026
July 16, 2026
June 29, 2026
June 18, 2026
June 17, 2026
June 16, 2026
June 12, 2026
May 08, 2026
April 08, 2026
March 06, 2026
February 27, 2026
February 20, 2026
February 06, 2026
January 16, 2026

The following service updates were deployed to zdxcloud.net on the following dates.

December 01, 2026
Feature in Limited Availability
Auto-Deploy ZDX Wizard

For first-time Digital Experience (ZDX) admins, you can deploy ZDX in a wizard to start monitoring applications and their Digital Experience if you:

Have never deployed ZDX.
Have ZDX Standard subscription.

Access the Auto-Deploy ZDX Wizard in the Zscaler Admin Console from the following locations:

Experience Center Landing Page > Learn More

See image.

Navigation Menu > Digital Experience > Overview or Learn More

See image.

Use the Auto-Deploy ZDX Wizard to start monitoring Digital Experience for your users and their applications.

See image.

To learn more, see Using the Auto-Deploy ZDX Wizard.

November 30, 2026
Feature Available
Remediation Settings Enhancement

Configure the Remediation Settings to check the PowerShell Execution Policy based on strictness level.

See image.

To learn more, see Configuring Remediation Settings.

November 18, 2026
Feature Available
Additional Predefined Applications

The following applications are being added as Predefined Applications:

ChatGPT
Claude
Google Docs
Google Drive
Gemini
Gmail
Google Account
Google Meet
Google Meet Lens
Microsoft Copilot
Network App
Slack

To learn more, see Predefined Applications for ZDX.

Feature Available
Capabilities in the Device Details

View the Zscaler Client Connector and ZDX Module versions for specific features on the Capabilities tab of the Device Details.

See image.

To learn more, see Evaluating User Details.

October 19, 2026
Feature Available
VIP Tag

Tag a user or user group as a Very Important Person (VIP) to organize and filter for high-impact users.

See image.

Filter for VIPs in dashboards or overviews to monitor their Digital Experience.

See image.

To learn more, see Tagging Users as VIP Users.

October 06, 2026
Feature Available
ZDX GraphQL API

Digital Experience (ZDX) supports a GraphQL API that integrates with the Zscaler Analytics API. Accessible via the unified OneAPI gateway, this GraphQL-based API enables you to programmatically query ZDX-related data and extract insights across devices and device events.

To learn more, refer to:

API Reference
Rate Limiting
Response Codes
Working with the ZDX GraphQL API
September 28, 2026
Feature Available
Real User Monitoring Enhancements

Real User Monitoring (RUM) includes the following enhancements:

Support for Single-Page Applications (SPAs).

See image.

For the Waterfall Analysis page:
View route changes and interactions in the User Page Load / Navigation / Interaction Summary (previously called User Page Load Time Summary).
Additional fields to gather page data:
Method
Remote Address
Type
Transfer Size
Request Header Size

From the Device Details page and if the user is a RUM user, there are two additional navigation pathways to the Waterfall Analysis page.

See image.

To learn more, see Understanding Real User Monitoring and Evaluating Application Details.

The RUM browser extension must be version 0.1.39 or later to support SPAs.

Browser Extension Version 0.1.39

Zscaler released Browser Extension version 0.1.39 of RUM to include the following:

Supports RUM metrics for SPAs.
Fixes an issue where a badge appears in the browser for a disabled or removed domain from the RUM policy.
Fixes an issue where the Waterfall Analysis and the browser’s HTTP Archive (HAR) data did not match.
Fixes an issue where RUM warning messages appear if the application is not configured as a RUM application.

To update to the latest version, refer to:

Chrome Web Store - Zscaler Real User Monitoring (RUM)
Microsoft Edge Add-ons - RealTimeUserMonitoring
September 21, 2026
Feature in Limited Availability
Unified Role-Based Access Control for Digital Experience

The Digital Experience (ZDX) Role supports Unified Role-Based Access Control (RBAC). Administrators can now view, create, and manage ZDX roles centrally on the Role Management page (Administration > Role Management > Role Management).

See image.

The existing ZDX Role Management page is deprecated if you use Unified RBAC.

To learn more, see About Role Management and Adding ZDX Roles.

September 04, 2026
Feature Available
Ability to Filter by Zscaler Service Location

The ability to filter by Zscaler service locations has been added to select dashboards.

See image.

To learn more, see the following:

Monitoring the Applications Overview
Monitoring the Network Intelligence Dashboard
Monitoring the Performance Dashboard
Monitoring the Users Overview
Feature Available
Device Count Enhancement

The device count includes when a device is shared among multiple users.

See image.

To learn more, see Viewing Device Events Reports.

September 02, 2026
Feature Available
ZAgent Skills for Digital Experience

ZAgent is powered by agentic AI to enhance the capabilities of the AI virtual assistant. ZAgent is dedicated to troubleshooting multistep tasks, answering complex questions, and analyzing data metrics about your organization. You can select a predefined agent to jumpstart your AI workflow to troubleshoot issues, access Zscaler's knowledge base, and analyze data about your organization.

Copilot is replaced by ZAgent to enhance your AI experience and deliver more knowledge at your fingertips.

See image.

To learn more, see About ZAgent and Understanding ZAgent with Use Cases.

August 21, 2026
Feature Available
Design Update for Filters

The design for filters has been updated with a new color palette and typography.

See image.

Feature Available
ZDX Admin Portal CQM Redirects to Experience Center

In the ZDX Admin Portal, the onboarding component for Unified Communication Collection has been redirected to the Experience Center.

The following CQM applications are affected:

Microsoft Teams Call Quality
Webex Call Quality
Zoom Call Quality

See image.

To learn more, see the following:

Configuring Microsoft Teams Call Quality for ZDX
Configuring Webex Call Quality for ZDX
Configuring Zoom Call Quality for ZDX
August 11, 2026
Feature Available
TCP Type Enhancements

You can select a specific TCP traceroute when you configure a Cloud Path probe:

Resilient TCP Type: Traceroute when the TCP connection fails and then retries using the Conventional TCP type.
Strict TCP Type: Traceroute when the TCP connection fails and there are no other connections to fall back to.

The Conventional TCP type is the original TCP traceroute based on sync (SYN) packets and is potentially blocked by firewalls.

Any probe configured with a TCP type prior to this enhancement defaults to a Resilient TCP type configuration. If you want to continue using the Conventional TCP type, configure your existing probe to select Conventional TCP Type.

See image.

To learn more, see Configuring a Probe and Supported Versions & Feature Compatibility.

August 07, 2026
Feature Available
Additional Zscaler Managed Locations

There are additional Zscaler Managed Locations available for selection when filtering or when you configure a Data Explorer view. You can select:

Zscaler-Atlanta-GA-US
Zscaler-Chennai-IN
Zscaler-Dallas-TX-US
Zscaler-Delhi-IN
Zscaler-Los Angeles-CA-US
Zscaler-London-UK
Zscaler-Mumbai-IN
Zscaler-New York-NY-US
Zscaler-Osaka-JP
Zscaler-Paris-FR
Zscaler-Singapore-SG
Zscaler-Sydney-AU
Zscaler-Tokyo-JP

See image.

To learn more, see Configuring Data Explorer Views.

July 16, 2026
Feature Available
Real User Monitoring's Browser Extension Version 0.1.37

Zscaler released Browser Extension version 0.1.37 of Real User Monitoring (RUM) to include the following:

Adds additional RUM metrics that include remote address, transfer size, and request header content length.
Updates the message when collecting RUM metrics.
Fixes an issue where unnecessary logs are displayed in the browser console.
Enhances and extends log limitations.
Enhances security from extension to application.

To update to the latest version, refer to:

Chrome Web Store - Zscaler Real User Monitoring (RUM)
Microsoft Edge Add-ons - Zscaler Real Time User Monitoring
June 29, 2026
Feature Available
OS Selection for Probing Criteria

Configure a probe for selected OSs in the Probing Criteria.

See image.

OS selection is supported for end user probe configurations and end user collection configurations.

To learn more, see Configuring a Probe, Managing Collections, and Understanding Probing Criteria Logic.

June 18, 2026
Feature Available
Rerun Job

Rerun the job for selected devices and schedule the job at a better time period when the devices are available. You can rerun the job from the Job Details page or from the Device Remediation page.

See image.

To learn more, see Viewing and Managing Device Remediation.

June 17, 2026
Feature Available
Device Remediation for Standard and Advanced

Adds limited access to Device Remediation for Standard and Advanced ZDX subscription levels.

To learn more, see Ranges & Limitations.

June 16, 2026
Feature Available
Real User Monitoring's Browser Extension Version 0.1.36

Zscaler released Browser Extension version 0.1.36 of Real User Monitoring (RUM), which includes:

Enhances and extends log limitations.
Fixes an issue where the geolocation is incorrect.

To update to the latest version, refer to:

Chrome Web Store - Zscaler Real User Monitoring (RUM)
Microsoft Edge Add-ons - Zscaler Real Time User Monitoring
June 12, 2026
Feature Available
Location of Stored ZDX Data

ZDX logs and data are now stored in India in addition to the United States, the European Union (Western Europe, Netherlands), Canada, Australia East (New South Wales), or Singapore. Contact your Zscaler Account team for details.

To learn more about Zscaler's retention of logs and data, see ZDX Logs.

May 08, 2026
Feature Available
Decline Button for Scripts

When you configure a script with an End-User Confirmation, you can opt to configure a Decline button for the end users.

See image.

Ensure the impacted devices, based on their OS, meet the minimum required or later versions of ZDX Module and Zscaler Client Connector.

To learn more, see Managing Scripts.

Feature Available
Managed Monitoring

Hosted Monitoring was renamed to Managed Monitoring for clarification and better representation.

See image.

To learn more, see Understanding Managed Monitoring.

Feature Available
Network Intelligence Dashboard Enhancements

The Network Intelligence dashboard has the following enhancements:

Alternative views for User Experience & Network Insights: Configure your views to display the metrics for User Experience & Network Insights based on the top 5 ISPs with the highest number of probes.

See image.

You can also view the historical comparison between different times or view geographical comparison between different locations.

See image.

ISP or ASN View: Display which pathways to view based on probe count. Use the Probe Count criteria to filter which pathways appear.

See image.

High and Medium Severe Latency: Updated high and medium latency to better represent severities.

To learn more, see Monitoring the Network Intelligence Dashboard.

April 08, 2026
Feature Available
ZDX in Zscaler Experience Center

Zscaler Experience Center simplifies Zero Trust adoption and operations through an intuitive, unified admin experience in the Zscaler Admin Console. Digital Experience (ZDX) is available in the Experience Center and delivers a horizontal platform experience across multiple tenants.

See image.

To learn more, see What is Zscaler Experience Center and Upgrading to Zscaler Experience Center.

In Experience Center, the following are renamed for clarification on information architecture and better representation in the navigation menu:

Device Overview is renamed to Hardware Overview.

See image.

Device Inventory is renamed to Hardware Inventory.

See image.

To learn more, see Viewing Hardware Overview and Hardware Inventory.

March 06, 2026
Feature Available
Real User Monitoring

Real User Monitoring captures and analyzes user interactions with applications through their web browsers to create a comprehensive visibility into the application's digital experience. You can use Real User Monitoring to identify bottlenecks a user might encounter while they are accessing configured applications through their web browsers.

See image.

To learn more, see Understanding Real User Monitoring and Evaluating Application Details.

February 27, 2026
Feature in Limited Availability
ZDX API Enhancements

The ZDX API includes the following endpoints:

/snapshot/alert: Share a ZDX Snapshot for a given alert ID to evaluate alert details.
/snapshot/user: Share a ZDX Snapshot for a given user ID to monitor user details about device and application use.

To learn more, see ZDX Snapshots.

February 20, 2026
Feature Available
User Location Report

The system-generated report for User Location is available in the ZDX Admin Portal.

See image.

To learn more, see Viewing System-Generated Reports.

February 06, 2026
Feature Available
Session Timeout Duration

Configure the Session Timeout Duration to determine how long a user can access the ZDX Admin Portal in a session while being inactive.

See image.

To learn more, see Configuring Administrator Management Settings.

Feature Available
Zoom Call Quality Monitoring Exclusion Criteria

Call Quality Monitoring for Zoom now supports exclusion criteria during tenant onboarding, allowing the collection of call quality data for all users except specified users or groups.

New fields in the Monitoring Criteria section:

User groups: Select one or more groups to exclude from monitoring.
Users: Add individual users to exclude.
Departments: Exclude entire departments to streamline administration.

These options make it easy to apply broad monitoring while exempting specific users or teams as needed.

See image.

To learn more, see Configuring Zoom Call Quality for Digital Experience Monitoring.

January 16, 2026
Feature Available
Location of Stored ZDX Data

ZDX logs and data are now stored in Canada in addition to the United States, the European Union (Western Europe, Netherlands), Singapore or Australia East (New South Wales). Contact your Zscaler Account team for details.

To learn more about Zscaler's retention of logs and data, see ZDX Logs.

Feature Available
Support for IPv6 in ZDX

ZDX now supports IPv6 to include dual-stack (IPv4 and IPv6) or IPv6-only configurations.

ZDX IPv6 visibility requires Zscaler Internet Access (ZIA) IPv6 to be enabled, as ZDX relies on ZIA to route and inspect IPv6 traffic for telemetry collection. To learn more, see Understanding IPv6 Support.

You can view IPv6 configurations across the ZDX Admin Portal (e.g., Cloud Path, Device Details).

See image.

To learn more, see Viewing IPv6 Configurations.

Was this article helpful? Click an icon below to submit feedback.
Related Articles
Release Upgrade Summary (2026)
Release Upgrade Summary (2025)
Release Upgrade Summary (2024)
Release Upgrade Summary (2023)
Release Upgrade Summary (2022)
Release Upgrade Summary (2021)
Release Upgrade Summary (2020)
