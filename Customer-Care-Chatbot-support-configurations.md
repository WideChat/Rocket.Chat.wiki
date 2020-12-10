The chatbot customer care team will be using our messaging server as its bot client frontend to replace the current Neuroflash client.  Specifically it will be leveraging `Omnichannel`, with the `Livechat Widget`, a `Dialogflow` and a `Salesforce Integration` app. 

Full documentation of server side configurations and requirements [here](https://wiki.viasat.com/display/ACC/Rocket.Chat+Client#Rocket.ChatClient-ServerConfiguration)

## WideChat Repos Involved
Besides the RocketChat repo itself, we have forked 6 other repos in support of the Viasat specific changes required to support chatbot.
* [Rocket.Chat.Livechat](https://github.com/WideChat/Rocket.Chat.Livechat)
    - Referenced in package.json from Rocket.Chat
* [Apps.Dialogflow](https://github.com/WideChat/Apps.Dialogflow)
    - Deployed manually onto production servers
* [Apps.Salesforce.LiveAgent](https://github.com/WideChat/Apps.Salesforce.LiveAgent)
    - Deployed manually onto production servers
* [Rocket.Chat.Apps-engine](https://github.com/WideChat/Rocket.Chat.Apps-engine)
    - Referenced in package.json from Rocket.Chat
* [Rocket.Chat.Apps-cli](https://github.com/WideChat/Rocket.Chat.Apps-cli)
    - Used locally to deploy the Apps
* [Rocket.Chat.Apps-compiler](https://github.com/WideChat/Rocket.Chat.Apps-compiler)
    - Referenced in package.json from Apps-cli
