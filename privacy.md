# Done Gate for Jira: Privacy Policy

Last updated: 2026-12-01

Done Gate for Jira ("the app") is a free Atlassian Forge app. This policy explains what data the app reads, what it keeps, and who to contact.

## What the app reads
When someone asks the Rovo agent, opens the Done Gate panel, or moves a work item through a transition that has the Done Gate validator, the app reads, from your own Atlassian site and with the permissions you granted at install:
- the work item's summary, description and acceptance-criteria fields;
- its sub-tasks, issue links and remote links (keys, titles, link types and statuses);
- the text of Confluence pages linked from the work item;
- through Atlassian's Teamwork Graph API, the pull requests and deployments linked to the work item (titles, statuses, links), as the signed-in user.

It uses this data only to compute a verdict for each acceptance criterion and to show that verdict.

## What the app keeps
Nothing. The app has no database and does not use Forge storage. It does not send data to any server outside Atlassian (no egress; it is eligible for Atlassian's "Runs on Atlassian" program). Forge function logs, which Atlassian keeps for the app developer, contain only work item keys, Confluence page IDs, the overall verdict, HTTP status codes and error messages. They do not contain descriptions, criteria text or page content.

## What the app changes
Nothing. It only reads Jira and Confluence. The workflow validator can stop a transition, but it does not edit the work item.

## Personal data
Work item text and Confluence pages may contain names or other personal data written by your users. The app processes it in memory, inside Atlassian's platform, only while computing a verdict, and does not keep it.

## Data residency
Because the app runs entirely on Atlassian infrastructure and stores nothing, data stays where your Atlassian site's data is.

## Changes
If this policy changes, the new version will be published at the same address with a new date.

## Contact
Questions or requests: ehals5921@gmail.com.
