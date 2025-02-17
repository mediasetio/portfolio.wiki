## Microsoft AdCenter 

### Specification Writing | AdCenter 

**1. SUMMARY AND PURPOSE**

**Change History Report**

This document describes the business need and scenarios, background, personas and technical requirements to enable Change History Reporting performed by adCenter Search Account Managers (SAM’s), AdCenter Support Personnel (CSS), and search marketing agencies. The longer-term goal is to eventually expose this report externally to advertisers in future releases.

The purpose of the Change History Report is to help track who made what changes when to their account, campaign or ad group, so they can quickly find the source of any errors, or to sync on strategic and tactical goals. The scope of the Change History Report is to provide requirements only for UI/API and middle tier, but not on sprocs, databases and lower layers, which will be provided in a separate document.

**User Roles Change Report**

In addition to reporting on performance-related changes, search marketers need to see changes to user roles and access control – who was granted what privileges to the account and when.

Search marketing campaign management is often shared among 2 or 3 people within an agency, as well as on the advertiser’s side, where in-house SEM managers can share responsibilities. As new people take over other people’s roles, their access privileges can be modified or removed. This dynamic requires the ability to monitor the history of user roles and when they were changed or deleted, or even not deleted, when they should have been.

Therefore, we need a User Roles Change History Report.

**2. BUSINESS NEED**

The business requirement for this report comes from: 

Customer service and support personnel (CSO), who often require access to the change history of a particular account to respond to support calls, since customers are currently unable to view such changes themselves. CSO must be able to view which entities were changed in the account in order to answer questions about what changes were made, when, and by whom. When the customer is an agency, those changes could have been made by the agency itself, by the advertiser, or by Support personnel.

Search Account Managers (SAM’s), who currently use two cumbersome ways to access Change History Report – going through the often non-functioning Change History troubleshooting tool (adCenterDW) or going through AdCenter support personnel (CSO’s), because the tool is not working. CSO’s in turn pull queries from a SQL database and then email and Excel spreadsheet with the report.

The anticipated Y! scale, which may result in increased volume of change history-related calls. While in the past we lacked the sufficient momentum to implement this report, even though it had been raised as a CSAT issue over multiple releases, we now have a strong reason to build it and prepare for higher call volume.

Repeated requests from advertisers. While this is not going to be opened externally to them for self-service, the ultimate design goal is to be able to open it for them down the road.

**3. OUT OF SCOPE FEATURES**

The following features are out of scope for the first release of the Change History Report:

Targeting (geographic, demographic, etc.)
Negative Keywords
The Change History Report’s first live version will not provide a history of targeting or negative keywords changes. Per Savita Shenoy’s input – if we were to build these features, this would cause a large re-design of the existing system - and given the current short timeframes, we are slating these features as high priority for the next release.

**4. BACKGROUND**

Through the life of a search marketing campaign, its elements and strategy are continuously changed and optimized for better performance – new keywords are added, poorly performing keywords are deleted, keyword match types are adjusted, negative keywords are selected, budgets are updated and geo-targeting is recalibrated. Given the complexity of search marketing, it is impossible to manually track all the changes that are made in the account with a high degree of accuracy.

Therefore, there is a need for automatic tracking of such changes and on-demand reporting, ideally self-managed by the advertisers or their SEM agencies. Since having such customer-facing self-service functionality would require significant hardware and infrastructure upgrades, possibly re-architecting the system to meet new scalability requirements and given the short Y! timelines, the Change History Report will be available only via adCenter Support personnel, who can be reached by customers by phone.

**5. HOW IT WORKS - SCENARIOS**

Scenario 1: Advertiser Requests a Change History Report
An advertiser has been running and optimizing SEM campaigns for a few days, weeks or months. He has been making changes to different attributes of the campaign like CPC bids, daily budget, keywords, geographic targeting, day parting, ad copy and destination URLs. At one point he decides he wants to know exactly when a certain change was made and what the original value was. He calls adCenter Support (CSO) for help.

Support Process:

Support staff receives the call and needs to access a special report, called Change History Report, in order to view all changes made to the account to answer the advertiser’s questions.
The Support specialist logs into the advertiser’s account via the same adCenter UI that is normally available to advertisers and runs the Change History Report, which is only available to adCenter Support personnel, in the Reports tab.
The changes in question are communicated back to the advertiser by phone or email.
Scenario 2: Agencies and SAM Troubleshooting
A similar scenario is played out between agencies and Microsoft Search Account Managers (SAMs). Agencies call SAMs for help with troubleshooting campaign performance issues.

Agencies try to run a Change History Report and if that tool is not working (AdCenterDW), which is often the case, they have to call CSO themselves.

CSO pulls a SQL database report manually.

An Excel spreadsheet is emailed back 2-3 days later, delaying troubleshooting and response time to agency questions.

**6. PAIN POINTS**

The three different sets of customers for this report have somewhat different pain points.

1. Support Personnel (CSO)
Biggest pain point: System performance.
CSOs must RAS-in into the intranet corporate network in order to be able to run Change History Reports.
Ideally, CSOs would like to NOT have to RAS-in to pull the Change History Report and instead be able to access it externally and quickly.

2. Search Account Managers (SAMs)
Biggest problem: Not being able to look up accounts and ad groups by name.
They need an Order ID in order to run any type of query.
Ad structure setup for different accounts can be complex and involve 10-100 campaigns with 20-30 ad groups each.
Customers do not know their hundreds or thousands of order IDs, so SAMs have to pull those separately, adding even more hassle to their workflow.
Ideal solution: Allow SAMs to navigate different accounts, campaigns, and ad groups by name or search by name instead of by Order ID.

3. Advertisers
Biggest pain point: Having to call support to access change history.
Ideal solution: Direct self-service access to Change History Reports to avoid unnecessary delays.

### Change History ![Change History Summary and Purpose](https://github.com/mediasetio/portfolio/blob/main/images/change_history_summary_and_purpose.png)