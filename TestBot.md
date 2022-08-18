This wiki describes how to configure your local RC server during development to run our cypress test suite against the testbot and salesforce emulator.

# Requirements
* A test RC server running on localhost
    * A user on the server `test-bot` with `bot` and `livechat-agent` permissions
    * An Omnichannel Department confgured name `test-bot` that uses the agent named `test-bot`
* Dialogflow.app and Salesforce.app instal led on the RC server
    * The DF.app configured to talk to the testbot
        * Eric can provide the config.json offline, and it will be configured with Agent Name == `test-bot`
    * The SF.app configured to talk to the salesforce emulator
        * Eric can provide the configs offline
* The [WideChat/Rocket.Chat.IntegrationTests](https://github.com/WideChat/Rocket.Chat.IntegrationTests) repo synced on your local machine
* You must create a test widget that points to your RC server and is configured to use your test-bot omnichannel department

# Running Cypress
You will be running cypress from within the WideChat/Rocket.Chat.IntegrationTests `cypress` directory.

## Run against your RC instance
* Edit the cypress/cypress.json file
    * test_bot_link: <your widget location> ## EAR>> Verify this will work with a file or if it needs http
* Follow the README to start cypress on your local machine
* In the search bar search `test_bot` and it will display only the testbot test cases
* Select 'Run integration tests' and your tests will commence


