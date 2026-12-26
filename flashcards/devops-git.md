#flashcards/devops

Continuous delivery or continuous deployment?::Delivery: every change is ready to deploy, a person decides. Deployment: every green change is released.

What are stages, jobs and steps?::Stages are phases, each job runs on one agent, steps run in order inside a job.

Why build once and deploy the same artifact?::What was tested is exactly what reaches production.

Where do pipeline secrets live?::Secret variables or a key vault, never in the YAML or the repository.

What is a branch policy?::Rules to merge into a branch: reviewers, passing build, resolved comments, linked work item.

`git merge` or `git rebase`?::Merge keeps both histories and adds a merge commit; rebase replays your commits on top. Do not rebase shared history.

`git revert` or `git reset`?::Revert adds a commit that undoes another (safe when shared); reset moves the branch pointer (rewrites history).
