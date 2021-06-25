### Environments and instances
* `dev.livechat.acc.viasat.io` - dev server managed by Chad Goss, used for livechat development work.
* `dev.veranda.viasat.io` - our current server, used for development team communication, testing, etc...
* `veranda.viasat.io` - another development server where we will be testing container integration and other things. (This might be a good testbed for the WEB PUSH integrations when we are ready to test with a real container)
* `messaging.vega-dev.viasat.io` - DEPRICATED a dev instance being used to test deployments and configurations in the new infrastructures being managed by the Vega core-infrastructure team.
* `messaging.vega-preprod.viasat.io` - a dev instance in the Vega core-infrastructure used for chatbot testing.
* `ba.messaging.vega-preprod.viasat.io` - a dev instance in the Vega core-infrastructure used for brazil chatbot testing.
* `chatbot.vega.viasat.com` - Production instance of chatbot for all US Residential.  Hosted in the prod vega core-infra.
* `ba.chatbot.vega.viasat.com`- Production instance of chatbot for Brazil. Hosted in the prod vega core-infa.
* `viasatconnect.com` - Production instance used for Engineering Chat.  Hosted in the prod vega core-infa.

### Secret Registration
Normal new user registration has been disabled in many of our servers. This is to protect from random users on the internet signing up on our service. 

#### However you can still register a new account from a secret url
* `<hostname>/register/secret_registration`