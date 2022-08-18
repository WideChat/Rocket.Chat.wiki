<h1>Welcome Event Test</h1><p>We updated the bot so that all interactions now test the "welcome intent" functionality from Rocketchat, which we use for US Res/transferbot:</p><ul style="list-style-type: square;"><li>Upon chat start, RC is configured to disable input and send an event called "Welcome"</li><li>testbot will now handle this event by waiting 6 seconds, and then replying "Hello, this is the RocketChat Test Bot (not the real BrazilBot or any clone)"</li><li>Rocketchat should at this point enable input again</li><li>At this point, the user/cypress can trigger any of the existing tests by using the test intents listed below</li></ul><h1>Intents</h1>

Test Case | Training Phrase/Trigger Phrase | Behavior | Environments | Cypress Test Available
-- | -- | -- | -- | --
Nested Flow Error Trigger | nested flownestnested loop | Triggers the Dialogflow error "More than 10 nested flow transitions detected" | itb/dev, preprod |  
Timer Payload(s) Test | timer payload | Triggers two back-to-back RocketChat timer payloads - "payload1" and "payload2"has event handlers for receiving both payloads, successful handling/payload generation will yield the following output:"testing timer payloads" → "received payload 1, triggering payload 2" → "handling payload 2 event" | itb/dev, preprod | Yes
Close Chat payload | closeclose chat | sends text "Closing the chat/RC room"then sends action"action": {    "name": "df_close_chat"  }verify that you see the text, and that the room is closed in RC afterward | itb/dev, preprod | Yes
"Infinite" loop error trigger | loop | triggers the Dialogflow error "Infinity loop detected" with a truly infinite loop (you should see this error thrown in the rooms/logs) | itb/dev, preprod |  
Handover Payload Test | perform handoverhandover | sends text "firing handoff payload"sends following payload to RC:{  "action": {    "params": {      "salesforceButtonId": "573P00000004H5F"    },    "name": "df_perform_handover"  }}if agents are logged into salesforce, this should escalate to one of them, otherwise should display the "no agents available" text (todo update handler for this) | itb/dev, ? | Yes
Finite loop testing | finite loopfake loop | will trigger a finite loop that loops to the same page 10 times; currently this (falsely) triggers the DF "infinity loop detected" error we hit on the true looping page(NOTE: I have this broken up with timer payloads right now for testing purposes, won't currently behave as specified - under dev) | itb/dev, preprod |  
Partial Response Testing | "partial response" +when prompted, enter time (in seconds) to wait (e.g. 5, 10, etc.) | will trigger a webhook that waits for the specified amount of time, but returns a partial response while the webhook is running before returning a final response (otherwise, without partial responses, you'd have to wait for webhook completion to see both messages) | itb/dev, ? |  
Language Switching | "language" or "change language" | should ask you to select a language, english or portugueseafter selecting, bot should switch to that language and tell you in that languageVERIFY you can switch back (switching back is currently broken, you can only switch once) | itb/dev, ? |  
Message Dropping/"continue_blackout" | message droppingblackouttest blackoutdrop messages... | You will see the following messages"Testing Timer Payload Blackout (please wait while i do a long-running operation, during which your messages should be dropped)"sends a timer payload with a "continue_blackout" value of "true"at this point, a 10s sleep is performed by the backend, simulating a long-running webhook operationType some text and verify that CX does not respond/the text is droppedafter 10s, you should see "Done dropping messages, further messages should not be dropped"at this point, verify that you can send additional messages and they are processed/not dropped | itb/dev, preprod | Yes
Multiple "continue_blackout" message dropping payloads in a row | multiple blackoutmultiple message drop paylaods | once you trigger this intent, you start a ~6 second window (triggered by two back to back timer payloads, each with continue_blackout: true) during which all your messages should be dropped and ignored by RCthere is a "foo" intent that you can hit by spamming the bot with "foo" repeatedly during this 6 seconds - if you see any response at all to "foo" then dropping isn't workingwhen this blackout window completes, you will see the text "Done dropping messages, further messages should not be dropped" | itb/dev, preprod | Yes
Quick Reply Payloads | quick replyquick repliesbutton | this will trigger the quick reply payloads detailed in Rocketchat Custom Payloads, to display three buttons "Billing," "Payments," and "something else". It should also disable the input box until one of these is clicked. When a button is clicked, the bot should display the text "You have chosen “Billing”", "You have chosen “Payments”, etc. based on the button you chose, and then input should be re-enabled. Sends the following payloads to accomplish the above:{   "quickReplies": {     "options": [       {         "text": "Billing",         "buttonStyle": "primary"       },       {         "buttonStyle": "primary",         "text": "Payments"       },       {         "buttonStyle": "primary",         "text": "Something else"       }     ]   } }  {   "customFields": {     "disableInput": true,     "displayTyping": false,     "disableInputMessage": "Please select from the provided options"   } } | {   "quickReplies": {     "options": [       {         "text": "Billing",         "buttonStyle": "primary"       },       {         "buttonStyle": "primary",         "text": "Payments"       },       {         "buttonStyle": "primary",         "text": "Something else"       }     ]   } }  {   "customFields": {     "disableInput": true,     "displayTyping": false,     "disableInputMessage": "Please select from the provided options"   } } | itb/dev | Yes
{   "quickReplies": {     "options": [       {         "text": "Billing",         "buttonStyle": "primary"       },       {         "buttonStyle": "primary",         "text": "Payments"       },       {         "buttonStyle": "primary",         "text": "Something else"       }     ]   } }  {   "customFields": {     "disableInput": true,     "displayTyping": false,     "disableInputMessage": "Please select from the provided options"   } }
Message Queueing, without message dropping | queue window | Handling Multiple Customer Messages - see queue window on this pagetype "queue window" - this will send the following payload to Rocketchat{  "action": {    "params": {      "time": "3",      "eventName": "queueEvent"    },    "name": "df_set_timeout"  }}Rocketchat should send an event back to dialogflow after 3 seconds, starting a window of message queueing - dialogflow, upon receiving this event, will intiate a webhook call that takes 10 seconds to returnduring this 10 seconds, any messages that are type should be ignored and queued until dialogflow respondsafter 10 seconds, DF responds with "Ending the queue window, anything in the queue will be processed now"any messages that you typed during the queue window should be processed now (if your last message was gibberish it will hit the default fallback intent, "hi" will hit the welcome intent, etc.) | itb/dev |  
Message Queueing, with message dropping | queue dropdrop queue | Handling Multiple Customer Messages - see queue window on this pagetype "queue window" - this will send the following payload to Rocketchat{  "action": {    "name": "df_set_timeout",    "params": {      "time": "3",      "eventName": "queue1"    }  }}Rocketchat should send an event back to dialogflow after 3 seconds, starting a window of message queueing - dialogflow, upon receiving this event, will intiate a webhook call that takes 10 seconds to returnduring this 10 seconds, any messages that are type should be ignored and queued until dialogflow respondsDialogflow then sends the following to drop the queued messages:{  "action": {    "name": "drop_queue"  }}after 10 seconds, DF responds with "Ending the queue window, anything in the queue will be dropped now"all messages that you typed during the queue window period should be ignored - you should see no responses for any of them after the window ends | itb/dev |  
Invalid User Input | N/A | send a picture, voice message, anything other than a text messageIf Rocketchat detects invalid input properly, it should send CX an event called "invalidUserInput"CX will respond with "invalid user input detected" |   |  
Agent escalation/handover with Custom Details | "transcript" | sends following payload to RC:{  "action": {    "name": "df_perform_handover",    "params": {      "salesforceId": "500P000000CBAbyIAH",      "customDetail": "[{\"label\": \"BotTranscript__c\", \"value\": \"\\\\<p><strong>agent</strong>: Hi there! I am a virtual assistant, designed to answer questions about your service.</p><p><strong>agent</strong>: How can I help you?</p><p><strong>customer</strong>: Hi</p><p><strong>agent</strong>: Hey there!</p><p><strong>agent</strong>: What can I help you with?</p><p><strong>customer</strong>: i need to talk to an agent</p><p><strong>agent</strong>: Sorry I wasn\\\"t able to address all of your concerns! Would you like me to transfer you to an agent?</p><p><strong>customer</strong>: Chat with agent</p><p><strong>agent</strong>: No problem, I can do that for you.</p>\\\\\", \"entityMaps\": [{\"entityName\": \"LiveChatTranscript\", \"fieldName\": \"BotTranscript__c\"}], \"transcriptFields\": [\"BotTranscript__c\"], \"displayToAgent\": \"True\"}, {\"label\": \"GACMobileAppVersion__c\", \"value\": \"4.0.18\", \"entityFieldMaps\": [{\"entityName\": \"LiveChatTranscript\", \"fieldName\": \"GACMobileAppVersion__c\", \"isFastFillable\": false, \"isAutoQueryable\": true, \"isExactMatchable\": true}], \"transcriptFields\": [\"GACMobileAppVersion__c\"], \"displayToAgent\": \"True\"}]",      "salesforceButtonId": "573P00000004H5K"    }  }}if agents are logged into salesforce, this should escalate to one of them, otherwise should display the "no agents available" text (todo update handler for this)You should see the provided transcript attached to the case | itb/dev |  
Agent escalation/handover with Prechat Details | "prechat""prechat details" | sends text "sending transcript and app version directly in prechat details, in handover payload"TODO add app version back when field name is solidfiedsends following payload to RC:{  "action": {    "name": "df_perform_handover",    "params": {      "salesforceId": "500P000000CB7iDIAT",      "prechatDetails": "[{\"label\": \"BotTranscript__c\", \"value\": \"blah\",\"entityMaps\": [{\"entityName\": \"LiveChatTranscript\",\"fieldName\": \"BotTranscript__c\"}],\"transcriptFields\": [\"BotTranscript__c\"], \"displayToAgent\": \"True\"}]",      "salesforceButtonId": "573P00000004H5K"    }  }}if agents are logged into salesforce, this should escalate to one of them, otherwise should display the "no agents available" text (todo update handler for this)provided transcript ("Blah") should be attached to the case | itb/dev |  
Timer Payload followed by Disable Input Payload | "timer payload with disable input""tpdi" | "Please wait while i load your account info"{  "action": {    "name": "df_set_timeout",    "params": {      "eventName": "validationPause",      "time": "0",      "continue_blackout": "true"    }  }}{  "customFields": {    "disableInput": true,    "displayTyping": false,    "disableInputMessage": "Please wait"  }}RC sends event to kick off a 5 second webhook callinput should remain disabled while the webhook call completes"Done validating, enable input again" | itb/dev (not yet in preprod) |  
Blackout timeout functionality (release user message blackout after 120 seconds) | "blackout timeout" | {  "action": {    "name": "df_set_timeout",    "params": {      "continue_blackout": "true",      "time": "180",      "eventName": "blackoutPause"    }  }}The above payload is sent, which starts a user message blackout window. It schedules an event to be sent in 3 minutes, which will release the blackout. If CX recieves this event, it will say "Received event, releasing blackout if not already expired". During this time period, anything the user types should be dropped for 2 minutes. After 2 minutes, if Rocketchat has correctly expired the blackout window, user text will be processed and CX will say "Input received, ending blackout timeout test". | itb/dev, preprod |  

<p class="auto-cursor-target"><br /></p>Welcome Event Test

We updated the bot so that all interactions now test the "welcome intent" functionality from Rocketchat, which we use for US Res/transferbot:

Upon chat start, RC is configured to disable input and send an event called "Welcome"
testbot will now handle this event by waiting 6 seconds, and then replying "Hello, this is the RocketChat Test Bot (not the real BrazilBot or any clone)"
Rocketchat should at this point enable input again
At this point, the user/cypress can trigger any of the existing tests by using the test intents listed below
Intents
Test Case	Training Phrase/Trigger Phrase	Behavior	Environments	Cypress Test Available
Nested Flow Error Trigger	

nested flow

nest

nested loop

	Triggers the Dialogflow error "More than 10 nested flow transitions detected"	itb/dev, preprod	

Timer Payload(s) Test	timer payload	Triggers two back-to-back RocketChat timer payloads - "payload1" and "payload2"

has event handlers for receiving both payloads, successful handling/payload generation will yield the following output:
"testing timer payloads" → "received payload 1, triggering payload 2" → "handling payload 2 event"
	itb/dev, preprod	Yes
Close Chat payload	close
close chat	
sends text "Closing the chat/RC room"
then sends action
"action": {
    "name": "df_close_chat"
  }
verify that you see the text, and that the room is closed in RC afterward
	itb/dev, preprod	Yes
"Infinite" loop error trigger	loop	
triggers the Dialogflow error "Infinity loop detected" with a truly infinite loop (you should see this error thrown in the rooms/logs)
	itb/dev, preprod	

Handover Payload Test	

perform handover

handover

	
sends text "firing handoff payload"
sends following payload to RC:
{
  "action": {
    "params": {
      "salesforceButtonId": "573P00000004H5F"
    },
    "name": "df_perform_handover"
  }
}


if agents are logged into salesforce, this should escalate to one of them, otherwise should display the "no agents available" text (todo update handler for this)
	itb/dev, ?	Yes
Finite loop testing	

finite loop

fake loop

	
will trigger a finite loop that loops to the same page 10 times; currently this (falsely) triggers the DF "infinity loop detected" error we hit on the true looping page
(NOTE: I have this broken up with timer payloads right now for testing purposes, won't currently behave as specified - under dev)
	itb/dev, preprod	

Partial Response Testing	

"partial response" +
when prompted, enter time (in seconds) to wait (e.g. 5, 10, etc.)

	
will trigger a webhook that waits for the specified amount of time, but returns a partial response while the webhook is running before returning a final response (otherwise, without partial responses, you'd have to wait for webhook completion to see both messages)
	itb/dev, ?	

Language Switching	

"language" or "change language"

	
should ask you to select a language, english or portuguese
after selecting, bot should switch to that language and tell you in that language
VERIFY you can switch back (switching back is currently broken, you can only switch once)
	itb/dev, ?	

Message Dropping/"continue_blackout"	

message dropping

blackout

test blackout

drop messages

...

	
You will see the following messages

"Testing Timer Payload Blackout (please wait while i do a long-running operation, during which your messages should be dropped)"
sends a timer payload with a "continue_blackout" value of "true"
at this point, a 10s sleep is performed by the backend, simulating a long-running webhook operation
Type some text and verify that CX does not respond/the text is dropped
after 10s, you should see "Done dropping messages, further messages should not be dropped"
at this point, verify that you can send additional messages and they are processed/not dropped
	itb/dev, preprod	Yes
Multiple "continue_blackout" message dropping payloads in a row	

multiple blackout
multiple message drop paylaods

	
once you trigger this intent, you start a ~6 second window (triggered by two back to back timer payloads, each with continue_blackout: true) during which all your messages should be dropped and ignored by RC
there is a "foo" intent that you can hit by spamming the bot with "foo" repeatedly during this 6 seconds - if you see any response at all to "foo" then dropping isn't working
when this blackout window completes, you will see the text "Done dropping messages, further messages should not be dropped"
	itb/dev, preprod	Yes
Quick Reply Payloads	

quick reply

quick replies

button

	
this will trigger the quick reply payloads detailed in [Rocketchat Custom Payloads](https://wiki.viasat.com/display/ACC/Rocketchat+Custom+Payloads), to display three buttons "Billing," "Payments," and "something else". It should also disable the input box until one of these is clicked. When a button is clicked, the bot should display the text "You have chosen “Billing”", "You have chosen “Payments”, etc. based on the button you chose, and then input should be re-enabled. 

Sends the following payloads to accomplish the above:

{
  "quickReplies": {
    "options": [
      {
        "text": "Billing",
        "buttonStyle": "primary"
      },
      {
        "buttonStyle": "primary",
        "text": "Payments"
      },
      {
        "buttonStyle": "primary",
        "text": "Something else"
      }
    ]
  }
}

{
  "customFields": {
    "disableInput": true,
    "displayTyping": false,
    "disableInputMessage": "Please select from the provided options"
  }
}




	itb/dev	Yes
Message Queueing, without message dropping	

queue window

	

[Handling Multiple Customer Messages](https://wiki.viasat.com/display/ACC/Handling+Multiple+Customer+Messages) - see queue window on this page

type "queue window" - this will send the following payload to Rocketchat
{
  "action": {
    "params": {
      "time": "3",
      "eventName": "queueEvent"
    },
    "name": "df_set_timeout"
  }
}
Rocketchat should send an event back to dialogflow after 3 seconds, starting a window of message queueing - dialogflow, upon receiving this event, will intiate a webhook call that takes 10 seconds to return
during this 10 seconds, any messages that are type should be ignored and queued until dialogflow responds
after 10 seconds, DF responds with "Ending the queue window, anything in the queue will be processed now"
any messages that you typed during the queue window should be processed now (if your last message was gibberish it will hit the default fallback intent, "hi" will hit the welcome intent, etc.)
	itb/dev	

Message Queueing, with message dropping	

queue drop

drop queue

	

[Handling Multiple Customer Messages](https://wiki.viasat.com/display/ACC/Handling+Multiple+Customer+Messages) - see queue window on this page

type "queue window" - this will send the following payload to Rocketchat
{
  "action": {
    "name": "df_set_timeout",
    "params": {
      "time": "3",
      "eventName": "queue1"
    }
  }
}
Rocketchat should send an event back to dialogflow after 3 seconds, starting a window of message queueing - dialogflow, upon receiving this event, will intiate a webhook call that takes 10 seconds to return
during this 10 seconds, any messages that are type should be ignored and queued until dialogflow responds
Dialogflow then sends the following to drop the queued messages:

{
  "action": {
    "name": "drop_queue"
  }
}

after 10 seconds, DF responds with "Ending the queue window, anything in the queue will be dropped now"
all messages that you typed during the queue window period should be ignored - you should see no responses for any of them after the window ends
	itb/dev	

Invalid User Input	

N/A

	
send a picture, voice message, anything other than a text message
If Rocketchat detects invalid input properly, it should send CX an event called "invalidUserInput"
CX will respond with "invalid user input detected"
	
	

Agent escalation/handover with Custom Details	

"transcript"

	
 sends following payload to RC:
{
  "action": {
    "name": "df_perform_handover",
    "params": {
      "salesforceId": "500P000000CBAbyIAH",
      "customDetail": "[{\"label\": \"BotTranscript__c\", \"value\": \"\\\\<p><strong>agent</strong>: Hi there! I am a virtual assistant, designed to answer questions about your service.</p><p><strong>agent</strong>: How can I help you?</p><p><strong>customer</strong>: Hi</p><p><strong>agent</strong>: Hey there!</p><p><strong>agent</strong>: What can I help you with?</p><p><strong>customer</strong>: i need to talk to an agent</p><p><strong>agent</strong>: Sorry I wasn\\\"t able to address all of your concerns! Would you like me to transfer you to an agent?</p><p><strong>customer</strong>: Chat with agent</p><p><strong>agent</strong>: No problem, I can do that for you.</p>\\\\\", \"entityMaps\": [{\"entityName\": \"LiveChatTranscript\", \"fieldName\": \"BotTranscript__c\"}], \"transcriptFields\": [\"BotTranscript__c\"], \"displayToAgent\": \"True\"}, {\"label\": \"GACMobileAppVersion__c\", \"value\": \"4.0.18\", \"entityFieldMaps\": [{\"entityName\": \"LiveChatTranscript\", \"fieldName\": \"GACMobileAppVersion__c\", \"isFastFillable\": false, \"isAutoQueryable\": true, \"isExactMatchable\": true}], \"transcriptFields\": [\"GACMobileAppVersion__c\"], \"displayToAgent\": \"True\"}]",
      "salesforceButtonId": "573P00000004H5K"
    }
  }
}


if agents are logged into salesforce, this should escalate to one of them, otherwise should display the "no agents available" text (todo update handler for this)
You should see the provided transcript attached to the case
	itb/dev	

Agent escalation/handover with Prechat Details	

"prechat"

"prechat details"

	
sends text "sending transcript and app version directly in prechat details, in handover payload"
TODO add app version back when field name is solidfied
sends following payload to RC:
{
  "action": {
    "name": "df_perform_handover",
    "params": {
      "salesforceId": "500P000000CB7iDIAT",
      "prechatDetails": "[{\"label\": \"BotTranscript__c\", \"value\": \"blah\",\"entityMaps\": [{\"entityName\": \"LiveChatTranscript\",\"fieldName\": \"BotTranscript__c\"}],\"transcriptFields\": [\"BotTranscript__c\"], \"displayToAgent\": \"True\"}]",
      "salesforceButtonId": "573P00000004H5K"
    }
  }
}


if agents are logged into salesforce, this should escalate to one of them, otherwise should display the "no agents available" text (todo update handler for this)
provided transcript ("Blah") should be attached to the case
	itb/dev	

Timer Payload followed by Disable Input Payload	

"timer payload with disable input"

"tpdi"

	
"Please wait while i load your account info"
{
  "action": {
    "name": "df_set_timeout",
    "params": {
      "eventName": "validationPause",
      "time": "0",
      "continue_blackout": "true"
    }
  }
}
{
  "customFields": {
    "disableInput": true,
    "displayTyping": false,
    "disableInputMessage": "Please wait"
  }
}
RC sends event to kick off a 5 second webhook call
input should remain disabled while the webhook call completes
"Done validating, enable input again"
	itb/dev (not yet in preprod)	

Blackout timeout functionality (release user message blackout after 120 seconds)	

"blackout timeout"

	
{
  "action": {
    "name": "df_set_timeout",
    "params": {
      "continue_blackout": "true",
      "time": "180",
      "eventName": "blackoutPause"
    }
  }
}
The above payload is sent, which starts a user message blackout window. It schedules an event to be sent in 3 minutes, which will release the blackout. If CX recieves this event, it will say "Received event, releasing blackout if not already expired". 
During this time period, anything the user types should be dropped for 2 minutes. After 2 minutes, if Rocketchat has correctly expired the blackout window, user text will be processed and CX will say "Input received, ending blackout timeout test". 
	itb/dev, preprod