### NOTE: We will not be using the name `Viasat Connect` for our servers any more.  
* Our Rocketchat instances will now be known as `Vega Messaging` and the PWA eventually embedded into one or more `containers`, based on the Viasat Browser.  
* The `Livechat Widget` will also be used and embedded into various Viasat customer facing applications as the chatbot client for customer support.

### Environments and instances
* `livechat.viasatconnect.com` - dev server managed by David Lassalle, used for livechat development work.
* `dev.veranda.viasat.io` - our current server, used for development team communication, testing, etc...
* `veranda.viasat.io` - another development server where we will be testing container integration and other things. (This might be a good testbed for the WEB PUSH integrations when we are ready to test with a real container)
  - `viasatconnect.com` is currently pointing at this veranda.viasat.io instance.
* `messaging.vega-dev.viasat.io` - a dev instance being used to test deployments and configurations in the new infrastructures being managed by the Vega core-infrastructure team. 
* `messaging.vega-preprod.viasat.io` - this instance will be used as the original prod instance to support the chatbot/livechat/salesforce integration when it goes live in October 2020.
* `messaging.vega-prod.viasat.io` - original instance in the vega-prod core-infrastructure. 
  - `chatbot.vega.viasat.com` - this will be the sticky hostname for the chatbot integrations. It is currently pointing at the preprod messaging instance, but will be portable for when we move into a final Prod environment, scheduled for later in the year. 
