# JOWI OpenAPI Architecture Diagrams

Визуальные диаграммы архитектуры для OpenAPI репозитория.

---

## 1. Общая архитектура системы

```mermaid
graph TB
    subgraph Clients["Client Applications"]
        Mobile[Mobile Apps<br/>iOS/Android]
        Web[Web Dashboard]
        QR[QR Menu]
        Partner[Partner Systems]
    end
    
    subgraph Gateway_Layer["API Gateway Layer"]
        Gateway[API Gateway<br/>Kong/Tyk]
        Auth[Auth Middleware]
        RateLimit[Rate Limiter]
    end
    
    subgraph Services["Microservices"]
        AuthSvc[Auth Service<br/>JWT/OAuth2]
        ClubSvc[Club Service<br/>Loyalty/Bookings]
        SupplierSvc[Supplier Service<br/>Products/Orders]
        MarketSvc[Marketplace Service<br/>Aggregation]
        POSSvc[POS Service<br/>Sync/Offline]
    end
    
    subgraph Data_Layer["Data Layer"]
        Redis[(Redis<br/>Cache)]
        AuthDB[(Auth DB)]
        ClubDB[(Club DB)]
        SupplierDB[(Supplier DB)]
        MarketDB[(Market DB)]
        POSDB[(POS DB)]
    end
    
    subgraph Infrastructure["Infrastructure"]
        EventBus[Event Bus<br/>Kafka/RabbitMQ]
        Monitoring[Monitoring<br/>Prometheus/Grafana]
        Logging[Logging<br/>ELK Stack]
    end
    
    Mobile --> Gateway
    Web --> Gateway
    QR --> Gateway
    Partner --> Gateway
    
    Gateway --> Auth
    Auth --> RateLimit
    RateLimit --> AuthSvc
    RateLimit --> ClubSvc
    RateLimit --> SupplierSvc
    RateLimit --> MarketSvc
    RateLimit --> POSSvc
    
    AuthSvc --> Redis
    AuthSvc --> AuthDB
    ClubSvc --> Redis
    ClubSvc --> ClubDB
    SupplierSvc --> SupplierDB
    MarketSvc --> MarketDB
    POSSvc --> POSDB
    
    ClubSvc --> EventBus
    SupplierSvc --> EventBus
    MarketSvc --> EventBus
    POSSvc --> EventBus
    
    Gateway --> Monitoring
    Gateway --> Logging
    AuthSvc --> Monitoring
    ClubSvc --> Monitoring
    SupplierSvc --> Monitoring
    MarketSvc --> Monitoring
    POSSvc --> Monitoring
```

---

## 2. Структура OpenAPI репозитория

```mermaid
graph TB
    subgraph Repo["jowi_openapi Repository"]
        subgraph Specs["specs/"]
            Common[common/<br/>Shared Components]
            Auth[auth/<br/>Auth Service]
            Club[club/<br/>Club Service]
            Supplier[supplier/<br/>Supplier Service]
            Market[marketplace/<br/>Marketplace Service]
            POS[pos/<br/>POS Service]
        end
        
        subgraph Tools["tools/"]
            Validate[validate.sh]
            GenSDK[generate-sdks.sh]
            Breaking[check-breaking.sh]
        end
        
        subgraph Gateway["gateway/"]
            Kong[Kong Config]
        end
        
        subgraph Docs["docs/"]
            Arch[architecture.md]
            AuthGuide[authentication.md]
            Start[getting-started.md]
        end
        
        subgraph Output["Generated Output"]
            SDKs[sdks/<br/>TypeScript, Python, Swift]
            Bundle[dist/<br/>Bundled Specs]
            DocSite[Documentation Portal]
        end
    end
    
    subgraph CICD["CI/CD Pipeline"]
        Lint[Spectral Lint]
        Test[Integration Tests]
        Deploy[Deploy Docs]
    end
    
    Common --> Auth
    Common --> Club
    Common --> Supplier
    Common --> Market
    Common --> POS
    
    Validate --> Lint
    GenSDK --> SDKs
    Breaking --> Test
    
    Specs --> CICD
    CICD --> Output
```

---

## 3. Поток аутентификации

```mermaid
sequenceDiagram
    autonumber
    participant User as User/Client
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant Redis as Redis Cache
    participant Service as Business Service
    
    Note over User,Service: User Login Flow
    
    User->>Gateway: POST /v2/auth/login<br/>{email, password}
    Gateway->>Auth: Forward request
    Auth->>Auth: Verify credentials
    Auth->>Redis: Store session
    Auth->>Gateway: JWT tokens
    Gateway->>User: {accessToken, refreshToken}
    
    Note over User,Service: Protected API Call
    
    User->>Gateway: GET /v2/club/members<br/>Authorization: Bearer <token>
    Gateway->>Redis: Validate token
    
    alt Token Valid
        Redis-->>Gateway: Token OK + Claims
        Gateway->>Service: Forward with user context
        Service->>Service: Check permissions
        Service->>Gateway: Response data
        Gateway->>User: 200 OK
    else Token Invalid
        Redis-->>Gateway: Token expired
        Gateway->>User: 401 Unauthorized
    end
    
    Note over User,Service: Token Refresh Flow
    
    User->>Gateway: POST /v2/auth/refresh<br/>{refreshToken}
    Gateway->>Auth: Verify refresh token
    Auth->>Redis: Check validity
    Redis-->>Auth: Valid
    Auth->>Redis: Store new session
    Auth->>Gateway: New access token
    Gateway->>User: {accessToken}
```

---

## 4. Авторизация для разных типов клиентов

```mermaid
graph TB
    subgraph UserAuth["User Authentication"]
        MobileApp[Mobile App]
        WebApp[Web App]
        QRMenu[QR Menu]
    end
    
    subgraph ServiceAuth["Service-to-Service"]
        InternalSvc[Internal Services]
        POSTerminal[POS Terminals]
    end
    
    subgraph PartnerAuth["Partner Integration"]
        Marketplace[Marketplace]
        Supplier[Supplier Portal]
        Delivery[Delivery Services]
    end
    
    subgraph AuthMethods["Authentication Methods"]
        JWT[JWT Bearer Token<br/>15 min lifetime]
        APIKey[API Key<br/>Static/Long-lived]
        OAuth[OAuth 2.0<br/>Authorization Code]
    end
    
    subgraph Central["Central Auth Service"]
        TokenGen[Token Generator]
        Validator[Token Validator]
        KeyMgmt[API Key Manager]
    end
    
    MobileApp --> JWT
    WebApp --> JWT
    QRMenu --> JWT
    
    InternalSvc --> APIKey
    POSTerminal --> APIKey
    
    Marketplace --> OAuth
    Supplier --> OAuth
    Delivery --> APIKey
    
    JWT --> TokenGen
    APIKey --> KeyMgmt
    OAuth --> TokenGen
    
    TokenGen --> Validator
    KeyMgmt --> Validator
    
    Validator --> Gateway[API Gateway]
```

---

## 5. Процесс добавления нового endpoint

```mermaid
flowchart TD
    Start([Developer wants<br/>new endpoint]) --> Check{Existing<br/>service?}
    
    Check -->|Yes| OpenFile[Open service YAML]
    Check -->|No| NewService[Create new service<br/>from template]
    
    NewService --> OpenFile
    
    OpenFile --> AddPath[Add path and method]
    AddPath --> UseRef[Use $ref for<br/>common components]
    UseRef --> AddSecurity[Define security scheme]
    AddSecurity --> AddExamples[Add request/response<br/>examples]
    
    AddExamples --> Validate[Run npm run validate]
    
    Validate --> Valid{Valid?}
    
    Valid -->|No| FixErrors[Fix errors]
    FixErrors --> Validate
    
    Valid -->|Yes| Breaking[Check breaking changes]
    
    Breaking --> IsBreaking{Breaking<br/>change?}
    
    IsBreaking -->|Yes| BumpVersion[Bump API version]
    IsBreaking -->|No| UpdateDocs[Update service README]
    
    BumpVersion --> UpdateDocs
    
    UpdateDocs --> PR[Create Pull Request]
    PR --> CI[CI runs validation]
    
    CI --> CIPassed{CI<br/>passed?}
    
    CIPassed -->|No| FixErrors
    CIPassed -->|Yes| Review[Code review]
    
    Review --> Approved{Approved?}
    
    Approved -->|No| FixErrors
    Approved -->|Yes| Merge[Merge to main]
    
    Merge --> Auto[Automatic:]
    Auto --> GenSDK[Generate SDKs]
    Auto --> DeployDocs[Deploy documentation]
    Auto --> UpdateGateway[Update gateway config]
    
    UpdateGateway --> Done([Done! 🎉])
    
    style Start fill:#e1f5ff
    style Done fill:#4CAF50,color:#fff
    style Validate fill:#ff9800,color:#fff
    style CI fill:#ff9800,color:#fff
```

---

## 6. Взаимодействие сервисов

```mermaid
graph TB
    subgraph External["External Requests"]
        Client[Client App]
        Partner[Partner System]
    end
    
    subgraph Gateway["API Gateway"]
        Router[Request Router]
        AuthCheck[Auth Check]
        RateLimit[Rate Limit]
    end
    
    subgraph Services["Services"]
        ClubSvc[Club Service]
        RestSvc[Restaurant Service]
        InvSvc[Inventory Service]
        BinBSvc[BinB Service]
    end
    
    subgraph Async["Async Communication"]
        EventBus[Event Bus]
    end
    
    Client -->|1. Request| Router
    Partner -->|1. Request| Router
    
    Router -->|2. Check Auth| AuthCheck
    AuthCheck -->|3. Check Rate Limit| RateLimit
    RateLimit -->|4. Route| ClubSvc
    
    ClubSvc -->|5. Sync Call| RestSvc
    RestSvc -->|6. Response| ClubSvc
    
    ClubSvc -->|7. Publish Event| EventBus
    EventBus -->|8. Subscribe| InvSvc
    EventBus -->|8. Subscribe| BinBSvc
    
    ClubSvc -->|9. Response| Router
    Router -->|10. Response| Client
    
    style ClubSvc fill:#2196F3,color:#fff
    style RestSvc fill:#2196F3,color:#fff
    style InvSvc fill:#9C27B0,color:#fff
    style BinBSvc fill:#9C27B0,color:#fff
    style EventBus fill:#FF9800,color:#fff
```

---

## 7. CI/CD Pipeline

```mermaid
graph LR
    subgraph Dev["Development"]
        Code[Write Spec]
        Local[Local Validate]
    end
    
    subgraph PR["Pull Request"]
        Push[Push to GitHub]
        Trigger[Trigger CI]
    end
    
    subgraph CI["CI Checks"]
        Lint[Spectral Lint]
        Break[Breaking Changes]
        GenTest[Generate SDKs]
        Test[Run Tests]
    end
    
    subgraph Review["Code Review"]
        Approve[Team Review]
    end
    
    subgraph Deploy["Deployment"]
        Merge[Merge to Main]
        ProdCI[Production CI]
        GenSDKProd[Generate SDKs]
        DeployDocs[Deploy Docs]
        UpdateGW[Update Gateway]
    end
    
    Code --> Local
    Local --> Push
    Push --> Trigger
    
    Trigger --> Lint
    Lint --> Break
    Break --> GenTest
    GenTest --> Test
    
    Test --> Approve
    Approve --> Merge
    
    Merge --> ProdCI
    ProdCI --> GenSDKProd
    GenSDKProd --> DeployDocs
    DeployDocs --> UpdateGW
    
    style Code fill:#e1f5ff
    style Lint fill:#ff9800,color:#fff
    style Break fill:#ff9800,color:#fff
    style Test fill:#ff9800,color:#fff
    style UpdateGW fill:#4CAF50,color:#fff
```

---

## 8. API Gateway конфигурация

```mermaid
graph TB
    subgraph Requests["Incoming Requests"]
        Req1[User Request]
        Req2[Service Request]
        Req3[Partner Request]
    end
    
    subgraph Gateway["API Gateway (Kong/Tyk)"]
        Route[Route Matching]
        
        subgraph Plugins["Plugins Pipeline"]
            CORS[CORS Plugin]
            ReqID[Request ID Plugin]
            Auth[Auth Plugin]
            RateLimit[Rate Limit Plugin]
            Transform[Request Transform]
        end
        
        Forward[Forward to Service]
    end
    
    subgraph Backend["Backend Services"]
        Service[Target Service]
    end
    
    subgraph Config["Configuration Source"]
        OpenAPISpec[OpenAPI Specs]
        GatewayYAML[gateway/routes.yaml]
    end
    
    Req1 & Req2 & Req3 --> Route
    
    Route --> CORS
    CORS --> ReqID
    ReqID --> Auth
    Auth --> RateLimit
    RateLimit --> Transform
    Transform --> Forward
    
    Forward --> Service
    
    OpenAPISpec -.->|Generate| GatewayYAML
    GatewayYAML -.->|Configure| Gateway
    
    style Auth fill:#ff9800,color:#fff
    style RateLimit fill:#ff5722,color:#fff
    style Service fill:#4CAF50,color:#fff
```

---

## 9. SDK Generation Flow

```mermaid
graph TB
    subgraph Source["Source"]
        Spec[OpenAPI Spec<br/>club-api.yaml]
    end
    
    subgraph Generator["OpenAPI Generator"]
        Parse[Parse Spec]
        Template[Apply Templates]
        Gen[Generate Code]
    end
    
    subgraph Output["Generated SDKs"]
        TS[TypeScript SDK<br/>@jowi/club-api]
        Python[Python SDK<br/>jowi-club-api]
        Swift[Swift SDK<br/>JOWIClubAPI]
        Kotlin[Kotlin SDK<br/>com.jowi.club]
    end
    
    subgraph Publish["Distribution"]
        NPM[npm registry]
        PyPI[PyPI]
        SPM[Swift Package Manager]
        Maven[Maven Central]
    end
    
    Spec --> Parse
    Parse --> Template
    Template --> Gen
    
    Gen --> TS
    Gen --> Python
    Gen --> Swift
    Gen --> Kotlin
    
    TS --> NPM
    Python --> PyPI
    Swift --> SPM
    Kotlin --> Maven
    
    style Spec fill:#2196F3,color:#fff
    style Gen fill:#FF9800,color:#fff
    style NPM fill:#4CAF50,color:#fff
    style PyPI fill:#4CAF50,color:#fff
    style SPM fill:#4CAF50,color:#fff
    style Maven fill:#4CAF50,color:#fff
```

---

## 10. Monitoring и Observability

```mermaid
graph TB
    subgraph Sources["Data Sources"]
        Gateway[API Gateway]
        Services[Services]
        Database[Databases]
    end
    
    subgraph Metrics["Metrics (Prometheus)"]
        Counter[Request Counter]
        Latency[Response Time]
        Errors[Error Rate]
        Availability[Uptime]
    end
    
    subgraph Logs["Logs (ELK/Loki)"]
        Structured[Structured Logs]
        Errors2[Error Logs]
        Audit[Audit Logs]
    end
    
    subgraph Traces["Traces (Jaeger)"]
        Spans[Request Spans]
        Dependencies[Service Dependencies]
        Bottlenecks[Performance Bottlenecks]
    end
    
    subgraph Visualization["Visualization"]
        Grafana[Grafana Dashboards]
        Kibana[Kibana Logs]
        JaegerUI[Jaeger UI]
    end
    
    subgraph Alerts["Alerting"]
        Threshold[Threshold Alerts]
        Anomaly[Anomaly Detection]
        Oncall[On-call Notifications]
    end
    
    Gateway --> Counter
    Gateway --> Latency
    Services --> Errors
    Services --> Availability
    
    Gateway --> Structured
    Services --> Errors2
    Services --> Audit
    
    Gateway --> Spans
    Services --> Dependencies
    Services --> Bottlenecks
    
    Counter --> Grafana
    Latency --> Grafana
    Errors --> Grafana
    Availability --> Grafana
    
    Structured --> Kibana
    Errors2 --> Kibana
    Audit --> Kibana
    
    Spans --> JaegerUI
    Dependencies --> JaegerUI
    Bottlenecks --> JaegerUI
    
    Grafana --> Threshold
    Grafana --> Anomaly
    Threshold --> Oncall
    Anomaly --> Oncall
    
    style Grafana fill:#FF9800,color:#fff
    style Kibana fill:#4CAF50,color:#fff
    style JaegerUI fill:#2196F3,color:#fff
    style Oncall fill:#f44336,color:#fff
```

---

## 11. Масштабирование системы

```mermaid
graph TB
    subgraph LB["Load Balancer"]
        Nginx[NGINX]
    end
    
    subgraph GW["API Gateway (Auto-Scaling)"]
        GW1[Gateway 1]
        GW2[Gateway 2]
        GW3[Gateway 3]
        GWN[Gateway N]
    end
    
    subgraph Services["Services (Kubernetes)"]
        Club1[Club Pod 1]
        Club2[Club Pod 2]
        Supplier1[Supplier Pod 1]
        Supplier2[Supplier Pod 2]
        Market1[Market Pod 1]
        POS1[POS Pod 1]
    end
    
    subgraph Cache["Cache Layer"]
        RedisCluster[Redis Cluster<br/>3 Masters + 3 Replicas]
    end
    
    subgraph DB["Database Layer"]
        DBMaster[(DB Master)]
        DBReplica1[(DB Replica 1)]
        DBReplica2[(DB Replica 2)]
    end
    
    subgraph EventBus["Event Bus"]
        Kafka[Kafka Cluster<br/>3 Brokers]
    end
    
    Nginx --> GW1
    Nginx --> GW2
    Nginx --> GW3
    Nginx --> GWN
    
    GW1 & GW2 & GW3 & GWN --> Club1
    GW1 & GW2 & GW3 & GWN --> Club2
    GW1 & GW2 & GW3 & GWN --> Supplier1
    GW1 & GW2 & GW3 & GWN --> Supplier2
    GW1 & GW2 & GW3 & GWN --> Market1
    GW1 & GW2 & GW3 & GWN --> POS1
    
    Club1 & Club2 & Supplier1 & Supplier2 & Market1 & POS1 --> RedisCluster
    
    Club1 & Club2 --> DBMaster
    Supplier1 & Supplier2 --> DBMaster
    Market1 --> DBReplica1
    POS1 --> DBReplica2
    
    DBMaster -.->|Replication| DBReplica1
    DBMaster -.->|Replication| DBReplica2
    
    Club1 & Club2 & Supplier1 & Supplier2 --> Kafka
    
    style Nginx fill:#2196F3,color:#fff
    style RedisCluster fill:#DC382D,color:#fff
    style Kafka fill:#000,color:#fff
```

---

## 12. Версионирование API

```mermaid
graph LR
    subgraph Versions["API Versions"]
        V1[v1 API<br/>Deprecated]
        V2[v2 API<br/>Current]
        V3[v3 API<br/>Development]
    end
    
    subgraph Changes["Change Types"]
        NonBreaking[Non-Breaking<br/>• New endpoints<br/>• New optional fields<br/>• New query params]
        
        Breaking[Breaking<br/>• Remove endpoints<br/>• Change field types<br/>• Required new fields]
    end
    
    subgraph Strategy["Version Strategy"]
        URLBased[URL-Based<br/>/v2/resource]
        Support[Support N and N-1<br/>6 months overlap]
        Deprecation[Deprecation Notice<br/>Header: Deprecated: true]
    end
    
    subgraph Migration["Migration Path"]
        Announce[Announce New Version]
        Parallel[Run Both Versions]
        Migrate[Partner Migration]
        Sunset[Sunset Old Version]
    end
    
    NonBreaking -->|Add to| V2
    Breaking -->|Create| V3
    
    V2 --> URLBased
    V3 --> URLBased
    
    URLBased --> Support
    Support --> Deprecation
    
    V3 --> Announce
    Announce --> Parallel
    Parallel --> Migrate
    Migrate --> Sunset
    
    style V1 fill:#9E9E9E,color:#fff
    style V2 fill:#4CAF50,color:#fff
    style V3 fill:#2196F3,color:#fff
    style Breaking fill:#f44336,color:#fff
    style NonBreaking fill:#4CAF50,color:#fff
```

---

## Использование диаграмм

Эти диаграммы можно:
1. Вставить в документацию Markdown
2. Визуализировать на GitHub (поддерживает Mermaid)
3. Использовать в презентациях
4. Экспортировать в изображения через Mermaid CLI

### Пример экспорта в PNG:
```bash
mmdc -i architecture.mmd -o architecture.png
```