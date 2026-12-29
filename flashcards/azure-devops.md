#flashcards/azure

What are the five Azure DevOps services?::Boards, Repos, Pipelines, Artifacts and Test Plans.

What is the hierarchy in Azure DevOps?::Organization, then project, then repositories, pipelines and boards.

Stage, job and step: how do they relate?::Stages are phases, each job runs on one agent, and steps run in order inside a job.

CI, continuous delivery or continuous deployment?::CI builds and tests every change; delivery keeps it ready to deploy with a manual step; deployment releases every green change.

Why build once and pass an artifact between stages?::So the same files that were tested are the ones deployed everywhere.

Where do pipeline secrets live?::In secret variables or Azure Key Vault, never in the YAML or the repository.

How do you require a passing build on pull requests in Azure Repos?::With a build validation branch policy; the `pr:` key in the YAML is ignored there.

How do you roll back a release?::Redeploy the previous artifact, keeping database changes backward compatible.

Where do you set approvals before a production deploy?::On the environment that the deployment job targets.
