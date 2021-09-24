### Vega GitOps Overview
* Rocketchat instances in support of Chatbot and Engineering Chat (more use-cases coming) are deployed into the VAP infrastructures using a GitOps model which leverages the ArgoCD tool.
    - [VAP documentation](https://wiki.viasat.com/display/VEGA/Core+Infrastructure)
    - [ArgoCd](https://argocd.viarise.viasat.io/applications)
    - There are three VAP environments: `dev`, `preprod`, `prod`
* Monitoring our instances in the VAP can be done through an instance of Grafana managed by the VAP team
    - [Viarise Grafana Instance](https://grafana.viarise.viasat.io/?orgId=2)
    - Cluster wide metrics can be viewed in Viarise, including node, pod and namespace metrics, which are very useful for understanding the state of the cluster and for debugging performance issues if they arise.
    - Rocketchat app metrics can be viewed in Viarise in the dashboard named `Rocket.Chat Metrics`. This dashboard shows a lot of app metrics, including REST API times, rooms, chats, callbacks, meteor facts, etc... also used for debugging and health monitoring.

### Deployment Overview
* Deploying into the VAP using the GitOps model requires making PRs to the [vap-infrastructure repo](https://git.viasat.com/vega/vap-infrastructure)
    - The contents of the repo will represent exactly what we are deploying to the cluster. 
    - The ArgoCD tool monitors the git repo, looks for diffs between what is described in the repo and what is currently deployed in the cluster, and it offers the option to `Sync` the two.  We can also configure Argo to autosync whenever it detects a diff.
* There are two directories per environment where we represent/describe our application in the repo. Below using our Brazil instance in Preprod as an example:
    - Argo initially looks at our [Helm Tennant Config found here](https://git.viasat.com/vega/vap-infrastructure/blob/master/helm-tenant-configs/templates/vega/apps/preprod-ba-messaging.yaml)
        - This yaml file describes our application, gives it a name and a namespace; it tells Argo which cluster to deploy into and where to look for the application configuration files.
        - We create and commit this file just once when we are first setting up our application with Argo.
    - The application configuration files are maintained by us and found [here](https://git.viasat.com/vega/vap-infrastructure/tree/master/aws-use1-vega-preprod/vega/ba-messaging)
        - `values.yaml` - Used to configure the rocketchat deployment with this [Rocketchat Helm Chart](https://git.viasat.com/vega/rocketchat-helm-v3/tree/master/rocketchat). This chart is officially supported and recommended by the upstream Rocket.Chat team. It creates a Rocketchat `deployment`, a Mongodb `statefulset`, and an `ingress` object into kubernetes.
        - `mongo_backup_all_manifests.yaml` - Describes our mongodb backups using kubernetes `cronjobs`.
        - `custom_resource_defs.yaml` - Describes our network policies (most of which are standardized by VAP) and configures a `servicemonitor` to allow for prometheus scraping.
        - `kustomization.yaml` - Describes all of the config files we want to include in our deployment. It gives Argo the complete list of resources to be rendered in the cluster. 

### Updating a Deployment
* Updating an app is done by making a PR to the vap-infrastructure repo with the new tag to be deployed.
    - The rocketchat tag to be deployed is configured in the `image` block in the [values.yaml](https://git.viasat.com/vega/vap-infrastructure/blob/master/aws-use1-vega-preprod/vega/ba-messaging/values.yaml) file.
    - After committing to git, go to [ArgoCd](https://argocd.viarise.viasat.io/applications), search for your application, and quickly Argo will notice the diff and show `Out of Sync`, at which point hitting the `Sync` button will deploy the new version to the cluster. 



 
  





#### Cleaning up and reusing the namespace
* deployments
* statefulsets
* configmaps
* secrets
* roles
* rolebindings
* tls secret
* cronjobs
* networkpolicies
* serviceMonitors

#### Preposition secrets
    - mongodb-secret.yaml (needs editing)
    - rocketchat-rocketchat-secret.yaml (needs editing)
    - tls secret

#### values.yaml
    - nameOverride
    - hostname
    - tls secret name
    - resource limits (Prod only)
    - repository
    - namespaceOverride

#### mongo_backup_all_manifests.yaml
    - namespace (everywhere)
    - args for correct bucket and namespace

#### custom_resources-def.yaml
    - namespace (everywhere)
    - matchLabels (instance and name)
    - labels.app