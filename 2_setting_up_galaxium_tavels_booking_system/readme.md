# 1. Importing OpenAPI specifications as tools

Get OpenAPI spec from here https://github.com/Max-Jesch/galaxium-travels-infrastructure/blob/main/booking_system_rest/sample_openapi.json

Use the ADK (Agent Development Kit aka the watsonx orchestrate CLI) to upload the openapi spec, so it can be used as a tool https://developer.watson-orchestrate.ibm.com/tools/deploy_tool#importing-openapi-tools

You can manually interact with the booking system here https://galaxium-booking-system.1xbq7f8yb8jb.us-south.codeengine.appdomain.cloud/docs

````
orchestrate tools import -k openapi -f openapi.json
````

# 2. Creating an agent with those tools

Create an agent specification https://developer.watson-orchestrate.ibm.com/agents/build_agent

````
 orc agents import -f agent_specification.yaml 
 ````

# 3. Starting the actual server

````
orc chat start
`````

exploring the UI under http://localhost:3000/chat-lite  and chatting around

# 4. exploring using langfuse

http://localhost:3010, username: orchestrate@ibm.com, password: orchestrate

