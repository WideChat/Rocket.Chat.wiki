#### This server will host an instance of Rocket Chat that represents all the work related to the Dialog Flow/ Salesforce / bot integration GSOC 2020 projects.

* Branch TBD

#### Public RC Server Instance on Ec2 in our AWS account

##### SSH and port 3000 access is enable
- ```ssh -i "rc_social_instance.pem" ubuntu@ec2-54-81-139-165.compute-1.amazonaws.com```
- Contact Eric.Rosenthal for the pem file.

- ```cd /home/Ubuntu/Rocket.Chat``` Work here to sync the branch and start RC server.
- ```git pull origin <branch_name>```
- ```meteor npm start``` [RC developer guides quick start](https://rocket.chat/docs/developer-guides/quick-start/)
- connect through the load balancer on a standard port here: [https://livechat.viasatconnect.com](https://livechat.viasatconnect.com)
