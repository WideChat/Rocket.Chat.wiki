# Versioner install
The versioner takes care of most of the required server configuration
versioner: https://git.viasat.com/vega/kluster/blob/master/projects/veranda/rest-api/config_controller.py#L89
config file:  https://git.viasat.com/vega/kluster/blob/master/projects/veranda/rest-api/config.json
from directory: kluster/projects/veranda

`./kluster mongodb -name livechat -namespace default --settings -u shubh -p <PWD> -2fa <TOKEN>`

# Manual steps post install
## Dialogflow App: 
projectID, email, private key, environment=preprod (stored in LastPass)

## Salesforce App: 
SF chat endpoint, deploymentID, orgId, buttonID (stored in LastPass)

## Personal Access Token
A personal access token is required for the chatbot fulfillment to retrieve the live chat transcript
https://developer.rocket.chat/api/rest-api/personal-access-tokens

generate and communicate to the chatbot team for fulfillment to use
