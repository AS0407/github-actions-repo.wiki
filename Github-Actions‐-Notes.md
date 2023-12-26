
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

### Cache Limits and Restrictions:-
- GitHub will remove any cache entries that have not been accessed in over 7 days.
- There is no limit on the number of caches you can store, but the total size of all the caches in a repository is limited to 10GB.
- If you exceed the limit, GitHub will save the new cache but will begin evicting caches until the total size is less than the repository limit. [This can result in cache thrashing.]
![image](https://github.com/AS0407/github-actions-repo/assets/90244401/9c07e499-6cac-4268-ab53-273f2ab50394)

### Using Docker in GitHub Actions
-> **Running Jobs in Docker Containers**
![image](https://github.com/AS0407/github-actions-repo/assets/90244401/3847bd51-0694-4f6a-af45-874bffa029a1)
