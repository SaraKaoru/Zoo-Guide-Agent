An AI-powered zoo tour guide built with Google Agent Development Kit (ADK), Gemini, and a remote Model Context Protocol (MCP) server. The agent answers visitors' questions by combining information about animals in a fictional zoo with general animal knowledge from Wikipedia.

This project was built as part of the Google Cloud Skills Boost lab Build an AI Agent and Configure an MCP Server on Cloud Run (GSP1350).
Overview
The application uses a multi-agent workflow to separate research from response generation:
1. A Greeter Agent welcomes the visitor and saves their question to the conversation state.
2. A Comprehensive Researcher Agent decides whether to use the zoo's remote MCP tools, Wikipedia, or both.
3. A Response Formatter Agent turns the research results into a friendly, readable answer.
The agent connects to a pre-deployed, secured Zoo MCP server. It obtains a Google Cloud ID token and sends it as a Bearer token when calling the remote MCP endpoint.

The ADK application is deployed to Google Cloud Run, where it can be accessed through the ADK Developer UI.
Architecture
Visitor
  |
  v
ADK Developer UI
  |
  v
Cloud Run: Zoo Tour Guide Agent
  |
  v
Greeter Agent
  |  saves the visitor's question to session state
  v
Sequential Workflow
  |
  +--> Comprehensive Researcher Agent
  |       |
  |       +--> Remote Zoo MCP Server
  |       |      (animal names, ages, and locations)
  |       |
  |       +--> Wikipedia
  |              (general facts, lifespan, diet, habitat)
  |
  v
Response Formatter Agent
  |
  v
Conversational answer
Separation of concerns: the ADK agent handles reasoning and response generation, while the remote MCP server exposes the zoo-specific tools. The agent accesses the protected MCP service through an authenticated API connection.
Features
- Conversational entry point: greets visitors and captures their questions.
- Zoo-specific information: queries the remote MCP server for animal details such as names, ages, and locations.
- General knowledge retrieval: uses Wikipedia for information such as animal lifespan, diet, and habitat.
- Tool selection: the researcher agent chooses the relevant source, and can use both sources for questions that need zoo records and general knowledge.
- Sequential multi-agent workflow: research is completed before the response formatter prepares the final answer.
- Authenticated service-to-service communication: uses a Google Cloud ID token in the MCP request's Authorization header.
- Serverless deployment: runs on Cloud Run without managing VM infrastructure.
Technology Stack
Component	Technology
Agent framework	Google Agent Development Kit (google-adk)
LLM	Gemini (configured through the MODEL environment variable)
Agent workflow	ADK Agent and SequentialAgent
Zoo data and tools	Remote MCP server
MCP transport	Streamable HTTP
MCP authentication	Google Cloud ID token
External knowledge	Wikipedia via LangChain Community
Application logging	Google Cloud Logging
Deployment	Google Cloud Run
Container image build and storage	Cloud Build and Artifact Registry


Project Structure
zoo_guide_agent/
├── __init__.py       # Exposes the agent package
├── agent.py          # Tools, specialist agents, and workflow definition
├── requirements.txt  # Python dependencies
└── .env              # Runtime configuration (not committed)
Agent Workflow
1. Greeter Agent (root_agent)
The entry point for each conversation. It introduces the zoo tour guide, asks what the visitor would like to know, and calls add_prompt_to_state to save the visitor's prompt in the shared tool state.
2. Comprehensive Researcher Agent
The researcher receives the saved prompt and has access to two information sources:
- Zoo MCP tools: for facts about animals at this zoo, including names, ages, and locations.
- Wikipedia: for general animal knowledge, including lifespan, diet, and habitat.
It selects the appropriate tool or tools based on the question and stores its findings under research_data.
3. Response Formatter Agent
The formatter reads research_data and produces the final response. It prioritizes specific zoo information, adds relevant general facts, and presents the result in a friendly, conversational style.
Workflow orchestration
A SequentialAgent named tour_guide_workflow runs the researcher first and the formatter second. This makes the processing order explicit and allows the agents to exchange information through the shared state.
Configuration
The application reads its runtime configuration from environment variables:
Variable	Purpose
MODEL	Gemini model used by the agents
MCP_SERVER_URL	URL of the remote Zoo MCP server's /mcp/ endpoint
SERVICE_ACCOUNT	Cloud Run service account identity used in the lab
GOOGLE_GENAI_USE_ENTERPRISE	Enables the lab's Google enterprise GenAI configuration
GOOGLE_CLOUD_LOCATION	Google Cloud location for model access; configured as global in the lab


Example .env file:
MODEL="gemini-3.8-flash"
SERVICE_ACCOUNT="YOUR_PROJECT_NUMBER-compute@developer.gserviceaccount.com"
GOOGLE_GENAI_USE_ENTERPRISE=true
GOOGLE_CLOUD_LOCATION=global
MCP_SERVER_URL="https://zoo-mcp-server-YOUR_PROJECT_NUMBER.YOUR_REGION.run.app/mcp/"
Replace the placeholder values with values from your own Google Cloud project and lab environment. The MCP server URL is environment-specific.
Security: Do not commit .env, access tokens, credentials, or private keys to Git. Keep runtime configuration and credentials outside source control.

Dependencies
Dependencies are pinned in requirements.txt:
google-adk==1.28.0
langchain==1.2.14
langchain-community==0.4.1
wikipedia
Install them in the lab environment with:
pip3 install -r requirements.txt --user
Deploy to Google Cloud Run
The original lab uses Cloud Shell and a temporary Google Cloud project. The following is the deployment flow used in the lab; it assumes that the remote Zoo MCP server is already deployed and that the required IAM permissions are configured.
1. Select the Google Cloud project and enable APIs
gcloud config set project YOUR_PROJECT_ID

gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com \
  aiplatform.googleapis.com \
  compute.googleapis.com
2. Set deployment variables
export PROJECT_ID=$(gcloud config get-value project)

export REGION=$(gcloud compute project-info describe \
  --format="value(commonInstanceMetadata.items[google-compute-default-region])")

export PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" \
  --format="value(projectNumber)")

export SERVICE_ACCOUNT="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"
3. Configure the MCP endpoint
Set MCP_SERVER_URL in .env to the Zoo MCP server URL for the current project and region:
MCP_SERVER_URL="https://zoo-mcp-server-YOUR_PROJECT_NUMBER.YOUR_REGION.run.app/mcp/"
The service account used by the agent must have permission to invoke the remote MCP Cloud Run service (roles/run.invoker).

The agent also needs the Vertex AI User role (roles/aiplatform.user) to call the model through the lab's Google Cloud configuration.
4. Deploy the ADK agent
Run the deployment command from the directory containing the agent package:
adk deploy cloud_run \
  --project="$PROJECT_ID" \
  --region="$REGION" \
  --service_name=zoo-tour-guide \
  --with_ui \
  .
If prompted during the lab deployment, follow the prompts to continue and configure invocation access as instructed by the lab.
5. Update the Cloud Run service configuration
gcloud run services update zoo-tour-guide \
  --region="$REGION" \
  --no-invoker-iam-check \
  --update-labels=dev-tutorial=codelab-adk \
  --set-env-vars="MODEL=$MODEL,MCP_SERVER_URL=$MCP_SERVER_URL,GOOGLE_CLOUD_LOCATION=global"
After deployment, the command outputs a Cloud Run service URL. Open that URL to access the ADK Developer UI.
Access note: The lab configures the service for unauthenticated invocation for testing. Anyone who has the service URL may be able to access it. Do not use this test configuration for sensitive or production workloads without reviewing and tightening the access controls.

Example Questions
Try these prompts in the ADK Developer UI:
Purpose	Example prompt
Zoo-specific lookup	Where are the penguins located?
General knowledge (Wikipedia)	What is the average lifespan of a penguin in the wild?
Combine zoo data and general knowledge	What species are the penguins in our zoo, and what do they typically eat in the wild?
Combine zoo data and general knowledge	Where are the lions and what do they eat in the wild?
Check whether an animal is in the zoo	Do we have polar bears in this zoo?


The exact response depends on the data exposed by the remote MCP server and the information returned by Wikipedia.
Cleanup
The lab recommends deleting the Cloud Run service and the Artifact Registry repository created for the deployment to avoid leaving resources behind:
gcloud run services delete zoo-tour-guide --region="$REGION" --quiet

gcloud artifacts repositories delete cloud-run-source-deploy \
  --location="$REGION" --quiet
Only run cleanup commands against resources you intend to delete in your own project.
What I Learned
- Structuring a Python project for deployment with Google ADK.
- Building a tool-using agent with specialist agents and a sequential workflow.
- Connecting an agent to a remote MCP server over Streamable HTTP.
- Using Google Cloud ID tokens for authenticated service-to-service communication.
- Deploying an ADK application to Cloud Run.
- Configuring the IAM permissions required for Cloud Run invocation and model access.
- Considering access control and cloud-resource cleanup as part of deployment.
References
- Google Cloud Skills Boost: Build an AI Agent and Configure an MCP Server on Cloud Run (GSP1350)
- Google Agent Development Kit documentation
- Google Cloud Run documentation
- Model Context Protocol
- Wikipedia
