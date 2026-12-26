# Azure DevOps

Microsoft's suite for planning, code and delivery. Docs: <https://learn.microsoft.com/azure/devops>

| Service | What it is | GitHub equivalent |
|---|---|---|
| Boards | Work items, backlogs, sprints, Kanban | Issues and Projects |
| Repos | Git repositories, pull requests, branch policies | Repositories |
| Pipelines | CI/CD in YAML | Actions |
| Artifacts | Package feeds (NuGet, npm…) | Packages |
| Test Plans | Manual and exploratory testing | (none) |

Hierarchy: **organization → project → repositories, pipelines, boards**.

## Pipeline for .NET (`azure-pipelines.yml`)

A starting point, not run yet: adjust names and paths.

```yaml
trigger:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

variables:
  configuration: Release

stages:
  - stage: Build
    jobs:
      - job: build_and_test
        steps:
          - task: UseDotNet@2
            inputs: { packageType: sdk, version: '10.x' }
          - script: dotnet restore Api.Tests
          - script: dotnet build Api.Tests -c $(configuration) --no-restore
          - script: dotnet test Api.Tests -c $(configuration) --no-build --logger trx
          - task: PublishTestResults@2
            condition: succeededOrFailed()
            inputs: { testResultsFormat: VSTest, testResultsFiles: '**/*.trx' }
          - script: dotnet publish Api -c $(configuration) -o $(Build.ArtifactStagingDirectory)
          - publish: $(Build.ArtifactStagingDirectory)
            artifact: api

  - stage: Deploy
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: production
        environment: production        # approvals and checks are set on the environment
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: api
                - script: echo "deploy $(Pipeline.Workspace)/api"
```

## Vocabulary

| Term | Meaning |
|---|---|
| Stage / job / step | Phases; each job runs on one agent; steps run in order. |
| Agent | Machine that runs a job: Microsoft-hosted or self-hosted. |
| Artifact | Output passed between stages: build once, deploy the same files everywhere. |
| Variable group | Shared variables, optionally backed by Azure Key Vault. |
| Secret variable | Masked in logs; map it into `env:` explicitly to use it in a script. |
| Service connection | Stored credentials to reach Azure or another service. |
| Environment | Deployment target with history, approvals and checks. |
| Template | Reusable YAML (`- template: build.yml`). |

For pull requests against **Azure Repos**, the `pr:` key is ignored: add a **build validation** branch policy.

## Branch policies

Require a reviewer, a passing build, resolved comments and a linked work item on `main`.
Mention a work item as `AB#123` (from GitHub) or `#123` (in Azure Repos) to link it.

## CLI

```bash
az extension add --name azure-devops
az devops configure --defaults organization=https://dev.azure.com/ORG project=PROJECT
az repos pr create --source-branch feature/x --target-branch main --title "Add x"
az pipelines run --name api-ci
az pipelines runs list --top 5 -o table
```

## Questions to be ready for

- CI or CD? Integration: build and test every change. Delivery: always ready to deploy, with a manual step. Deployment: every green change goes out.
- How do you roll back? Redeploy the previous artifact; make database changes backward compatible.
- Where do secrets live? Secret variables or Key Vault, never in YAML or the repository.
- Scrum or Kanban on Boards? Sprints with a sprint backlog, or continuous flow with WIP limits per column.
