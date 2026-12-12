# GitOps with ArgoCD

### DESIGN QUESTIONS
1. How you prevent engineers from using kubectl apply directly in production?
I remove any admin or edit access they already have, like cluster-admin role bindings and the shared admin kubeconfigs. Then I bind the engineers' group to the built-in view role (RBAC) in the production namespaces. That lets them read pods, events and logs to debug, but any apply, edit, delete is rejected as Forbidden. The only identity that can write to production is ArgoCD's service account.

2. How you handle emergency hotfixes that need to bypass the normal GitOps flow?
To handle an emergency hotfix, I request temporary write access to the production namespace for a limited time, and every action I take with it will be logged. Once my request gets approved, I turn off automated sync for that specific app before making any changes, because ArgoCD's self-heal would otherwise undo my fix within seconds. I then apply the fix directly with kubectl. Once the incident is over, I update the application github repo with the same changes through a pull request. After ArgoCD's diff confirms there is no difference between Git and the cluster, I turn automated sync and self-heal back on, and the temporary access expires.

3. How ArgoCD self-healing works and when you would disable it?
ArgoCD self-healing keeps the cluster matching what is in Git. ArgoCD watches the live resources in the cluster all the time and compares them with the desired state built from the Git repo. With self-heal turned on, if anyone changes a resource directly in the cluster, ArgoCD sees that the cluster no longer matches Git and syncs it back within seconds.
I would turn self-healing off during an emergency hotfix, a database migration, the manual migration of an existing application into ArgoCD, and live debugging on the cluster, like raising the log level. In all of these, I need to make changes by maually, or sync one step at a time, and self-healing would undo those changes before I get them into Git.

4. How you structure RBAC in ArgoCD so developers can sync their own apps but not others?
In ArgoCD, every app belongs to a project and is named after it, like team-payments/api, so permissions can be given per project instead of per app. ArgoCD also denies anything that isn't explicitly allowed. So I put each team's apps into their own project, and the project limits which Git repos the team can deploy from and which namespaces it can deploy to. In the argocd-rbac-cm ConfigMap, I map each team's SSO group to a role that can only view and sync apps in its own project. I set the default policy to read-only, so developers can see other teams' apps but can't sync them.