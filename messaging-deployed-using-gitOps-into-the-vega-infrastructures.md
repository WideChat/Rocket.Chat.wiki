###WIP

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