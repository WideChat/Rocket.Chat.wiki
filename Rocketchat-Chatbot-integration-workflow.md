### Overview
This document describes a normal workflow for building and deploying new versions of Rocketchat into our production, preprod and dev environments. 
##### Our servers are deployed in the VAP (Vega Application Platform)
* Initial deployments and configurations are outside the scope of this document but are described [in this wiki](https://github.com/WideChat/Rocket.Chat/wiki/messaging-deployed-in-the-core-infrastructure)
##### Our docker images are built using github actions after every merge to the develop_pwa branch. 
* Docker images are pushed to the `widechat` ECR repos in both the `Veranda-dev` and `Veranda-prod` AWS accounts.
* A developer uses the [Vega kluster tool](https://git.viasat.com/vega/kluster) on their local machine to pull -> tag -> and push these images to the viasat artifactory instances where we host images to be deployed in the vega core-infrastructures (VAP)
* You can then deploy/upgrade rocketchat server instances in the VAP using one of two methods.
    - If you are deploying the same tag, because you have updated the image without changing the tag, you will either use the `kubectl rollout restart deployment...` command directly against the cluster, or you can scale your service down to 0 and back up to 2 from within the Rancher UI.
    - If you are deploying a new tag, you can rerun the `messaging` pipeline in spinnaker and configure it to deploy your new tag. 
##### The rocketchat settings needed in our deployments are versioned and deployed using the [Vega kluster tool](https://git.viasat.com/vega/kluster)
* Instructions and examples here.
##### The rocketchat apps needed to support the chatbot integration are updated and deployed using the [Vega kluster tool](https://git.viasat.com/vega/kluster)
* Instructions and examples here.
##### You now need to confirm in the rocketchat UI that the newly updated Apps are enabled and restart the server to guarantee all new changes take. 
* Instructions and examples here.