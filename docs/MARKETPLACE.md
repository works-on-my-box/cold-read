# Cold Read from Atlassian Marketplace

This page is for sites that get Cold Read from Atlassian Marketplace. The [README](../README.md) and the [walkthrough](JUDGES.md) describe Cold Read installed with the install link in the README: their install steps and spend numbers are for that link.

## What it does

A handoff page reads fine to the person who wrote it. Cold Read checks what the next person will understand from it. Click **Cold Read** under the page title, then **Run cold read**: a fresh reader answers up to 10 questions from the page alone, each with a supporting quote. The answers are compared with the owner's expected answers, or with the Jira issues and pages the page links to; each conflict comes with a quote from the page and one from the source. Critical findings go to the page owner as one Jira issue, the space page lists checked pages worst first, and agents outside Atlassian can check a page through MCP before acting on it. More in [How it works](../README.md#how-it-works).

## Install

1. A site admin installs Cold Read from Atlassian Marketplace and picks the site. Cold Read needs Confluence Cloud; the Rovo chat and *Suggest questions* need Rovo turned on.
2. Jira is optional. To read the Jira issues a page links to and to send findings to Jira, a site admin connects Cold Read to Jira: in Atlassian Administration, open **Connected apps**, then **Cold Read** > **Manage connections**, and click **Connect** next to **Jira Apps**. It is the same app, so nothing is installed in Jira separately.
3. On **Space apps > Cold Read**, pick a software project under "Jira project for the two sample issues" and click **Load sample handoffs**. Then open **On-call handoff: Payments, week 47 (Mira to Jon)**, click **Cold Read** under its title and **Run cold read**. The sample is described in [Try the sample](../README.md#try-the-sample).

## How it differs from the install link

- It is a separate app from Cold Read installed with the link. It works the same way, except for the points on this page.
- Jira is connected in Connected apps (step 2 above), not installed. Without it, the sample and the Jira issue in the panel say "Cold Read is not connected to Jira on this site. Ask a site admin to connect it to Jira to use this."
- **Run cold read** has a smaller spend limit per site: $0.40 right after the app is installed, then $0.10 more each hour, at most $0.60 in a UTC day and $2.00 in any 30 days. A warm read of the five default questions on the sample costs about $0.05 to $0.06 and needs about $0.21 free before it starts, so about 4 warm reads start one after another right after install, then about 2 more each hour, about 8 in a UTC day and about 33 in 30 days. When the limit is reached, the panel says when runs are available again and offers **Run in Rovo chat**, which does not count against the limit. As with the install link, the developer pays for these calls, not the site. One-click runs are available until 20 February 2027, as with the install link; the Rovo chat and MCP keep working after that.
- In the Rovo chat, the chat asks you to confirm each step that saves something, three or four times in a run.
- For agents outside Atlassian, the MCP address of this app is https://mcp.atlassian.com/forge/2a5232bd-1c98-4c2e-aac0-8072094b1494; the address in the README is for Cold Read installed with the link. A site admin first turns on "Expose tools to MCP-compatible apps" for Cold Read in Connected apps.

## How to use it

- What it does, the questions, the findings, the model and the results: the [README](../README.md), from [How it works](../README.md#how-it-works) to [Limitations](../README.md#limitations).
- A tour with the sample, step by step: [Try the sample](JUDGES.md#try-the-sample-about-7-minutes) and the sections after it. The Install section above them is for the install link.
- For agents outside Atlassian: [MCP and skill](../README.md#for-agents-outside-atlassian-mcp-and-skill).

## Pricing

Up to 10 users: free. Larger sites: from $1.00 per user per month; the Marketplace listing shows the price for your number of users.

## Data

What the app reads, stores and sends, and what the model sees in each step: [PRIVACY.md](../PRIVACY.md). Permissions: [Permissions and data](../README.md#permissions-and-data).

## Help

Questions: [Get help with Cold Read](https://treadlehq.atlassian.net/servicedesk/customer/portal/2/create/5) or support@treadlehq.com. Security issues: [Report a security issue](https://treadlehq.atlassian.net/servicedesk/customer/portal/2/create/10).
