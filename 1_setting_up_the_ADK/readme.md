# 1. Installing the ADK

````bash
mkdir adk_watsonx_orchestrate
cd adk_watsonx_orchestrate
python3.12 -m venv .venv
source ./.venv/bin/activate
python3 -m pip install ibm-watsonx-orchestrate (--upgrade)
orchestrate
````
I personally like to add an alias like 
````
alias orc=orchestrate
````


# 2 Collecting your credentials

you will need the following credentials
````
WO_DEVELOPER_EDITION_SOURCE=myibm
WO_ENTITLEMENT_KEY=<YOUR_ENTITLEMENT_KEY>
WATSONX_APIKEY=<YOUR_WATSONX_API_KEY>
WATSONX_SPACE_ID=<YOUR_SPACE_ID>
````
For some reason the orchestrate cli expects these values to be present as enviroment variables (ignoring the --env-file flag?). For mac users this is very easy. They can simply create a .env file and then do "source .env"
Windows users have to do some powershell shenanigans. So if you are on windows simply use the .env_windows_template.ps1 file and follow the instructions

## 2.1 Get your entitlement key

This will enable you to access the container images to run wxo locally. 

Optionally register for a free trial account

go to my https://myibm.ibm.com/dashboard/ and copy that key

## 2.2. Get your watsonx ai credentials
for this demo we will consume our LLMs from wx.ai. You can also host them locally, but for now we will use wxai

Go to wxai https://dataplatform.cloud.ibm.com/wx/home?context=wx

Create a deployment space -> get the API key and the space ID

Now put it all in an .env file

# 3 Install Docker and Rancher

## 3.1 Install Docker Desktop
```bash
brew install --cask docker
```
Open Docker Desktop from Applications and grant necessary permissions.

## 3.2 Install Rancher Desktop
```bash
brew install --cask rancher
```
Open Rancher Desktop from Applications and choose your preferred container runtime (Docker or containerd).

## 3.3 Verify Installation
```bash
docker --version
rancher --version
kubectl version --client
```

**Note**: Rancher Desktop provides both Docker and Kubernetes capabilities and is recommended for this project.
**Note

# 4. Start your local wxo instance

This migth take some time because it is pulling the actual container images

```` bash
# for mac and linuc
source .env
orchestrate server start --env-file .env --with-langfuse
````
````bash
# for windows
.\.env.ps1
orchestrate server start --env-file .env --with-langfuse
````

There is nothing you can do with it at that point. You will need to create an agent first --> off to the next chapter

# 5. (optional) Explore the CLI
- enviroments?
- autocomplete