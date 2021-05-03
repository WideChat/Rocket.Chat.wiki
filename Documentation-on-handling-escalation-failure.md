# Documentation on handling escalation failures (_Failed To Handover_).
Whenever Dialog flow Application in unable to handle a case it escalates the case and transfer's it to a Salesforce LiveAgent.
This escalation process involves communication between multiple apps/modules and hence it is prone to failures.
We have added some log point in our RocketChat application to catch and log those failures under a common log message **Failed To Handover**.

## Cases when escalation may fail.
Since escalation involves a lot of steps and communication between multiple apps/modules, there can be number of failures that may happen, Some of them are being tracked under log points and are documented below.

### When no live agents are available ([Link to PR](https://github.com/WideChat/Apps.Salesforce.LiveAgent/pull/25)).
This log point will trigger when no Live Agents are currently online on Salesforce organization. it won't track any failure in Rocket.Chat application.

**Steps to reproduce:**
1. Make sure LiveChat widget currently works without any issues and is able to escalate cases.
2. Make all live agents offline in Salesforce Organization ([Service Console](https://developer.salesforce.com/)).
3. That's all, You're all set.
4. Go to [Rocket.Chat LiveChat widget](http://localhost:3000/livechat) and try to escalate a case.
5. It will fail to escalate with a message **Failed To Handover**.

**Screenshot of log point:**

![All Agents Offline](https://user-images.githubusercontent.com/24320496/116863462-f6d63b80-ac23-11eb-90a5-579baece1bfa.png)

### When app is not configured properly with Salesforce ([Link to PR](https://github.com/WideChat/Apps.Salesforce.LiveAgent/pull/25)).
Salesforce configuration are the unique URLs/Tokens which is required to connect with Salesforce organization
- [Salesforce Chat Endpoint](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/live_agent_cloud_setup_get_settings.htm)
- [Salesforce Organization ID](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/live_agent_cloud_setup_get_settings.htm)
- [Salesforce Deployment ID](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/live_agent_cloud_setup_get_settings.htm#lac_options_dl)
- [Salesforce Button ID](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/live_agent_cloud_setup_get_settings.htm#lac_options_dl)

This log point will trigger when Salesforce configuration are not entered correctly in:
- [Rocket.Chat Admin Settings](http://localhost:3000/admin/apps)
- [DialogFlow Console](https://dialogflow.cloud.google.com/)

**Steps to reproduce:**
1. Make sure LiveChat widget currently works without any issues and is able to escalate cases.
2. Misconfigure your Salesforce configuration in either **DialogFlow console** or **Rocket.Chat admin settings** or **Both**.
3. Steps to misconfigure Salesforce configuration for **Rocket.Chat admin settings**.
    - Go to [Rocket.Chat](http://localhost:3000/) app.
    - Open [⚙️Administration Settings > Apps](http://localhost:3000/admin/apps).
    - Open **Saleforce Live Agent Integration**.
    - Scroll down to **Salesforce Chat Endpoint** and following this will be 3 more Salesforce config fields as mentioned [above](#when-app-is-not-configured-properly-with-salesforce). 
    - Misconfigure any of the 4 fields mentioned [above](#when-app-is-not-configured-properly-with-salesforce).
4. Steps to misconfigure Salesforce configuration for **DialogFlow Console**.
   - Go to [DialogFlow Console](https://dialogflow.cloud.google.com/).
   - Go to Intents and select the Intent that's responsible for escalation via **Handover** phrase.
   - Scroll down to **Responses**, It will be having **salesforceButtonId** and **salesforceId** entries.
   - Misconfigure either of these entries.
5. Now since you have properly misconfigured the Salesforce config, you're all set.
6. Go to [Rocket.Chat LiveChat widget](http://localhost:3000/livechat) and try to escalate a case.
7. It will fail to escalate with a message **Failed To Handover**.

**Screenshot of log point:**

![Incorrect Salesforce configuration](https://user-images.githubusercontent.com/24320496/116487158-f0a33080-a8ac-11eb-95a4-105894718be4.png)

### When Salesforce bot user is offline/disabled ([Link to PR](https://github.com/WideChat/Apps.Dialogflow/pull/56)).
Salesforce bot is a user with roles set as **bot** and **livechat-agent**, it is responsible to handling cases and transferring them to either different departments or Rocket.Chat Apps.
This log point will trigger in any situation when **salesforce-live-agent-integration.bot** user is offline or deactivated, and DialogFlow tries to escalate the case.

**Steps to reproduce:**
1. Make sure LiveChat widget currently works without any issues and is able to escalate cases.
2. Logout from **salesforce-live-agent-integration.bot** user or deactivate it.
3. To check if bot user is offline:
    - go to [⚙️Administration Settings > Users](http://localhost:3000/admin/users).
    - Identify your **salesforce-live-agent-integration.bot** user, it maybe of any name for you.
    - Check the session status, it should be offline.
4. To deactivate a user:
   - go to [⚙️Administration Settings > Users](http://localhost:3000/admin/users).
   - Identify your **salesforce-live-agent-integration.bot** user and click on it.
   - Now click on 3 dot menu and click on **Deactivate**.
5. Since your **salesforce-live-agent-integration.bot** user is out of service, you're all set.
6. Go to [Rocket.Chat LiveChat widget](http://localhost:3000/livechat) and try to escalate a case.
7. It will fail to escalate with a message **Failed To Handover**.

**Screenshot of log point:**

![Salesforce bot user offline/deactivated](https://user-images.githubusercontent.com/24320496/115404494-0197d600-a20b-11eb-9662-df558dcb733e.png)
