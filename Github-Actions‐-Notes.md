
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
#####-> **Running Jobs in Docker Containers**
![image](https://github.com/AS0407/github-actions-repo/assets/90244401/3847bd51-0694-4f6a-af45-874bffa029a1)
```
jobs:
  docker-job:
    runs-on: ubuntu-latest
    container:
      image: node:20.3-alpine3.17 #Node image taken from docker registry- #In case of using container registry use abc.io/owner/image 
      env:
        API_URL: some-url.com
      ports:
        - 80
```
-> **Using Docker Containers in Steps**
```
steps:
      - name: Log Node & OS Versions
        run: |
          node -v
          cat /etc/os-release
      - name: Log Env
        run: echo $API_URL
      - name: Container in a Step
        uses: docker://node:18.16-alpine3.17 #here, this container will run parallelly with the step1 container and will share the same network.
        with:
          entrypoint: /usr/local/bin/node
          args: -p 2+3
      - name: Log node version
        uses: docker://node:18.16-alpine3.17
        with:
          args: -v
```
-> **Creating a Custom Docker Entrypoint Script**
```
- uses: actions/checkout@v3
      - name: Run a bash script
        uses: docker://node:18.16-alpine3.17
        with:
          entrypoint: ./script.sh #here .sh file is where you have the set of commands
          args: "Some string"
```
NOTE: Before running, you have to mark this script file as an executable file. That can be done with command: git add --chmod=+x script.sh
Without the above command, it will give the following error: 
```
docker: Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: exec: "./script.sh": permission denied: unknown.
```
-> **Using Service Containers in GitHub Actions**
link: https://github.com/[github-actions-course/node-js-api](https://github.com/github-actions-course/node-js-api)
```
name: Test Api
on: [push, workflow_dispatch]

jobs:
  test-api:
    runs-on: ubuntu-latest
    services:
      app:
        image: alialaa17/simple-node-api
        ports:
          - 3001:3000
        env:
          MONGO_HOSTNAME: mongo
      mongo:
        image: mongo
        ports:
          - 27017:27017
    steps:
      - name: Install curl
        run: |
          apt-get -y update
          apt-get -y install curl
      - name: Dump Services Context
        run: echo '${{ toJson(job.services) }}'
      - name: Post a user
        run: 'curl -X POST http://localhost:3001/api/users -H ''Content-Type: application/json'' -d ''{"username": "hello","address": "dwded"}'''
      - name: Get Users
        run: curl http://localhost:3001/api/users
```
-> **Publishing Docker Images Using Github Actions**
```
name: Build & Publish Docker Image
on:
  release:
    types: [published]

jobs:
  push-to-dockerhub-and-ghcr:
    runs-on: ubuntu-latest
    permissions:
      packages: write
      contents: read
    steps:
      - uses: actions/checkout@v3
      - name: Login to Dockerhub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Log in to GHCR
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Extract Metadata
        id: metadata
        uses: docker/metadata-action@v4
        with:
          images: |
            alialaa17/simple-node-api
            ghcr.io/${{ github.repository }}
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
      - name: Build & Publish Docker Image
        uses: docker/build-push-action@v4
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ${{ steps.metadata.outputs.tags }}
          labels: ${{ steps.metadata.outputs.labels }}
```

### Actions Overview
- We can write our actions in three ways:- 1. Docker Actions 2. JavaScript Actions 3. Composite Actions

**->Docker Actions** : - Going to run in a Docker container. Therefore, we don't have to worry about the environment, the dependencies, and the tools that our action depends on.
- Stable environment
- Can be written in any language
- Only run on Linux runners
- Not the fastest

**->JavaScript Actions** : - Run directly on the runner machine
- Faster than Docker Actions
- Run on Linux, macOS and Windows runners.
- No control over environment.
- Must be written in JavaScript.

**->Composite Actions** : - These are actions that simply combine multiple workflow steps within one action. So for example, in a workflow, we can have multiple steps, of course, as we know. If we have multiple steps that we are reusing a lot in our workflows, we can bundle these into one action and reference this action only in one step instead of having to write multiple steps.

NOTE: GitHub Actions Toolkit: https://github.com/actions/toolkit