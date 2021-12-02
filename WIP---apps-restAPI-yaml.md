```
openapi: 3.1.0
info:
  title: rc_app_api
  version: '1.0'
servers:
  - url: '[url]/api/apps'
    description: URL of RC Server
paths:
  '/{id}/settings/{setting-id}':
    parameters:
      - schema:
          type: string
        name: id
        in: path
        required: true
        description: Id of the App.
      - schema:
          type: string
        name: setting-id
        in: path
        required: true
        description: Id of the target Setting.
    get:
      summary: getSetting
      tags:
        - app
        - setting
        - general
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                x-examples:
                  example-1:
                    setting:
                      id: log_level
                      public: true
                      type: select
                      packageValue: '0'
                      value: '2'
                      values:
                        - key: '0'
                          i18nLabel: 0_Errors_Only
                        - key: '1'
                          i18nLabel: 1_Errors_and_Information
                        - key: '2'
                          i18nLabel: 2_Erros_Information_and_Debug
                      i18nLabel: dialogflow_log_level
                      i18nDescription: dialogflow_log_level_description
                      required: false
                      createdAt: '2021-11-29T17:46:17.363Z'
                      updatedAt: '2021-11-30T14:15:07.345Z'
                    success: true
                properties:
                  setting:
                    type: object
                  success:
                    type: boolean
                required:
                  - setting
                  - success
              examples:
                app setting example:
                  value:
                    setting:
                      id: log_level
                      public: true
                      type: select
                      packageValue: '0'
                      value: '2'
                      values:
                        - key: '0'
                          i18nLabel: 0_Errors_Only
                        - key: '1'
                          i18nLabel: 1_Errors_and_Information
                        - key: '2'
                          i18nLabel: 2_Erros_Information_and_Debug
                      i18nLabel: dialogflow_log_level
                      i18nDescription: dialogflow_log_level_description
                      required: false
                      createdAt: '2021-11-29T17:46:17.363Z'
                      updatedAt: '2021-11-30T14:15:07.345Z'
                    success: true
            application/xml:
              schema:
                type: object
                properties: {}
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: No value in request body
              examples:
                No Setting found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {id}'
                No App found:
                  value:
                    success: false
                    error: 'No App found by the id of: {id}'
      operationId: get-id-settings-settingId-'
      parameters: []
      description: Returns and Updates the value of Setting with the specified setting-id on the App with the specified id
    post:
      summary: updateSetting
      tags:
        - app
        - setting
        - general
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  sucess:
                    type: boolean
                required:
                  - sucess
                x-examples:
                  example-1:
                    sucess: true
              examples:
                post app setting loglevel:
                  value:
                    success: true
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: No value in request body
              examples:
                No value in request body:
                  value:
                    success: false
                    error: No value in request body
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: "log_levesl"'
              examples:
                No Setting found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {id}'
                No App found:
                  value:
                    success: false
                    error: 'No App by the id of: {id}'
      operationId: post-id-settings-settingId-'
      parameters: []
      requestBody:
        content:
          application/json:
            schema:
              description: ''
              type: object
              x-examples:
                example-1:
                  value: {}
              properties:
                value:
                  type:
                    - boolean
                    - integer
                    - array
                    - string
                  items: {}
              required:
                - value
            examples:
              Setting Example:
                value:
                  value: any
  '/{id}/settings/{setting-id}/{agent-name}':
    parameters:
      - schema:
          type: string
        name: id
        in: path
        required: true
        description: Id of the App.
      - schema:
          type: string
        name: setting-id
        in: path
        required: true
        description: Id of the target Setting.
      - schema:
          type: string
        name: agent-name
        in: path
        required: true
        description: Username of the Agent.
    get:
      summary: getAgentConfig
      tags:
        - app
        - setting
        - general
        - multiagent
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  agentConfig:
                    type: object
                    properties:
                      project_id:
                        type: string
                        minLength: 1
                      client_email:
                        type: string
                      agent_id:
                        type: string
                      agent_region:
                        type: string
                      agent_default_language:
                        type: string
                        minLength: 1
                      environment_id:
                        type: string
                      private_key:
                        type: string
                      agent_version:
                        type: string
                      fallback_responses_limit:
                        type: number
                      fallback_target_department:
                        type: string
                        minLength: 1
                      handover_message:
                        type: string
                        minLength: 1
                      no_agents_for_handover_message:
                        type: string
                      service_unavailable_message:
                        type: string
                        minLength: 1
                      close_chat_message:
                        type: string
                        minLength: 1
                      hide_quickreplies:
                        type: boolean
                      enable_chat_closed_by_visitor_event:
                        type: boolean
                      chat_closed_by_visitor_event:
                        type: string
                        minLength: 1
                      enable_welcome_message:
                        type: boolean
                      welcome_message:
                        type: string
                        minLength: 1
                      welcome_intent_on_start:
                        type: boolean
                      enable_customer_timeout:
                        type: boolean
                      customer_timeout_time:
                        type: number
                      customer_timeout_warning_time:
                        type: number
                      customer_timeout_warning_message:
                        type: string
                        minLength: 1
                      session_maintenance_interval:
                        type: string
                        minLength: 1
                      session_maintenance_event_name:
                        type: string
                        minLength: 1
                    required:
                      - project_id
                      - client_email
                      - agent_id
                      - agent_region
                      - agent_default_language
                      - environment_id
                      - private_key
                      - agent_version
                      - fallback_responses_limit
                      - fallback_target_department
                      - handover_message
                      - no_agents_for_handover_message
                      - service_unavailable_message
                      - close_chat_message
                      - hide_quickreplies
                      - enable_chat_closed_by_visitor_event
                      - chat_closed_by_visitor_event
                      - enable_welcome_message
                      - welcome_message
                      - welcome_intent_on_start
                      - enable_customer_timeout
                      - customer_timeout_time
                      - customer_timeout_warning_time
                      - customer_timeout_warning_message
                      - session_maintenance_interval
                      - session_maintenance_event_name
                  success:
                    type: boolean
                required:
                  - agentConfig
                  - success
                x-examples:
                  example-1:
                    agentConfig:
                      project_id: '2'
                      client_email: ''
                      agent_id: ''
                      agent_region: ''
                      agent_default_language: EN
                      environment_id: ''
                      private_key: ''
                      agent_version: ''
                      fallback_responses_limit: 3
                      fallback_target_department: Viasat Customer Support
                      handover_message: Connecting you with a live agent
                      no_agents_for_handover_message: ''
                      service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                      close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                      hide_quickreplies: true
                      enable_chat_closed_by_visitor_event: true
                      chat_closed_by_visitor_event: end_live_chat
                      enable_welcome_message: true
                      welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                      welcome_intent_on_start: true
                      enable_customer_timeout: false
                      customer_timeout_time: 240
                      customer_timeout_warning_time: 180
                      customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                      session_maintenance_interval: 5 minutes
                      session_maintenance_event_name: session_maintenance
                    success: true
              examples:
                agent_example:
                  value:
                    agentConfig:
                      project_id: '2'
                      client_email: ''
                      agent_id: ''
                      agent_region: ''
                      agent_default_language: EN
                      environment_id: ''
                      private_key: ''
                      agent_version: ''
                      fallback_responses_limit: 3
                      fallback_target_department: Viasat Customer Support
                      handover_message: Connecting you with a live agent
                      no_agents_for_handover_message: ''
                      service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                      close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                      hide_quickreplies: true
                      enable_chat_closed_by_visitor_event: true
                      chat_closed_by_visitor_event: end_live_chat
                      enable_welcome_message: true
                      welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                      welcome_intent_on_start: true
                      enable_customer_timeout: false
                      customer_timeout_time: 240
                      customer_timeout_warning_time: 180
                      customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                      session_maintenance_interval: 5 minutes
                      session_maintenance_event_name: session_maintenance
                    success: true
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No App found by the id of: 21b7d3nba-031b-41d9-8ff2-fbbfa081ae90'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found by the id of: {appId}'
                No Setting Sound:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'Error: No agent found with name {agent}'
      operationId: get-id-settings-settingId-agentName'
      parameters: []
      description: 'Returns, adds, updates and deletes agents using an agent-name in the setting with the specified setting-id in App with the specified id.'
    post:
      summary: addAgentConfig
      tags:
        - app
        - setting
        - general
        - multiagent
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                required:
                  - success
                x-examples:
                  example-1:
                    success: false
              examples:
                Post Agent Success:
                  value:
                    success: true
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
              examples:
                No value:
                  value:
                    success: true
                    error: No value in request body
        '404':
          description: Not Found
          headers: {}
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No App found by the id of: {agentId}'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found by the id of: {appId}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'No Agent found with the name: {agent}'
            application/xml:
              schema:
                type: object
                properties: {}
            multipart/form-data:
              schema:
                type: object
                properties: {}
      operationId: post-id-settings-settingId-agentName'
      requestBody:
        content:
          application/json:
            schema:
              description: ''
              type: object
              properties:
                value:
                  type: object
                  properties:
                    project_id:
                      type: string
                      minLength: 1
                    client_email:
                      type: string
                    agent_id:
                      type: string
                    agent_region:
                      type: string
                    agent_default_language:
                      type: string
                      minLength: 1
                    environment_id:
                      type: string
                    private_key:
                      type: string
                    agent_version:
                      type: string
                    fallback_responses_limit:
                      type: number
                    fallback_target_department:
                      type: string
                      minLength: 1
                    handover_message:
                      type: string
                      minLength: 1
                    no_agents_for_handover_message:
                      type: string
                    service_unavailable_message:
                      type: string
                      minLength: 1
                    close_chat_message:
                      type: string
                      minLength: 1
                    hide_quickreplies:
                      type: boolean
                    enable_chat_closed_by_visitor_event:
                      type: boolean
                    chat_closed_by_visitor_event:
                      type: string
                      minLength: 1
                    enable_welcome_message:
                      type: boolean
                    welcome_message:
                      type: string
                      minLength: 1
                    welcome_intent_on_start:
                      type: boolean
                    enable_customer_timeout:
                      type: boolean
                    customer_timeout_time:
                      type: number
                    customer_timeout_warning_time:
                      type: number
                    customer_timeout_warning_message:
                      type: string
                      minLength: 1
                    session_maintenance_interval:
                      type: string
                      minLength: 1
                    session_maintenance_event_name:
                      type: string
                      minLength: 1
                  required:
                    - project_id
                    - client_email
                    - agent_id
                    - agent_region
                    - agent_default_language
                    - environment_id
                    - private_key
                    - agent_version
                    - fallback_responses_limit
                    - fallback_target_department
                    - handover_message
                    - no_agents_for_handover_message
                    - service_unavailable_message
                    - close_chat_message
                    - hide_quickreplies
                    - enable_chat_closed_by_visitor_event
                    - chat_closed_by_visitor_event
                    - enable_welcome_message
                    - welcome_message
                    - welcome_intent_on_start
                    - enable_customer_timeout
                    - customer_timeout_time
                    - customer_timeout_warning_time
                    - customer_timeout_warning_message
                    - session_maintenance_interval
                    - session_maintenance_event_name
              required:
                - value
              x-examples:
                example-1:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
            examples:
              Agent Example:
                value:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
    put:
      summary: updateAgentConfig
      tags:
        - app
        - setting
        - general
        - multiagent
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  sucess:
                    type: boolean
                required:
                  - sucess
                x-examples:
                  example-1:
                    sucess: true
              examples:
                Agent Update Success:
                  value:
                    sucess: true
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: No value in request body
              examples:
                No value:
                  value:
                    success: false
                    error: No value in request body
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found by the id of: {appId}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'No Agent found with the name: {agent}'
      operationId: put-id-settings-settingId-agentName'
      requestBody:
        content:
          application/json:
            schema:
              description: ''
              type: object
              properties:
                value:
                  type: object
                  properties:
                    project_id:
                      type: string
                      minLength: 1
                    client_email:
                      type: string
                    agent_id:
                      type: string
                    agent_region:
                      type: string
                    agent_default_language:
                      type: string
                      minLength: 1
                    environment_id:
                      type: string
                    private_key:
                      type: string
                    agent_version:
                      type: string
                    fallback_responses_limit:
                      type: number
                    fallback_target_department:
                      type: string
                      minLength: 1
                    handover_message:
                      type: string
                      minLength: 1
                    no_agents_for_handover_message:
                      type: string
                    service_unavailable_message:
                      type: string
                      minLength: 1
                    close_chat_message:
                      type: string
                      minLength: 1
                    hide_quickreplies:
                      type: boolean
                    enable_chat_closed_by_visitor_event:
                      type: boolean
                    chat_closed_by_visitor_event:
                      type: string
                      minLength: 1
                    enable_welcome_message:
                      type: boolean
                    welcome_message:
                      type: string
                      minLength: 1
                    welcome_intent_on_start:
                      type: boolean
                    enable_customer_timeout:
                      type: boolean
                    customer_timeout_time:
                      type: number
                    customer_timeout_warning_time:
                      type: number
                    customer_timeout_warning_message:
                      type: string
                      minLength: 1
                    session_maintenance_interval:
                      type: string
                      minLength: 1
                    session_maintenance_event_name:
                      type: string
                      minLength: 1
                  required:
                    - project_id
                    - client_email
                    - agent_id
                    - agent_region
                    - agent_default_language
                    - environment_id
                    - private_key
                    - agent_version
                    - fallback_responses_limit
                    - fallback_target_department
                    - handover_message
                    - no_agents_for_handover_message
                    - service_unavailable_message
                    - close_chat_message
                    - hide_quickreplies
                    - enable_chat_closed_by_visitor_event
                    - chat_closed_by_visitor_event
                    - enable_welcome_message
                    - welcome_message
                    - welcome_intent_on_start
                    - enable_customer_timeout
                    - customer_timeout_time
                    - customer_timeout_warning_time
                    - customer_timeout_warning_message
                    - session_maintenance_interval
                    - session_maintenance_event_name
              required:
                - value
              x-examples:
                example-1:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
            examples:
              Agent Example:
                value:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
    delete:
      summary: deleteAgentConfig
      tags:
        - app
        - setting
        - general
        - multiagent
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                required:
                  - success
                x-examples:
                  example-1:
                    success: false
              examples:
                Agent Delete Success:
                  value:
                    success: true
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found by the id of: {appId}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'No Agent found with the name: {agent}'
      operationId: delete-id-settings-settingId-agentName'
  '/appname/{name}/settings/{setting-id}':
    parameters:
      - schema:
          type: string
        name: name
        in: path
        required: true
        description: Name of the App.
      - schema:
          type: string
        name: setting-id
        in: path
        required: true
        description: Id of the target setting.
    get:
      summary: getAppSetting
      tags:
        - app
        - setting
        - general
        - name
        - app name
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  setting:
                    type: object
                    properties:
                      id:
                        type: string
                        minLength: 1
                      public:
                        type: boolean
                      type:
                        type: string
                        minLength: 1
                      packageValue:
                        type: string
                        minLength: 1
                      value:
                        type: string
                        minLength: 1
                      values:
                        type: string
                      i18nLabel:
                        type: string
                        minLength: 1
                      i18nDescription:
                        type: string
                        minLength: 1
                      required:
                        type: boolean
                      createdAt:
                        type: string
                        minLength: 1
                      updatedAt:
                        type: string
                        minLength: 1
                    required:
                      - id
                      - public
                      - type
                      - packageValue
                      - value
                      - values
                      - i18nLabel
                      - i18nDescription
                      - required
                      - createdAt
                      - updatedAt
                  success:
                    type: boolean
                required:
                  - setting
                  - success
                x-examples:
                  example-1:
                    setting:
                      id: log_level
                      public: true
                      type: select
                      packageValue: '0'
                      value: '2'
                      values: ''
                      i18nLabel: dialogflow_log_level
                      i18nDescription: dialogflow_log_level_description
                      required: false
                      createdAt: '2021-11-29T17:46:17.363Z'
                      updatedAt: '2021-11-30T14:15:07.345Z'
                    success: true
              examples:
                Setting example:
                  value:
                    setting:
                      id: log_level
                      public: true
                      type: select
                      packageValue: '0'
                      value: '2'
                      values:
                        - key: '0'
                          i18nLabel: 0_Errors_Only
                        - key: '1'
                          i18nLabel: 1_Errors_and_Information
                        - key: '2'
                          i18nLabel: 2_Erros_Information_and_Debug
                      i18nLabel: dialogflow_log_level
                      i18nDescription: dialogflow_log_level_description
                      required: false
                      createdAt: '2021-11-29T17:46:17.363Z'
                      updatedAt: '2021-11-30T14:15:07.345Z'
                    success: true
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: {id}'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found with the name: {appName}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {id}'
      operationId: get-appname-name-settings-settingId
      description: Returns and Updates the value of Setting with the specified setting-id on the App with the specified name.
    post:
      summary: updateAppSetting
      tags:
        - app
        - setting
        - general
        - name
        - app name
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                required:
                  - success
                x-examples:
                  example-1:
                    success: true
              examples:
                Update Setting Success:
                  value:
                    success: true
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: No value in request body
              examples:
                No value:
                  value:
                    success: false
                    error: No value in request body
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: "agednts"'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found with the name: {appName}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {agentId}'
      operationId: post-appname-name-settings-settingId
      requestBody:
        content:
          application/json:
            schema:
              description: ''
              type: object
              x-examples:
                example-1:
                  value: any
              properties:
                value:
                  type:
                    - string
                    - integer
                    - boolean
                    - array
                  minLength: 1
                  items: {}
              required:
                - value
  '/app-name/{name}/settings/{setting-id}/{agent-name}':
    parameters:
      - schema:
          type: string
        name: name
        in: path
        required: true
        description: Name of the App.
      - schema:
          type: string
        name: setting-id
        in: path
        required: true
        description: Id of the Setting.
      - schema:
          type: string
        name: agent-name
        in: path
        required: true
        description: Username of the Agent.
    get:
      summary: getAgentConfig
      tags:
        - app
        - setting
        - multiagent
        - name
        - app name
        - multiagent config
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  project_id:
                    type: string
                    minLength: 1
                  client_email:
                    type: string
                  agent_id:
                    type: string
                  agent_region:
                    type: string
                  agent_default_language:
                    type: string
                    minLength: 1
                  environment_id:
                    type: string
                  private_key:
                    type: string
                  agent_version:
                    type: string
                  fallback_responses_limit:
                    type: number
                  fallback_target_department:
                    type: string
                    minLength: 1
                  handover_message:
                    type: string
                    minLength: 1
                  no_agents_for_handover_message:
                    type: string
                  service_unavailable_message:
                    type: string
                    minLength: 1
                  close_chat_message:
                    type: string
                    minLength: 1
                  hide_quickreplies:
                    type: boolean
                  enable_chat_closed_by_visitor_event:
                    type: boolean
                  chat_closed_by_visitor_event:
                    type: string
                    minLength: 1
                  enable_welcome_message:
                    type: boolean
                  welcome_message:
                    type: string
                    minLength: 1
                  welcome_intent_on_start:
                    type: boolean
                  enable_customer_timeout:
                    type: boolean
                  customer_timeout_time:
                    type: number
                  customer_timeout_warning_time:
                    type: number
                  customer_timeout_warning_message:
                    type: string
                    minLength: 1
                  session_maintenance_interval:
                    type: string
                    minLength: 1
                  session_maintenance_event_name:
                    type: string
                    minLength: 1
                  success:
                    type: boolean
                required:
                  - project_id
                  - client_email
                  - agent_id
                  - agent_region
                  - agent_default_language
                  - environment_id
                  - private_key
                  - agent_version
                  - fallback_responses_limit
                  - fallback_target_department
                  - handover_message
                  - no_agents_for_handover_message
                  - service_unavailable_message
                  - close_chat_message
                  - hide_quickreplies
                  - enable_chat_closed_by_visitor_event
                  - chat_closed_by_visitor_event
                  - enable_welcome_message
                  - welcome_message
                  - welcome_intent_on_start
                  - enable_customer_timeout
                  - customer_timeout_time
                  - customer_timeout_warning_time
                  - customer_timeout_warning_message
                  - session_maintenance_interval
                  - session_maintenance_event_name
                  - success
                x-examples:
                  example-1:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
                    success: true
              examples:
                Get Agent Success:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
                    success: true
            application/xml:
              schema:
                description: ''
                type: object
                properties:
                  project_id:
                    type: string
                    minLength: 1
                  client_email:
                    type: string
                  agent_id:
                    type: string
                  agent_region:
                    type: string
                  agent_default_language:
                    type: string
                    minLength: 1
                  environment_id:
                    type: string
                  private_key:
                    type: string
                  agent_version:
                    type: string
                  fallback_responses_limit:
                    type: number
                  fallback_target_department:
                    type: string
                    minLength: 1
                  handover_message:
                    type: string
                    minLength: 1
                  no_agents_for_handover_message:
                    type: string
                  service_unavailable_message:
                    type: string
                    minLength: 1
                  close_chat_message:
                    type: string
                    minLength: 1
                  hide_quickreplies:
                    type: boolean
                  enable_chat_closed_by_visitor_event:
                    type: boolean
                  chat_closed_by_visitor_event:
                    type: string
                    minLength: 1
                  enable_welcome_message:
                    type: boolean
                  welcome_message:
                    type: string
                    minLength: 1
                  welcome_intent_on_start:
                    type: boolean
                  enable_customer_timeout:
                    type: boolean
                  customer_timeout_time:
                    type: number
                  customer_timeout_warning_time:
                    type: number
                  customer_timeout_warning_message:
                    type: string
                    minLength: 1
                  session_maintenance_interval:
                    type: string
                    minLength: 1
                  session_maintenance_event_name:
                    type: string
                    minLength: 1
                  success:
                    type: boolean
                required:
                  - project_id
                  - client_email
                  - agent_id
                  - agent_region
                  - agent_default_language
                  - environment_id
                  - private_key
                  - agent_version
                  - fallback_responses_limit
                  - fallback_target_department
                  - handover_message
                  - no_agents_for_handover_message
                  - service_unavailable_message
                  - close_chat_message
                  - hide_quickreplies
                  - enable_chat_closed_by_visitor_event
                  - chat_closed_by_visitor_event
                  - enable_welcome_message
                  - welcome_message
                  - welcome_intent_on_start
                  - enable_customer_timeout
                  - customer_timeout_time
                  - customer_timeout_warning_time
                  - customer_timeout_warning_message
                  - session_maintenance_interval
                  - session_maintenance_event_name
                  - success
                x-examples:
                  example-1:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
                    success: true
              examples:
                Get Agent Success:
                  value: |-
                    {
                        "project_id": "2",
                        "client_email": "",
                        "agent_id": "",
                        "agent_region": "",
                        "agent_default_language": "EN",
                        "environment_id": "",
                        "private_key": "",
                        "agent_version": "",
                        "fallback_responses_limit": 3,
                        "fallback_target_department": "Viasat Customer Support",
                        "handover_message": "Connecting you with a live agent",
                        "no_agents_for_handover_message": "",
                        "service_unavailable_message": "There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.",
                        "close_chat_message": "Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.",
                        "hide_quickreplies": true,
                        "enable_chat_closed_by_visitor_event": true,
                        "chat_closed_by_visitor_event": "end_live_chat",
                        "enable_welcome_message": true,
                        "welcome_message": "Hi there! I am a virtual assistant, designed to answer questions about your service.",
                        "welcome_intent_on_start": true,
                        "enable_customer_timeout": false,
                        "customer_timeout_time": 240,
                        "customer_timeout_warning_time": 180,
                        "customer_timeout_warning_message": "Are you still there? Please send a message within %t or this chat will time out.",
                        "session_maintenance_interval": "5 minutes",
                        "session_maintenance_event_name": "session_maintenance",
                        "success": true
                    }
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found with the name: {appName}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'No Agent found with the name: {agent}'
      operationId: get-appname-name-settings-settingId-agentName
      description: 'Returns, adds, updates and deletes agents using an agent-name in the setting with the specified setting-id in App with the specified name.'
    post:
      summary: addAgentConfig
      tags:
        - app
        - setting
        - multiagent
        - name
        - app name
        - multiagent config
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                required:
                  - success
                x-examples:
                  example-1:
                    success: true
              examples:
                Post Agent Success:
                  value:
                    success: true
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: "agentsd"'
              examples:
                No value:
                  value:
                    success: false
                    error: No value on request body
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: "agentsd"'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found with the name: {agentName}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {agentId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'No Agent found with the name: {agentName}'
      operationId: post-appname-name-settings-settingId-agentName
      requestBody:
        content:
          application/json:
            schema:
              description: ''
              type: object
              properties:
                value:
                  type: object
                  properties:
                    project_id:
                      type: string
                      minLength: 1
                    client_email:
                      type: string
                    agent_id:
                      type: string
                    agent_region:
                      type: string
                    agent_default_language:
                      type: string
                      minLength: 1
                    environment_id:
                      type: string
                    private_key:
                      type: string
                    agent_version:
                      type: string
                    fallback_responses_limit:
                      type: number
                    fallback_target_department:
                      type: string
                      minLength: 1
                    handover_message:
                      type: string
                      minLength: 1
                    no_agents_for_handover_message:
                      type: string
                    service_unavailable_message:
                      type: string
                      minLength: 1
                    close_chat_message:
                      type: string
                      minLength: 1
                    hide_quickreplies:
                      type: boolean
                    enable_chat_closed_by_visitor_event:
                      type: boolean
                    chat_closed_by_visitor_event:
                      type: string
                      minLength: 1
                    enable_welcome_message:
                      type: boolean
                    welcome_message:
                      type: string
                      minLength: 1
                    welcome_intent_on_start:
                      type: boolean
                    enable_customer_timeout:
                      type: boolean
                    customer_timeout_time:
                      type: number
                    customer_timeout_warning_time:
                      type: number
                    customer_timeout_warning_message:
                      type: string
                      minLength: 1
                    session_maintenance_interval:
                      type: string
                      minLength: 1
                    session_maintenance_event_name:
                      type: string
                      minLength: 1
                  required:
                    - project_id
                    - client_email
                    - agent_id
                    - agent_region
                    - agent_default_language
                    - environment_id
                    - private_key
                    - agent_version
                    - fallback_responses_limit
                    - fallback_target_department
                    - handover_message
                    - no_agents_for_handover_message
                    - service_unavailable_message
                    - close_chat_message
                    - hide_quickreplies
                    - enable_chat_closed_by_visitor_event
                    - chat_closed_by_visitor_event
                    - enable_welcome_message
                    - welcome_message
                    - welcome_intent_on_start
                    - enable_customer_timeout
                    - customer_timeout_time
                    - customer_timeout_warning_time
                    - customer_timeout_warning_message
                    - session_maintenance_interval
                    - session_maintenance_event_name
              required:
                - value
              x-examples:
                example-1:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
            examples:
              Agent Example:
                value:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
      parameters:
        - schema:
            type: string
          in: query
    put:
      summary: updateAgentConfig
      tags:
        - app
        - setting
        - multiagent
        - name
        - app name
        - multiagent config
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                required:
                  - success
                x-examples:
                  example-1:
                    success: true
              examples:
                Update Agent Success:
                  value:
                    success: true
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: "agentsd"'
              examples:
                No Value:
                  value:
                    success: false
                    error: No value on request body
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: "agentsd"'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found with the name: {appName}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'No agent found with the name: {agent}'
      operationId: put-appname-name-settings-settingId-agentName
      requestBody:
        content:
          application/json:
            schema:
              description: ''
              type: object
              properties:
                value:
                  type: object
                  properties:
                    project_id:
                      type: string
                      minLength: 1
                    client_email:
                      type: string
                    agent_id:
                      type: string
                    agent_region:
                      type: string
                    agent_default_language:
                      type: string
                      minLength: 1
                    environment_id:
                      type: string
                    private_key:
                      type: string
                    agent_version:
                      type: string
                    fallback_responses_limit:
                      type: number
                    fallback_target_department:
                      type: string
                      minLength: 1
                    handover_message:
                      type: string
                      minLength: 1
                    no_agents_for_handover_message:
                      type: string
                    service_unavailable_message:
                      type: string
                      minLength: 1
                    close_chat_message:
                      type: string
                      minLength: 1
                    hide_quickreplies:
                      type: boolean
                    enable_chat_closed_by_visitor_event:
                      type: boolean
                    chat_closed_by_visitor_event:
                      type: string
                      minLength: 1
                    enable_welcome_message:
                      type: boolean
                    welcome_message:
                      type: string
                      minLength: 1
                    welcome_intent_on_start:
                      type: boolean
                    enable_customer_timeout:
                      type: boolean
                    customer_timeout_time:
                      type: number
                    customer_timeout_warning_time:
                      type: number
                    customer_timeout_warning_message:
                      type: string
                      minLength: 1
                    session_maintenance_interval:
                      type: string
                      minLength: 1
                    session_maintenance_event_name:
                      type: string
                      minLength: 1
                  required:
                    - project_id
                    - client_email
                    - agent_id
                    - agent_region
                    - agent_default_language
                    - environment_id
                    - private_key
                    - agent_version
                    - fallback_responses_limit
                    - fallback_target_department
                    - handover_message
                    - no_agents_for_handover_message
                    - service_unavailable_message
                    - close_chat_message
                    - hide_quickreplies
                    - enable_chat_closed_by_visitor_event
                    - chat_closed_by_visitor_event
                    - enable_welcome_message
                    - welcome_message
                    - welcome_intent_on_start
                    - enable_customer_timeout
                    - customer_timeout_time
                    - customer_timeout_warning_time
                    - customer_timeout_warning_message
                    - session_maintenance_interval
                    - session_maintenance_event_name
              required:
                - value
              x-examples:
                example-1:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
            examples:
              Agent Example:
                value:
                  value:
                    project_id: '2'
                    client_email: ''
                    agent_id: ''
                    agent_region: ''
                    agent_default_language: EN
                    environment_id: ''
                    private_key: ''
                    agent_version: ''
                    fallback_responses_limit: 3
                    fallback_target_department: Viasat Customer Support
                    handover_message: Connecting you with a live agent
                    no_agents_for_handover_message: ''
                    service_unavailable_message: There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.
                    close_chat_message: Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.
                    hide_quickreplies: true
                    enable_chat_closed_by_visitor_event: true
                    chat_closed_by_visitor_event: end_live_chat
                    enable_welcome_message: true
                    welcome_message: 'Hi there! I am a virtual assistant, designed to answer questions about your service.'
                    welcome_intent_on_start: true
                    enable_customer_timeout: false
                    customer_timeout_time: 240
                    customer_timeout_warning_time: 180
                    customer_timeout_warning_message: Are you still there? Please send a message within %t or this chat will time out.
                    session_maintenance_interval: 5 minutes
                    session_maintenance_event_name: session_maintenance
    delete:
      summary: deleteAgentConfig
      tags:
        - app
        - setting
        - multiagent
        - name
        - app name
        - multiagent config
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                required:
                  - success
                x-examples:
                  example-1:
                    success: true
              examples:
                Delete Agent Success:
                  value:
                    success: true
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                    minLength: 1
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: 'No Setting found on the App by the id of: "agentsd"'
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found with the name: {appName}'
                No Setting Found:
                  value:
                    success: false
                    error: 'No Setting found on the App by the id of: {settingId}'
                No Agent Found:
                  value:
                    success: false
                    error: 'No Agent found with the name: {agent}'
      operationId: delete-appname-name-settings-settingId-agentName
  '/app-name/{name}':
    parameters:
      - schema:
          type: string
        name: name
        in: path
        description: Name of the App.
        required: true
    get:
      summary: getAppIdByName
      tags:
        - app
        - app id
        - app name
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  settingId:
                    type: string
                  success:
                    type: boolean
                required:
                  - settingId
                  - success
                x-examples:
                  example-1:
                    settingId: ''
                    success: true
              examples:
                Get App Id Success:
                  value:
                    settingId: 21b7d3ba-031b-41d9-8ff2-fbbfa081ae90
                    success: true
            text/plain:
              schema:
                type: object
                properties:
                  '':
                    type: string
              examples:
                example-1:
                  value: ''
            multipart/form-data:
              schema:
                type: object
                properties: {}
            application/xml:
              schema:
                type: object
                properties: {}
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                description: ''
                type: object
                properties:
                  success:
                    type: boolean
                  error:
                    type: string
                required:
                  - success
                  - error
                x-examples:
                  example-1:
                    success: false
                    error: ''
              examples:
                No App Found:
                  value:
                    success: false
                    error: 'No App found with name: {appName}'
      operationId: get-appname-name
      parameters: []
      description: Returns the ID of an App using the App name.
components:
  schemas:
    User:
      title: User
      type: object
      description: ''
      examples:
        - id: 142
          firstName: Alice
          lastName: Smith
          email: alice.smith@gmail.com
          dateOfBirth: '1997-10-31'
          emailVerified: true
          signUpDate: '2019-08-24'
      properties:
        id:
          type: integer
          description: Unique identifier for the given user.
        firstName:
          type: string
        lastName:
          type: string
        email:
          type: string
          format: email
        dateOfBirth:
          type: string
          format: date
          example: '1997-10-31'
        emailVerified:
          type: boolean
          description: Set to true if the user's email has been verified.
        createDate:
          type: string
          format: date
          description: The date that the user was created.
      required:
        - id
        - firstName
        - lastName
        - email
        - emailVerified
  securitySchemes:
    API Key - 1:
      type: apiKey
      in: header
      name: X-User-Id
    API Key - 2:
      name: X-Auth-Token
      type: apiKey
      in: header
security:
  - X-User-Id: []
  - API Key - 2: []
```
