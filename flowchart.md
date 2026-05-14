flowchart TB
    subgraph Users["👤 Users"]
        MobileUser([Mobile User])
        InternalUser([Internal Team])
    end

    subgraph Frontend["📱 kokun-frontend — Expo / React Native"]
        App[App.tsx + Expo Router]
        Providers[Auth & Context Providers]
    end

    subgraph Backend["⚙️ kokun-backend — FastAPI on Render"]
        API[REST API\n/test-run · /eval-run]
        WS[WebSocket\nChat Endpoint]
        Agent[LangGraph Agent\nGemini LLM]
        PromptConfigs[prompt_configs.py\nSpec Assembly]
    end

    subgraph SupabaseDB["🗄️ Supabase — PostgreSQL + pgvector"]
        AuthDB[(Auth & User Data)]
        DocTable[(documents)]
        SectionTable[(document_sections\n+ 768-dim embeddings)]
    end

    subgraph VSRAG["☁️ kokun-vsrag — GCP Ingestion Pipeline"]
        GCS[GCS Bucket\nPDF Upload]
        CFA[Cloud Function A\nParse · Chunk · Store]
        PubSub[Pub/Sub]
        CFB[Cloud Function B\nEmbed · Index]
        VertexAI[Vertex AI\ntext-embedding-004]
    end

    subgraph PromptLab["🧪 kokun_promptlab — Next.js on Netlify"]
        PLSpec[Spec Library\nSystem · Behavior · Domain · Feature]
        PLConfig[Config Builder]
        PLOutput[Output + Run History]
    end

    subgraph ComponentLab["🎨 kokun-componentlab — Next.js on Netlify"]
        CLCatalog[Component Catalog\ncatalog.ts + registry.tsx]
        CLPrompt[Prompt Input]
        CLPreview[Live JSON Preview\n@json-render/react]
        ClaudeAPI[Claude API\nGenerative UI]
    end

    subgraph PublicReview["📄 kokun-public-review"]
        Docs[Reference Docs\n& Sample Data]
    end

    %% User flows
    MobileUser --> App
    InternalUser --> PLSpec
    InternalUser --> CLPrompt

    %% Frontend → Backend
    App --> Providers
    Providers --> WS
    Providers --> AuthDB

    %% Backend internals
    WS --> Agent
    API --> PromptConfigs
    Agent --> SupabaseDB
    Agent -->|RAG retrieval| SectionTable

    %% VS-RAG pipeline
    GCS -->|Object Finalize event| CFA
    CFA -->|writes| DocTable
    CFA -->|writes chunks| SectionTable
    CFA -->|publishes| PubSub
    PubSub --> CFB
    CFB --> VertexAI
    VertexAI -->|768-dim vectors| CFB
    CFB -->|fills embedding column| SectionTable

    %% Prompt Lab
    PLSpec --> PLConfig
    PLConfig --> PLOutput
    PLConfig -->|/test-run /eval-run| API

    %% Component Lab
    CLPrompt --> CLCatalog
    CLCatalog -->|prompt + catalog| ClaudeAPI
    ClaudeAPI -->|JSON spec| CLPreview
