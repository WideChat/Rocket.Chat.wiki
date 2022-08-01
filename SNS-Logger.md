# Payload

example:
```
{
"dialogflowAgentId": "b5983b72-cac6-4f85-b9d0-be61e543dfe6", - logger

"roomId": "be61e543dfe6:wqbFXoeX2kdSZhSyi", - source
"tabId": "xxxxx" - source
"category": "Agent Transfer", - source
"action": "failed", - source
"properties": {"failure_reason": "no agent available"}, - source
"eventType": "customerAction/session", # this label for actions taken by the visitor only.  Others are "session" (timeout, agent closes, anything the visitor did not touch) - source

"timestamp": 1651688848191  - source
}
```