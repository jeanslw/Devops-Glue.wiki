Welcome to the Devops-Glue wiki!
flowchart LR
    %% 1. 接入层
    subgraph A["1. 接入层：代码与 CI 事件输入"]
        A1[GitHub / GitLab / Gitee / Gitea]
        A2[Jenkins / GitLab CI / Gitea CI]
        A3[Custom_Push]
    end

    %% 2. 统一中台
    subgraph B["2. Devops-Glue：统一中台"]
        B1[Web / API 层]
        B2[Worker 定时任务]
        B3[(Shared DB<br/>ci_* / cd_* / cache)]
        B4[RBAC / 审计日志 / API 管理]
        B5[OIDC / SSO / Token]
    end

    %% 3. 制品与部署层
    subgraph C["3. 制品与部署层"]
        C1[Harbor / Registry]
        C2[Devops-CD]
        C3[SSH / Docker / Kubernetes]
        C4[通知渠道<br/>DingTalk / WeCom]
    end

    %% 用户与管理入口
    U[管理员 / 用户] --> B1
    U --> B4

    %% 代码与 CI -> Glue
    A1 --> B1
    A2 --> B1
    A3 --> B1

    %% Glue 内部数据流
    B1 --> B3
    B2 --> B3
    B1 --> B4
    B1 --> B5
    B1 --> C1
    B1 --> C2

    %% 产物流
    C1 --> C2
    B3 --> C2
    C2 --> C3

    %% 日志与通知
    B4 --> C4
    C2 --> C4
    B1 --> C4

    %% 说明
    classDef source fill:#e8f3ff,stroke:#3b82f6,color:#111827,stroke-width:1px;
    classDef glue fill:#ecfdf5,stroke:#10b981,color:#111827,stroke-width:1px;
    classDef target fill:#fff7ed,stroke:#f59e0b,color:#111827,stroke-width:1px;
    classDef user fill:#f3e8ff,stroke:#8b5cf6,color:#111827,stroke-width:1px;

    class A1,A2,A3 source;
    class B1,B2,B3,B4,B5 glue;
    class C1,C2,C3,C4 target;
    class U user;