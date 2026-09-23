# High level

### Szemantika:
**A -> B** esetén **B** domain használja az **A** domain adatait.

```mermaid
flowchart TB

    AUTH["Auth / Workspace"]
    GITHUB["GitHub Integration"]
    EXEC["Execution / Workers"]
    KNOWLEDGE["Environment Knowledge"]
    AUTO["Autonomous Testing"]
    ANALYTICS["Analytics / Assistant"]

    AUTH --> GITHUB
    GITHUB --> EXEC

    KNOWLEDGE <-->|"knowledge feedback loop"| EXEC

    EXEC --> AUTO
    AUTO --> ANALYTICS
    EXEC --> ANALYTICS
    KNOWLEDGE --> ANALYTICS
```

- **Auth/Workspace -> GitHub Integration:** GitHub integrációkhoz mindig van workspace kontextus.
- **GitHub Integration -> Execution/Workers:** GitHub integrációs webhookok agent futásokat indíthatnak, de nem feltétlenül tartozik minden agent futáshoz webhook (általános testing).
- **Environment knowledge -> Execution/Workers:** Az agent futások használják a környezetre vontakozó tudást.
- **Execution/Workers -> Autonomous Testing:** A tesztelés használja az agent és worker infrastruktúrát.
- **-> Analytics/Assistant:** A metrikák/dashboardok és az assistant a meglévő infókra támaszkodva nyújtanak átfogó szolgáltatást.


# ER
```mermaid
erDiagram

    %% =========================
    %% AUTH / WORKSPACE
    %% =========================

    USER ||--o{ SESSION : has
    USER ||--o{ WORKSPACE_MEMBER : joins
    WORKSPACE ||--o{ WORKSPACE_MEMBER : contains
    WORKSPACE ||--o{ ENVIRONMENT : contains


    %% =========================
    %% GITHUB INTEGRATION
    %% =========================

    WORKSPACE ||--o{ GITHUB_INSTALLATION : has
    GITHUB_INSTALLATION ||--o{ REPOSITORY : provides

    REPOSITORY ||--o{ ISSUE : contains
    REPOSITORY ||--o{ PULL_REQUEST : contains

    ISSUE ||--o{ ISSUE_PULL_REQUEST : linked
    PULL_REQUEST ||--o{ ISSUE_PULL_REQUEST : linked

    PULL_REQUEST ||--o{ PR_CONTEXT : has

    REPOSITORY ||--o{ WEBHOOK_DELIVERY : receives


    %% =========================
    %% EXECUTION
    %% =========================

    ENVIRONMENT ||--o{ TASK : targets

    TASK ||--o{ RUN : attempts

    RUN ||--o{ EXECUTION_SESSION : contains
    RUN ||--o{ RUN_EVENT : produces
    RUN ||--o{ EVIDENCE : produces
    RUN ||--o| RUN_RESULT : produces

    PR_CONTEXT ||--o{ RUN : informs


    %% =========================
    %% VERDICTS
    %% =========================

    RUN_RESULT ||--o{ VERDICT_RUN_RESULT : contributes
    VERDICT ||--|{ VERDICT_RUN_RESULT : uses


    %% =========================
    %% GITHUB TASK SOURCES
    %% =========================

    ISSUE ||--o{ TASK : triggers
    PULL_REQUEST ||--o{ TASK : triggers


    %% =========================
    %% ENVIRONMENT KNOWLEDGE
    %% =========================

    ENVIRONMENT ||--o{ KNOWLEDGE_ITEM : knows
    ENVIRONMENT ||--o{ KNOWLEDGE_PATCH : receives

    KNOWLEDGE_ITEM ||--o{ KNOWLEDGE_PATCH : patched_by

    KNOWLEDGE_ITEM ||--o{ KNOWLEDGE_VERIFICATION : verified_by
    KNOWLEDGE_PATCH ||--o{ KNOWLEDGE_VERIFICATION : verified_by

    RUN ||--o{ KNOWLEDGE_PATCH : discovers
    RUN ||--o{ KNOWLEDGE_VERIFICATION : verifies


    %% =========================
    %% AUTONOMOUS TESTING
    %% =========================

    ENVIRONMENT ||--o{ TEST_SCHEDULE : schedules
    TEST_SCHEDULE ||--o{ AUTONOMOUS_TEST_RUN : triggers

    AUTONOMOUS_TEST_RUN ||--o{ SUBAGENT_TASK : delegates
    SUBAGENT_TASK ||--|| TASK : executes_as

    AUTONOMOUS_TEST_RUN ||--o{ FINDING : discovers
    RUN ||--o{ FINDING : reports

    FINDING ||--o{ FINDING_EVIDENCE : supported_by
    EVIDENCE ||--o{ FINDING_EVIDENCE : supports

    FINDING o|--o| ISSUE : promoted_to


    %% =========================
    %% ANALYTICS
    %% =========================

    ENVIRONMENT ||--o{ METRIC_SNAPSHOT : aggregates

    METRIC_SNAPSHOT ||--o{ AI_INSIGHT : analyzed_as
    AI_INSIGHT o|--o| FINDING : may_create


    %% =========================
    %% ASSISTANT
    %% =========================

    USER ||--o{ ASSISTANT_CONVERSATION : starts
    WORKSPACE ||--o{ ASSISTANT_CONVERSATION : scopes

    ASSISTANT_CONVERSATION ||--o{ ASSISTANT_MESSAGE : contains
    ASSISTANT_MESSAGE ||--o{ ASSISTANT_TOOL_CALL : invokes
```

## Listás verzió

### Auth / Workspace
- User — felhasználó
- Session — reziliens szerveroldali auth session (by default cachelve lesz redis-be a session, ez csak replika ami követi a redis állapotot, illetve így visszatekinthető)
- Workspace — tenant / legfelső szervezési egység
- WorkspaceMember — user-workspace tagság és jogosultság
- Environment — konkrét tesztelendő környezet

### GitHub
- GitHubInstallation — workspace GitHub App installationje
- Repository — bekötött repository
- Issue — GitHub issue lokális reprezentációja
- PullRequest — GitHub PR lokális reprezentációja
- IssuePullRequest — issue–PR N:M kapcsolat
- PRContext — egy PR-ről agent által összeállított, visszakövethető kontextus
- WebhookDelivery — webhook deduplikáció és feldolgozási history

### Execution
- Task — elvégzendő feladat
- Run — egy Task végrehajtási kísérlete
- ExecutionSession — browser/agent/subagent stb. session polimorf reprezentációja
- RunEvent — perzisztált execution event stream
- Evidence — screenshot, video, trace, console/network evidence stb
- RunResult — egy sikeresen értelmezhető Run strukturált eredménye
- Verdict — egy vagy több RunResult alapján létrejövő végső következtetés
- VerdictRunResult — megmondja, mely eredmények támasztanak alá egy verdictet

### Knowledge
- KnowledgeItem — elfogadott environment tudás
- KnowledgePatch — candidate módosítás a tudásbázishoz
- KnowledgeVerification — knowledge/patch ellenőrzésének eredménye

### Autonomous testing
- TestSchedule — időzített általános teszt konfigurációja
- AutonomousTestRun — egy teljes orchestrált tesztelési kör
- SubagentTask — orchestrator által kiosztott részfeladat
- Finding — agent által talált potenciális probléma
- FindingEvidence — Finding <-> Evidence junction/assoc

### Analytics / Assistant
- MetricSnapshot — előaggregált periodikus metrikák
- AIInsight — metrikákból készített AI magyarázat/észrevétel
- AssistantConversation — Assistant beszélgetés
- AssistantMessage — beszélgetés egy üzenete
- AssistantToolCall — restrictált Assistant tool call auditja

# DB schema (Postgres)
Ez már a konkrét adatbázis tervet mutatja be minimalistán.

```mermaid
erDiagram

    %% =========================
    %% AUTH / WORKSPACE
    %% =========================

    USER {
        uuid id PK
        string github_id
        string username
        string email
        timestamptz created_at
        timestamptz updated_at
    }

    SESSION {
        uuid id PK
        uuid user_id FK
        string token_hash
        timestamptz expires_at
        timestamptz created_at
        timestamptz revoked_at
    }

    WORKSPACE {
        uuid id PK
        string name
        timestamptz created_at
        timestamptz updated_at
    }

    WORKSPACE_MEMBER {
        uuid id PK
        uuid workspace_id FK
        uuid user_id FK
        string role
        timestamptz created_at
    }

    ENVIRONMENT {
        uuid id PK
        uuid workspace_id FK
        string name
        string base_url
        jsonb configuration
        timestamptz created_at
        timestamptz updated_at
    }

    USER ||--o{ SESSION : "1:N"
    USER ||--o{ WORKSPACE_MEMBER : "1:N"
    WORKSPACE ||--o{ WORKSPACE_MEMBER : "1:N"
    WORKSPACE ||--o{ ENVIRONMENT : "1:N"


    %% =========================
    %% GITHUB
    %% =========================

    GITHUB_INSTALLATION {
        uuid id PK
        uuid workspace_id FK
        bigint installation_id
        string account_name
        timestamptz created_at
    }

    REPOSITORY {
        uuid id PK
        uuid github_installation_id FK
        bigint github_id
        string owner
        string name
        string default_branch
        timestamptz created_at
        timestamptz updated_at
    }

    ISSUE {
        uuid id PK
        uuid repository_id FK
        bigint github_id
        int number
        string title
        string state
        text body
        timestamptz created_at
        timestamptz updated_at
    }

    PULL_REQUEST {
        uuid id PK
        uuid repository_id FK
        bigint github_id
        int number
        string title
        string state
        text body
        string head_sha
        string base_sha
        timestamptz created_at
        timestamptz updated_at
    }

    ISSUE_PULL_REQUEST {
        uuid issue_id PK, FK
        uuid pull_request_id PK, FK
    }

    PR_CONTEXT {
        uuid id PK
        uuid pull_request_id FK
        int version
        jsonb context
        string model
        string prompt_version
        timestamptz created_at
    }

    WEBHOOK_DELIVERY {
        uuid id PK
        uuid repository_id FK
        string delivery_id
        string event_type
        string status
        jsonb payload
        timestamptz received_at
        timestamptz processed_at
    }

    WORKSPACE ||--o{ GITHUB_INSTALLATION : "1:N"
    GITHUB_INSTALLATION ||--o{ REPOSITORY : "1:N"
    REPOSITORY ||--o{ ISSUE : "1:N"
    REPOSITORY ||--o{ PULL_REQUEST : "1:N"
    ISSUE ||--o{ ISSUE_PULL_REQUEST : "1:N"
    PULL_REQUEST ||--o{ ISSUE_PULL_REQUEST : "1:N"
    PULL_REQUEST ||--o{ PR_CONTEXT : "1:N"
    REPOSITORY ||--o{ WEBHOOK_DELIVERY : "1:N"


    %% =========================
    %% EXECUTION
    %% =========================

    TASK {
        uuid id PK
        uuid environment_id FK
        uuid issue_id FK
        uuid pull_request_id FK
        string type
        string status
        int priority
        int max_attempts
        jsonb input
        timestamptz created_at
        timestamptz started_at
        timestamptz completed_at
    }

    RUN {
        uuid id PK
        uuid task_id FK
        uuid pr_context_id FK
        string status
        string failure_type
        text failure_message
        int attempt
        timestamptz started_at
        timestamptz completed_at
    }

    EXECUTION_SESSION {
        uuid id PK
        uuid run_id FK
        string type
        string role
        string status
        jsonb configuration
        jsonb metadata
        timestamptz started_at
        timestamptz ended_at
    }

    RUN_EVENT {
        uuid id PK
        uuid run_id FK
        uuid execution_session_id FK
        string type
        jsonb payload
        timestamptz created_at
    }

    EVIDENCE {
        uuid id PK
        uuid run_id FK
        string type
        string storage_key
        string mime_type
        jsonb metadata
        timestamptz created_at
    }

    RUN_RESULT {
        uuid id PK
        uuid run_id FK
        string type
        string status
        float confidence
        jsonb result
        timestamptz created_at
    }

    ENVIRONMENT ||--o{ TASK : "1:N"
    ISSUE ||--o{ TASK : "1:N"
    PULL_REQUEST ||--o{ TASK : "1:N"
    TASK ||--o{ RUN : "1:N"
    PR_CONTEXT ||--o{ RUN : "1:N"
    RUN ||--o{ EXECUTION_SESSION : "1:N"
    RUN ||--o{ RUN_EVENT : "1:N"
    EXECUTION_SESSION ||--o{ RUN_EVENT : "1:N"
    RUN ||--o{ EVIDENCE : "1:N"
    RUN ||--o| RUN_RESULT : "1:1"


    %% =========================
    %% VERDICT
    %% =========================

    VERDICT {
        uuid id PK
        string type
        string value
        float confidence
        text summary
        jsonb details
        timestamptz created_at
    }

    VERDICT_RUN_RESULT {
        uuid verdict_id PK, FK
        uuid run_result_id PK, FK
    }

    VERDICT ||--o{ VERDICT_RUN_RESULT : "1:N"
    RUN_RESULT ||--o{ VERDICT_RUN_RESULT : "1:N"


    %% =========================
    %% ENVIRONMENT KNOWLEDGE
    %% =========================

    KNOWLEDGE_ITEM {
        uuid id PK
        uuid environment_id FK
        string type
        string scope
        text content
        float confidence
        jsonb provenance
        timestamptz last_verified_at
        timestamptz created_at
        timestamptz updated_at
    }

    KNOWLEDGE_PATCH {
        uuid id PK
        uuid environment_id FK
        uuid knowledge_item_id FK
        uuid source_run_id FK
        string type
        string status
        string scope
        jsonb patch
        jsonb provenance
        float confidence
        timestamptz created_at
        timestamptz resolved_at
    }

    KNOWLEDGE_VERIFICATION {
        uuid id PK
        uuid knowledge_item_id FK
        uuid knowledge_patch_id FK
        uuid run_id FK
        string result
        float confidence
        text reasoning
        timestamptz created_at
    }

    ENVIRONMENT ||--o{ KNOWLEDGE_ITEM : "1:N"
    ENVIRONMENT ||--o{ KNOWLEDGE_PATCH : "1:N"
    KNOWLEDGE_ITEM ||--o{ KNOWLEDGE_PATCH : "1:N"
    KNOWLEDGE_ITEM ||--o{ KNOWLEDGE_VERIFICATION : "1:N"
    KNOWLEDGE_PATCH ||--o{ KNOWLEDGE_VERIFICATION : "1:N"
    RUN ||--o{ KNOWLEDGE_VERIFICATION : "1:N"


    %% =========================
    %% AUTONOMOUS TESTING
    %% =========================

    TEST_SCHEDULE {
        uuid id PK
        uuid environment_id FK
        string name
        string cron_expression
        boolean enabled
        jsonb configuration
        timestamptz created_at
        timestamptz updated_at
    }

    AUTONOMOUS_TEST_RUN {
        uuid id PK
        uuid test_schedule_id FK
        string status
        jsonb plan
        timestamptz started_at
        timestamptz completed_at
    }

    SUBAGENT_TASK {
        uuid id PK
        uuid autonomous_test_run_id FK
        uuid task_id FK
        string role
        text objective
        jsonb context
        timestamptz created_at
    }

    FINDING {
        uuid id PK
        uuid autonomous_test_run_id FK
        uuid run_id FK
        uuid issue_id FK
        string type
        string status
        string severity
        string title
        text description
        float confidence
        timestamptz created_at
    }

    FINDING_EVIDENCE {
        uuid finding_id PK, FK
        uuid evidence_id PK, FK
    }

    ENVIRONMENT ||--o{ TEST_SCHEDULE : "1:N"
    TEST_SCHEDULE ||--o{ AUTONOMOUS_TEST_RUN : "1:N"
    AUTONOMOUS_TEST_RUN ||--o{ SUBAGENT_TASK : "1:N"
    TASK ||--o| SUBAGENT_TASK : "1:1"
    AUTONOMOUS_TEST_RUN ||--o{ FINDING : "1:N"
    RUN ||--o{ FINDING : "1:N"
    FINDING ||--o{ FINDING_EVIDENCE : "1:N"
    EVIDENCE ||--o{ FINDING_EVIDENCE : "1:N"


    %% =========================
    %% ANALYTICS / ASSISTANT
    %% =========================

    METRIC_SNAPSHOT {
        uuid id PK
        uuid environment_id FK
        date period
        string metric
        float value
        jsonb dimensions
        timestamptz created_at
    }

    AI_INSIGHT {
        uuid id PK
        uuid metric_snapshot_id FK
        uuid finding_id FK
        string type
        string title
        text content
        float confidence
        timestamptz created_at
    }

    ASSISTANT_CONVERSATION {
        uuid id PK
        uuid user_id FK
        uuid workspace_id FK
        string title
        timestamptz created_at
        timestamptz updated_at
    }

    ASSISTANT_MESSAGE {
        uuid id PK
        uuid conversation_id FK
        string role
        text content
        timestamptz created_at
    }

    ASSISTANT_TOOL_CALL {
        uuid id PK
        uuid message_id FK
        string tool
        jsonb arguments
        jsonb result
        string status
        timestamptz created_at
    }

    ENVIRONMENT ||--o{ METRIC_SNAPSHOT : "1:N"
    METRIC_SNAPSHOT ||--o{ AI_INSIGHT : "1:N"
    FINDING ||--o{ AI_INSIGHT : "1:N"

    USER ||--o{ ASSISTANT_CONVERSATION : "1:N"
    WORKSPACE ||--o{ ASSISTANT_CONVERSATION : "1:N"
    ASSISTANT_CONVERSATION ||--o{ ASSISTANT_MESSAGE : "1:N"
    ASSISTANT_MESSAGE ||--o{ ASSISTANT_TOOL_CALL : "1:N"
```