
### Reusable Workflows
In GitHub actions, we can make workflows reusable in order to avoid the replication, which means we have a workflow that can be used by other workflows.
- The workflow which uses another workflow is referred to as the caller workflow and the reusable workflow is referred to as called workflow.[Both the workflows can be in the same or different repositories]
- In order to create a workflow which can be used by another workflow, we use an event called workflow call.
```
name: Reusable Workflow
on:
  workflow_call:
```
- To call the reusable workflow you have to make use of 'use' keyword.
```
jobs:
  calling-a-reusable-wf:
    uses: github-actions-course/workflows/.github/workflows/reusable.yaml@main
```
Note: Nesting reusable workflows can be done till third level only.