## Spinnaker
* The messaging app can be deployed in the core-infrastructure through spinnaker.
* The pipeline configurations can be found [here](https://git.viasat.com/vega/messaging/tree/master/pipelines)
* The deployment files referenced in the pipelines can be found [here](https://git.viasat.com/vega/messaging/tree/master/deployment)

### Pipelines
* There are two pipelines available in spinnaker under the Application name 'messaging'
* One pipeline deploys the app, and one deploys the mongodb backup cronjobs, pods, and configurations.
* TODO: another pipeline for on demand mongo restore jobs 

#### Backup job requirements
* Backup cron jobs rely on an s3 bucket which is for the moment will be manually created in the AWS console.
* Bucket naming convention is '<infrastructure-name>-messaging-mongobackups'  (exs. vega-dev-messaging-mongobackups, vega-preprod-messaging-mongobackups)
* The rancher-role in AWS IAM must include a policy which will allow access from the cluster to the bucket.
* Manually create this policy and attach it to the rancher-role
    - ```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::vega-dev-verandamongodumpbackup2"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::vega-dev-verandamongodumpbackup2/*"
        }
    ]
}
```