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
* Docker images are programatically pushed to the `widechat` ECR repos in both the `Veranda-dev` and `Veranda-prod` AWS accounts.
1. Use the [Vega kluster tool](https://git.viasat.com/vega/kluster) on your local machine to pull -> tag -> and push these images to the viasat artifactory instances where we host images to be deployed in the VAP.
   - `./kluster pod -n vega-dev -cmd artifactory_push -tag latest-develop_pwa -ntag v3.14.0`
2. Upgrade rocketchat server instances in the VAP.
   - Update using the same tag. This will be the case if you did not increment the tag when you pushed to artifactory, i.e. the version number.
       - In the Spinnaker-UI select the messaging application and view `CLUSTERS` from the left pane. Click on `deployment rocketchat-rocketchat` to open a tab on the right.
       - In the tab click the `deployment actions` dropdown and select `Rolling Restart`
       - That's it. A new deployment/upgrade will commence and be ready usually within a few minutes. 
##### The rocketchat settings needed in our deployments are versioned and deployed using the [Vega kluster tool](https://git.viasat.com/vega/kluster)
* Instructions and examples here.
##### The rocketchat apps needed to support the chatbot integration are updated and deployed using the [Vega kluster tool](https://git.viasat.com/vega/kluster)
* Instructions and examples here.
##### You now need to confirm in the rocketchat UI that the newly updated Apps are enabled and restart the server to guarantee all new changes take. 
* Instructions and examples here.