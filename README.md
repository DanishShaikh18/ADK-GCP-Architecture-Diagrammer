# ADK-GCP-Architecture-Diagrammer

ADK-GCP-Architecture-Diagrammer/
├── Plan.md                      # the plan we already wrote
├── README.md                    # short intro for anyone visiting the repo
│
├── agent/                       # everything ADK — deploys to Agent Engine
│   ├── graph.py                 # the WorkflowAgent: 3 nodes + conditional edge
│   ├── architect_agent.py       # Architect Agent logic
│   ├── codegen_agent.py         # Code-Gen Agent logic
│   ├── prompts.py               # system prompts for both agents, kept separate so they're easy to tune
│   └── requirements.txt
│
├── render_tool/                 # the one thing that deploys to Cloud Run, not Agent Engine
│   ├── render_server.py         # takes Mermaid text, runs headless Chrome, returns PNG
│   ├── Dockerfile
│   └── requirements.txt
│
├── knowledge_base/
│   └── gcp_services.txt         # the small grounding file for Vertex AI Search
│
├── frontend/
│   ├── index.html               # the one page: text box + button + image
│   └── app.js                   # calls the agent endpoint, shows the result
│
├── deploy/
│   ├── deploy_agent.sh          # one command: adk deploy agent_engine
│   └── deploy_render_tool.sh    # one command: gcloud run deploy
│
└── cloudbuild.yaml              # tells Cloud Build what to do on every GitHub push