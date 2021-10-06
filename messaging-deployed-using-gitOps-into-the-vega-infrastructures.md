### tl;dr
* Create a namespace in the target cluster by making a PR to the vap-infrastructure git repo.
* Preposition/deploy 2 rocketchat k8s secrets into the target namespace, found in lastpass.
* Preposition/deploy an `acc-registry-creds` secret - used for access to the ACC AWS ECR instance where our images are deployed from. 
* Preposition/deploy a tls secret for the hostname being deployed. Example:
    - `kubectl create secret tls messaging-tls --cert=./secrets/messaging-vega-dev-viasat-io-bundle.crt --key=./secrets/messaging-vega-dev-key.key --namespace messaging`
* Make a PR against the [vap-infrastructure git repo](https://git.viasat.com/vega/vap-infrastructure) which describes your application to be deployed. Place the configuration files in the correct directories, under the target cluster.
* Sync/deploy your application to the target cluster using [ArgoCd](https://argocd.viarise.viasat.io/applications)
* To update the app version/tag, edit the tag info in the `values.yaml` file and make a PR against the [vap-infrastructure git repo](https://git.viasat.com/vega/vap-infrastructure)  Once merged, Sync/deploy with ArgoCd.

### Vega GitOps Overview
* Rocketchat instances in support of Chatbot and Engineering Chat (more use-cases coming) are deployed into the VAP infrastructures using a GitOps model which leverages the ArgoCD tool.
    - [VAP documentation](https://wiki.viasat.com/display/VEGA/Core+Infrastructure)
    - [ArgoCd](https://argocd.viarise.viasat.io/applications)
    - There are three VAP environments: `dev`, `preprod`, `prod`
* **Monitoring** our instances in the VAP can be done through an instance of Grafana managed by the VAP team
    - [Viarise Grafana Instance](https://grafana.viarise.viasat.io/?orgId=2)
    - Cluster wide metrics can be viewed in Viarise, including node, pod and namespace metrics, which are very useful for understanding the state of the cluster and for debugging performance issues if they arise.
    - Rocketchat app metrics can be viewed in Viarise in the dashboard named `Rocket.Chat Metrics`. This dashboard includes app metrics like REST API times, rooms, chats, callbacks, meteor facts, etc... also used for debugging and health monitoring.

### Deployment Overview
#### Prerequisites
##### Namespace
* A namespace needs to be created in the target cluster.
* Make a PR against the vap-infrastructure repo which defines a new namespace. For example in the preprod environment [HERE](https://git.viasat.com/vega/vap-infrastructure/tree/master/aws-use1-vega-preprod/veganauts/namespaces) - The VAP support team will need to sync and deploy this to the target cluster.
##### Secrets
**Rocketchat secrets need to be deployed manually and in advance, into the target cluster. This is a one time operation when you first deploy the namespace.**
* There are two kubernetes secrets found in lastpass named `RC-gitOps deployment secrets`
* You also need to manually deploy the tls secret which includes the certs for the hostname being deployed.
* You also need to manually deploy the `acc-registry-creds` secret so that we can pull images from ECR in AWS.
    - We want to use the ACC service account for these authentications. In order to do that you must configure your local machine to use an AWS credentials file that identifies you as the said service account.  The `access-key-ID` and `secret-access-key` can be found in last pass. Then run: 
```
kubectl create secret docker-registry acc-registry-creds --docker-server=103203072860.dkr.ecr.us-east-1.amazonaws.com --docker-username=AWS --docker-password=$(aws ecr get-login-password) --namespace messaging (NOTE: use the correct namespace)
```
NOTE: Don't forget to revert back to your original AWS credentials file when done with this step.

#### Deployment
* Deploying into the VAP using the GitOps model requires making PRs to the [vap-infrastructure git repo](https://git.viasat.com/vega/vap-infrastructure)
    - The contents of the git repo will represent exactly what we are deploying to the cluster. 
    - The ArgoCD tool monitors the git repo, looks for diffs between what is described in the repo and what is currently deployed in the cluster, and it offers the option to `Sync` the two.  We can also configure Argo to `AutoSync` whenever it detects a diff.
* There are two git directories per environment where we represent/describe our application in the repo. _Below using our Brazil instance in Preprod as an example:_
    - Argo initially looks at our [Helm Tennant Config found here](https://git.viasat.com/vega/vap-infrastructure/blob/master/helm-tenant-configs/templates/vega/apps/preprod-ba-messaging.yaml)
        - This yaml file describes our application, gives it a name and a namespace; it tells Argo which cluster to deploy into and where to look for the application configuration files.
        - NOTE: We create and commit this file just once when we are first setting up our application with Argo.
    - The application configuration files are maintained by us and found [here](https://git.viasat.com/vega/vap-infrastructure/tree/master/aws-use1-vega-preprod/vega/ba-messaging).  Editing these files will notify ArgoCd that there are changes to be applied to the cluster.
        - `values.yaml` - Used to configure the rocketchat deployment with this [Rocketchat Helm Chart](https://git.viasat.com/vega/rocketchat-helm-v3/tree/master/rocketchat). This chart is officially supported and recommended by the upstream Rocket.Chat team. It creates a Rocketchat `deployment`, a Mongodb `statefulset`, and an `ingress` object into kubernetes.
        - `mongo_backup_all_manifests.yaml` - Describes our mongodb backups using kubernetes `cronjobs`.
        - `custom_resource_defs.yaml` - Describes our network policies (most of which are standardized by VAP) and configures a `servicemonitor` to allow for prometheus scraping.
        - `kustomization.yaml` - Describes all of the config files we want to include in our deployment. It gives Argo the complete list of resources to be rendered in the cluster. 

### Updating a Deployment
* Updating an app is done by making a PR to the vap-infrastructure repo with the new tag to be deployed.
    - The rocketchat tag to be deployed is configured in the `image` block in the [values.yaml](https://git.viasat.com/vega/vap-infrastructure/blob/master/aws-use1-vega-preprod/vega/ba-messaging/values.yaml) file.
    - After committing to git, go to [ArgoCd](https://argocd.viarise.viasat.io/applications), search for your application, and quickly Argo will notice the diff and show `Out of Sync`, at which point hitting the `Sync` button will deploy the new version to the cluster. NOTE: Argo can be configured to auto Sync, and likely we will eventually use that to support a fully automated CI/CD.

### Creating New Deployments From Scratch
* We can standup new deployments (a dedicated instance in the EU region for example) easily.
    - Copy one of our helm tenant config files found [here](https://git.viasat.com/vega/vap-infrastructure/tree/master/helm-tenant-configs/templates/vega/apps) and rename it appropriately using the template `<cluster>-<unique-app-name>`
     - Copy one of our directories from an existing deployment, give it a unique name and place it under the cluster folder where you want the instance to be deployed. [Example Directory Here](https://git.viasat.com/vega/vap-infrastructure/tree/master/aws-use1-vega-preprod/vega/ba-messaging)


#### Edit specific parameters in the Files
IMPORTANT: **Edit the namespace attribute in EVERY file to match the new namespace.**

##### prod-ba-messaging.yaml
    - `metadata.name`
    - `spec.destination.namespace`
    - `spec.source.path`

##### mongo_backup_all_manifests.yaml
    - Edit the `args` blocks to reflect the correct namespace and s3 bucket where the backup should reside.

##### values.yaml
    - `nameOverride`
    - `image.repository`
    - `image.tag`
    - `mongodb.global.namespaceOverride` 
    - `ingress.tls.secretName`
    - `ingress.tls.hosts`
    - `host`

##### custom_resources-def.yaml
    - `spec.selector.matchLabels.instance`
    - `spec.selector.matchLabels.name`

##### Preposition secrets
    - mongodb-secret.yaml (needs editing)
    - rocketchat-rocketchat-secret.yaml (needs editing)
    - tls secret (the hostname cert)
