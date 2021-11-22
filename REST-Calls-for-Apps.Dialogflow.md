## API:

1. `getAppIdByName(appName: string)`: Retuns App ID
2. `updateAppSettingById(appId: string, settingId: string, value: any)`: Changes the value of a setting using app ID. 

- settingID can be found in `App/config/Settings.ts`  ![image](https://user-images.githubusercontent.com/18405180/138768781-0ab4375a-c0ad-454f-95e9-112bff4af1cc.png)
- value can be number, string, or json object/array.

3. `updateAppSettingByName(appName: string, settingId: string, value: any)`: Changes the value of a setting using app name.  

### API for Multiple Agent JSON

1. `updateAgentConfig(appName: string, settingId: string, agentName: string, value: any)`

2. `addAgentConfig(appName: string, settingId: string, value: any)`

3. `getAgentConfig(appName: string, settingId: string, agentName: string)`

4. `deleteAgentConfig(appName: string, settingId: string, agentName: string, value: any)`


### Examples:

 1. Inside an async function
```
const appId = await getAppIdByName('Dialogflow');

await updateAppSettingById(appId, 'dialogflow_customer_timeout_time', 240);

```
2. Inside a sync function
```
const newDFVersions = [
            { key: 'ES', i18nLabel: 'ES' },
            { key: 'CX', i18nLabel: 'CX' },
        ]
Promise.await( updateAppSettingByName( 'Dialogflow', 'dialog_flow_version', newDFVersions ) )
```

## REST Calls:

1. ### For `getAppIdByName`:

`${ URL }/api/apps/appname/ ${ name }`

#### Type: 
GET

#### URL parameters:
| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| name      | Name of the App whose ID we request | Dialogflow    |

#### Head parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
|    X-Auth-Token    | Authorization token granted upon login | 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq    |
|    X-User-Id  |  User Id granted upon login | aobEdbYhXfu5hkeqG    |

#### Returns: 
*App ID* as string.

#### Example Call:

```
curl -H "X-Auth-Token : 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq" \
     -H "X-User-Id: aobEdbYhXfu5hkeqG" \
     -H "Content-type: application/json" \
     http://localhost:3000/api/apps/appname/Dialogflow 
```

2. ### For `updateAppSettingById`:

`${ URL }/api/apps/${ appId }/settings/ ${ settingId }`

#### Type: 
POST

#### URL parameters:
| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| appId      | Id of the App |  21b7d3ba-031b-41d9-8ff2-fbbfa081ae90 |
| settingID      | Id of the setting  | agents  |

#### Head parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| X-User-Id      | Authorization token granted upon login | 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq    |
| X-Auth-Token      |  User Id granted upon login | aobEdbYhXfu5hkeqG    |

#### Body parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| value      | New value of the setting| ``` { ``` <br />```"omnichannel_agent1_name": { ``` <br /> ```"project_id": "", ``` <br /> ```      "client_email": "",``` <br /> ```"agent_id": "",``` <br /> ```"agent_region": "",``` <br /> ```"agent_default_language": "EN",``` <br /> ``` "environment_id": "",``` <br /> ``` "private_key": "",``` <br /> ``` "agent_version": ""``` <br /> ``` },``` <br /> ``` "omnichannel_agent2_name": {...}``` <br /> ``` }```   |


#### Returns: 
`{ success: true }`

#### Example Call:
```
curl -H "X-Auth-Token : 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq" \
     -H "X-User-Id: aobEdbYhXfu5hkeqG" \
     -H "Content-type: application/json" \
     http://localhost:3000/api/apps/21b7d3ba-031b-41d9-8ff2-fbbfa081ae90/settings/agents  \
     -d '{ "value": { ... } }'
```

3. ### For `updateAppSettingByName`:

`${ URL }/api/apps/appname/${ name }/settings/ ${ settingId }`

#### Type: 
POST

#### URL parameters:
| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| name      | Name of the App whose ID we request | Dialogflow    |
| settingID      | Id of the setting  | agents  |

#### Head parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| X-User-Id      | Authorization token granted upon login | 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq    |
| X-Auth-Token      |  User Id granted upon login | aobEdbYhXfu5hkeqG    |

#### Body parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| value      | New value of the setting| ``` { ``` <br />```"omnichannel_agent1_name": { ``` <br /> ```"project_id": "", ``` <br /> ```      "client_email": "",``` <br /> ```"agent_id": "",``` <br /> ```"agent_region": "",``` <br /> ```"agent_default_language": "EN",``` <br /> ``` "environment_id": "",``` <br /> ``` "private_key": "",``` <br /> ``` "agent_version": ""``` <br /> ``` },``` <br /> ``` "omnichannel_agent2_name": {...}``` <br /> ``` }```   |


#### Returns: 
`{ success: true }`

#### Example Call:
```
curl -H "X-Auth-Token : 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq" \
     -H "X-User-Id: aobEdbYhXfu5hkeqG" \
     -H "Content-type: application/json" \
     http://localhost:3000/api/apps/appname/Dialogflow/settings/agents  \
     -d '{ "value": { ... } }'
```

<hr>

### REST Calls for Multiple Agent JSON

1. ### For `updateAgentConfig`:

`${ URL }/api/apps/appname/${ name }/settings/ ${ settingId }/ ${ agentName }`

#### Type: 
PUT

#### URL parameters:
| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| name      | Name of the App whose ID we request | Dialogflow    |
| settingID      | Id of the setting  | agents  |
| agentName      | Name of the target agent in JSON  | mexico_agent  |

#### Head parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| X-User-Id      | Authorization token granted upon login | 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq    |
| X-Auth-Token      |  User Id granted upon login | aobEdbYhXfu5hkeqG    |

#### Body parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| value      | New value of the target agent| ``` { ``` <br /> ```"project_id": "", ``` <br /> ```      "client_email": "",``` <br /> ```"agent_id": "",``` <br /> ```"agent_region": "",``` <br /> ```"agent_default_language": "EN",``` <br /> ``` "environment_id": "",``` <br /> ``` "private_key": "",``` <br /> ``` "agent_version": ""``` <br /> ``` }```   |


#### Returns: 
`{ success: true }`

#### Example Call:
```
curl -H "X-Auth-Token : 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq" \
     -H "X-User-Id: aobEdbYhXfu5hkeqG" \
     -H "Content-type: application/json" \
     http://localhost:3000/api/apps/appname/Dialogflow/settings/agents/mexico-bot  \
     -d '{ "value": { ... } }'
```

2. ### For `addAgentConfig`:

`${ URL }/api/apps/appname/${ name }/settings/ ${ settingId }/ $ { agentName }`

#### Type: 
POST

#### URL parameters:
| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| name      | Name of the App whose ID we request | Dialogflow    |
| settingID      | Id of the setting  | agents  |
| agentName      | Name of the new agent to add in JSON  | mexico_agent  |

#### Head parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| X-User-Id      | Authorization token granted upon login | 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq    |
| X-Auth-Token      |  User Id granted upon login | aobEdbYhXfu5hkeqG    |

#### Body parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| value      | New agent |``` { ``` <br /> ```"project_id": "", ``` <br /> ```      "client_email": "",``` <br /> ```"agent_id": "",``` <br /> ```"agent_region": "",``` <br /> ```"agent_default_language": "EN",``` <br /> ``` "environment_id": "",``` <br /> ``` "private_key": "",``` <br /> ``` "agent_version": ""``` <br /> ``` }```   |


#### Returns: 
`{ success: true }`

#### Example Call:
```
curl -H "X-Auth-Token : 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq" \
     -H "X-User-Id: aobEdbYhXfu5hkeqG" \
     -H "Content-type: application/json" \
     http://localhost:3000/api/apps/appname/Dialogflow/settings/agents/mexico_agent  \
     -d '{ "value": { ... } }'
```

3. ### For `getAgentConfig`:

`${ URL }/api/apps/appname/${ name }/settings/ ${ settingId }/ $ { agentName }`

#### Type: 
GET

#### URL parameters:
| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| name      | Name of the App whose ID we request | Dialogflow    |
| settingID      | Id of the setting  | agents  |
| agentName      | Name of the new agent to get from JSON  | mexico_agent  |

#### Head parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| X-User-Id      | Authorization token granted upon login | 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq    |
| X-Auth-Token      |  User Id granted upon login | aobEdbYhXfu5hkeqG    |


#### Returns: 
`{ mexico_agent: { ... } }`

#### Example Call:
```
curl -H "X-Auth-Token : 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq" \
     -H "X-User-Id: aobEdbYhXfu5hkeqG" \
     -H "Content-type: application/json" \
     http://localhost:3000/api/apps/appname/Dialogflow/settings/agents/mexico_agent  
```

4. ### For `deleteAgentConfig`:

`${ URL }/api/apps/appname/${ name }/settings/ ${ settingId }/ $ { agentName }`

#### Type: 
DELETE

#### URL parameters:
| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| name      | Name of the App whose ID we request | Dialogflow    |
| settingID      | Id of the setting  | agents  |
| agentName      | Name of the new agent to delete from JSON  | mexico_agent  |

#### Head parameters:

| Parameter | Description                         | Example Value |
|-----------|-------------------------------------|---------------|
| X-User-Id      | Authorization token granted upon login | 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq    |
| X-Auth-Token      |  User Id granted upon login | aobEdbYhXfu5hkeqG    |


#### Returns: 
`{ success: true }`

#### Example Call:
```
curl -H "X-Auth-Token : 9HqLlyZOugoStsXCUfD_0YdwnNnunAJF8V47U3QHXSq" \
     -H "X-User-Id: aobEdbYhXfu5hkeqG" \
     -H "Content-type: application/json" \
     http://localhost:3000/api/apps/appname/Dialogflow/settings/agents/mexico_agent  
```