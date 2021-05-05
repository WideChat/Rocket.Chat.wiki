### Overview
This document describes a normal workflow for deploying updates to the Rocketchat versions running in our production, preprod and dev environments. Our servers are deployed in the vega core-infrastructures, also known as the Vega Application Platform (VAP).
* Initial deployments and configurations are outside the scope of this document but are described [in this wiki](https://github.com/WideChat/Rocket.Chat/wiki/messaging-deployed-in-the-core-infrastructure)
### Prerequisites
* The [Vega kluster tool](https://git.viasat.com/vega/kluster) needs to be installed and ready to use
    - NOTE: This tool was originally developed to deploy rocketchat servers in the Veranda AWS environments. We no longer host our dev, preprod, and production instances there, but instead on the VAP. However, the tool has been extended to include functionality that we still use, such as: 
        - versioning and configuring rocketchat server settings 
        - deploying and updating rocketchat apps (DialogFlow and Salesforce Apps used by Chatbot)
        - pulling/pushing docker images from ECR to viasat artifactory instances from where we can deploy into the VAP
* When running the `kluster` tool you will be asked to authenticate using `alohomora`, for permissions to reach the ECR instances in the Veranda AWS accounts (see Eric Rosenthal for permissions). The README in the kluster repo includes instructions for setting up alohomora on your local machine. 
* You will need login permissions to Spinnaker instances so that you can either scale down and back up the rocketchat deployments (if you are re-deploying the same tag), or to re-run the pipeline to deploy a new tag. See the core-infrastructure team for permissions if needed.
    - NOTE: It is also possible to scale in and out using a `kubectl rollout restart` command, but you need access and authentication to work directly against our clusters in the VAP, and this is not the preferred method unless you are one of the core-infrastructure admins. 
* You need an admin account on the Rocketchat instance you want to update.
### Workflow
#### Our docker images are built using github actions after every merge to the develop_pwa branch. 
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