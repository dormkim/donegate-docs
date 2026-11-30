# Setting up Done Gate (about 3 minutes)

Done Gate has three parts. Two work right after install. The third, the gate on the Done transition, needs one workflow rule, because only a project admin can change a workflow.

| Part | After install |
|---|---|
| Rovo agent "Done Gate" (ask "Can I close PLAT-12?") | Works right away |
| Issue panel "Done Gate" on each work item | Works right away (open the panel from the work item's app menu) |
| Block the Done transition when a criterion still needs a fix | **Add one rule (steps below)** |

## 1. Install
Install Done Gate for Jira with its installation link, then pick your Jira site and approve. It asks for read access only: Jira work items, Confluence pages, and the pull requests and deployments linked to a work item (through Teamwork Graph). It changes nothing and stores nothing.

Optional: for pull requests to count as evidence, connect your code host to Jira first (for GitHub, install the GitHub for Atlassian app and pick the repositories). Without it, Done Gate still works from sub-tasks, links and Confluence pages.

## 2. Add the Done Gate rule to your workflow (project admin)
1. **Project settings → Workflows → Edit workflow** (pencil on the workflow your stories use).
   ![Workflow editor](setup/1_workflow_editor.png)
2. Click the transition that goes **into Done** (in the simplified workflow it is the "Any" badge next to DONE). The side panel lists its rules.
   ![Done transition rules](setup/2_done_transition_rules.png)
3. Next to **Validate details**, click **+**. Pick **Done Gate** (listed under *Marketplace rules*), then **Select**.
   ![Add rule dialog with Done Gate](setup/3_add_rule_done_gate.png)
4. The rule now shows under Validate details. Click **Update workflow** (top right) to save.
   ![Done Gate added to Validate details](setup/4_validator_added.png)

To turn the gate off, open the same rule's **…** menu and remove it. The Rovo agent and panel keep working.

## 3. What the gate reads
- **Acceptance criteria**: a field named *Acceptance criteria*, *AC* or *Definition of done*, or a description section headed by one of those (or *Done when*), written as a bullet or checkbox list.
- **Evidence**: pull requests linked to the work item (read through Teamwork Graph; merged proves, open or draft needs a fix), sub-tasks, issue links of the types *implements / is implemented by*, *tests / is tested by*, *completes / is completed by* and *blocks / is blocked by*, and Confluence pages linked to the work item. Other link types such as "relates to" can show open work but never prove a criterion.
- **Verdicts**: PASS (done work proves it), FIX (the evidence shows it is not done), CHECK (no proof found; a person confirms). Only FIX, and a story or epic with no criteria, block Done. CHECK never blocks.
- **Who must have criteria**: stories and epics (anything at hierarchy level 1 or above). Plain tasks and sub-tasks without criteria pass through.

## 4. Quick check
1. A story with three criteria, one linked work item still In Progress → drag to Done → blocked with "Done Gate: 1 criterion needs a fix: AC2 …".
2. Finish the linked work item → drag to Done again → passes.
3. A story with no criteria → blocked with "Done Gate: add acceptance criteria before closing."

## Privacy and support
- Privacy policy: [privacy.md](privacy.md)
- Support: ehals5921@gmail.com
