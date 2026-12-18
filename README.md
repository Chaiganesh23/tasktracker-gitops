# tasktracker-gitops

GitOps repository for the TaskTracker lab stack (PostgreSQL + Adminer).
Fleet deploys the Helm chart in `tasktracker/` to every cluster labelled
`env=dev` or `env=prod`, using `values-dev.yaml` or `values-prod.yaml`.
