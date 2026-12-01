# Editorial approval and handoff for researched articles

This workflow helps an editor decide which drafts can move to publication review. It requires a stable draft ID, two distinct web-link candidates, explicit editor approval, and confirmation that the draft has no existing publication reference. It returns clear reasons when a draft is held.

## Import and run

1. Download the [raw workflow JSON](https://raw.githubusercontent.com/moez552/moez552/main/resources/n8n-editorial-approval/editorial-approval-handoff.json). In a new n8n workflow, use the editor menu’s **Import from File** command.
2. Select **Execute workflow**. The manual trigger feeds four synthetic drafts into the check. No credentials or connections need to be configured.
3. Inspect the output of **Ready for editorial handoff** and **Hold for editorial review**. The expected output is one ready item and three held items.

| Draft | Expected result |
| --- | --- |
| `draft-101` | Ready, with two source links and a Boolean `true` approval. |
| `draft-102` | Held, because two links refer to the same source and the approval is the text `"true"`. |
| `draft-103` | Held, because a CMS publication reference already exists. |
| `draft-104` | Held, because the publication reference is unknown. |

## Adapt it to your workflow

Replace the mock node with draft records that supply `articleId`, `sourceUrls`, `editorApproved`, and `publicationReference`. Use a string from the latest CMS lookup for a known publication. Convert numeric CMS IDs to strings. Use `null` or a blank string only when that lookup confirms there is no publication. A nonempty reference holds the draft. Keep approval in an editor-controlled record and preserve it as a Boolean.

The source threshold is editable in **Check editorial requirements**. The node counts distinct candidate HTTP(S) links with dotted hostnames and collapses fragment differences, scheme and host letter case, and default port variants. Have an editor evaluate the sources and their relevance. The workflow makes no network requests and performs no publishing or notification. Before connecting a publisher, use an atomic claim or destination idempotency key. A prior publication lookup alone can race with another execution.

## Provenance

Original workflow created for the `moezzhioua.com` buyer guides on 1 December 2026. All sample titles, record IDs, and source URLs are synthetic. No customer records, credentials, or third-party workflow code are included. [n8n workflow import and export](https://docs.n8n.io/workflows/export-import/) · [n8n template contribution guide](https://docs.n8n.io/contribute/create-templates/)

Verified using n8n 2.35.7 and Node 22 in a fresh local SQLite instance. The CLI imported the workflow and executed all four paths with the expected reason codes.

For help adapting this workflow to your team’s CMS, approval process, or distribution tools, see [n8n workflow and API integration consulting](https://moezzhioua.com/services/n8n-automation-consultant).
