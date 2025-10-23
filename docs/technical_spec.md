# Technical Specification: JOWI OpenAPI Repository

**Project Name:** jowi_openapi  
**Version:** 1.0.0  
**Date:** 2025-10-23  
**Owner:** CTO Evgeny  
**Status:** Initial Implementation

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Goals](#business-goals)
3. [Technical Architecture](#technical-architecture)
4. [Repository Structure](#repository-structure)
5. [Service Breakdown](#service-breakdown)
6. [Authorization System](#authorization-system)
7. [Scalability Strategy](#scalability-strategy)
8. [Development Workflow](#development-workflow)
9. [Documentation Requirements](#documentation-requirements)
10. [Implementation Roadmap](#implementation-roadmap)
11. [Claude Code Prompt](#claude-code-prompt)

---

## Executive Summary

### Project Purpose

Create a centralized OpenAPI repository for the JOWI ecosystem that provides:
- Unified API specification across all services
- Built-in authorization system
- Self-service documentation
- Automatic SDK generation
- Clear integration patterns

### Key Requirements

1. **Modularity** - Each project (Club, Supplier, Marketplace, POS) has separate spec files
2. **Reusability** - Common components shared across all services
3. **Extensibility** - Easy to add new endpoints without breaking existing ones
4. **Authorization** - Centralized auth specification for all services
5. **Documentation** - Auto-generated interactive documentation

### Success Criteria

- [ ] All 4 projects have OpenAPI specifications
- [ ] Common components reused across specs
- [ ] Authorization flows documented and implemented
- [ ] SDK generation working for TypeScript and Python
- [ ] Interactive documentation portal deployed
- [ ] New endpoint can be added in <30 minutes

---

## Business Goals

### Problems to Solve

| Problem | Current State | Desired State |
|---------|--------------|---------------|
| No unified API docs | Each team has own docs | Single source of truth |
| Manual SDK creation | Hours per language | Auto-generated in minutes |
| Inconsistent auth | Different per service | Unified auth system |
| Slow partner integration | 1-2 weeks | <1 day with SDK |
| No API versioning | Breaking changes frequent | Clear versioning strategy |

### Target Users

1. **Internal Developers** - Need clear API contracts between services
2. **Partner Integrators** - Marketplace, Suppliers need easy integration
3. **Mobile Teams** - iOS/Android apps need TypeScript/Swift SDKs
4. **Third-party Developers** - External partners building on JOWI platform

---

## Technical Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    JOWI OpenAPI Repository                   │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Common     │  │     Auth     │  │   Gateway    │     │
│  │  Components  │  │    Specs     │  │   Config     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│  │   Club   │ │ Supplier │ │Marketplace│ │   POS    │     │
│  │   API    │ │   API    │ │   API     │ │   API    │     │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘     │
│                                                              │
│  ┌──────────────────────────────────────────────────┐     │
│  │              CI/CD Pipeline                       │     │
│  │  Validate → Generate SDKs → Deploy Docs          │     │
│  └──────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Specification** | OpenAPI 3.1.0 | REST API definition |
| **Events** | AsyncAPI 3.0.0 | Async events/webhooks |
| **Validation** | Spectral CLI | Linting and validation |
| **Documentation** | Redoc + Swagger UI | Interactive docs |
| **SDK Generation** | OpenAPI Generator | Multi-language SDKs |
| **API Gateway** | Kong or Tyk | Request routing and auth |
| **CI/CD** | GitHub Actions | Automated validation |
| **Version Control** | Git | Spec versioning |

---

## Repository Structure

### Directory Layout

```
jowi_openapi/
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── package.json
├── .spectral.yaml
├── .github/
│   └── workflows/
│       ├── validate.yml
│       ├── generate-sdks.yml
│       └── deploy-docs.yml
│
├── specs/
│   ├── common/
│   │   ├── components.yaml
│   │   ├── schemas/
│   │   │   ├── common-types.yaml
│   │   │   ├── error-responses.yaml
│   │   │   └── pagination.yaml
│   │   ├── parameters/
│   │   │   ├── common-params.yaml
│   │   │   └── pagination-params.yaml
│   │   ├── responses/
│   │   │   ├── success-responses.yaml
│   │   │   └── error-responses.yaml
│   │   └── security/
│   │       ├── security-schemes.yaml
│   │       └── oauth-flows.yaml
│   │
│   ├── auth/
│   │   ├── auth-service.yaml
│   │   └── README.md
│   │
│   ├── club/
│   │   ├── club-api.yaml
│   │   ├── club-schemas.yaml
│   │   └── README.md
│   │
│   ├── supplier/
│   │   ├── supplier-api.yaml
│   │   ├── supplier-schemas.yaml
│   │   └── README.md
│   │
│   ├── marketplace/
│   │   ├── marketplace-api.yaml
│   │   ├── marketplace-schemas.yaml
│   │   └── README.md
│   │
│   ├── pos/
│   │   ├── pos-api.yaml
│   │   ├── pos-sync-api.yaml
│   │   ├── pos-schemas.yaml
│   │   └── README.md
│   │
│   └── events/
│       ├── asyncapi.yaml
│       └── README.md
│
├── gateway/
│   ├── kong/
│   │   ├── routes.yaml
│   │   └── plugins.yaml
│   └── tyk/
│       └── api-definitions.json
│
├── docs/
│   ├── architecture.md
│   ├── authentication.md
│   ├── getting-started.md
│   ├── contribution-guide.md
│   ├── versioning-strategy.md
│   └── examples/
│       ├── club-integration.md
│       ├── supplier-integration.md
│       └── marketplace-integration.md
│
├── tools/
│   ├── scripts/
│   │   ├── validate.sh
│   │   ├── generate-sdks.sh
│   │   ├── check-breaking-changes.sh
│   │   └── bundle-specs.sh
│   └── templates/
│       ├── new-service-template.yaml
│       └── new-endpoint-template.yaml
│
├── sdks/
│   ├── typescript/
│   │   ├── club/
│   │   ├── supplier/
│   │   ├── marketplace/
│   │   └── pos/
│   ├── python/
│   ├── swift/
│   └── kotlin/
│
└── examples/
    ├── postman/
    │   ├── club-collection.json
    │   └── supplier-collection.json
    ├── curl/
    │   └── examples.sh
    └── code/
        ├── typescript-examples/
        └── python-examples/
```

### File Purposes

| File/Directory | Purpose | Owner |
|----------------|---------|-------|
| `specs/common/` | Shared components across all APIs | Platform Team |
| `specs/auth/` | Authentication service specification | Auth Team |
| `specs/{project}/` | Project-specific API specs | Project Team |
| `gateway/` | API Gateway configuration | DevOps Team |
| `docs/` | Human-readable documentation | Tech Writers |
| `tools/` | Automation scripts | Platform Team |
| `sdks/` | Generated client SDKs | Auto-generated |
| `examples/` | Integration examples | All Teams |

---

## Service Breakdown

### 1. Common Components

**Purpose:** Reusable schemas, parameters, and responses used by all services.

**File:** `specs/common/components.yaml`

**Contents:**
```yaml
openapi: 3.1.0
info:
  title: JOWI Common Components
  version: 1.0.0

components:
  # Security Schemes
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: JWT token for user authentication
    
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key
      description: API key for service-to-service or partner auth
    
    OAuth2:
      type: oauth2
      flows:
        authorizationCode:
          authorizationUrl: https://auth.jowi.com/oauth/authorize
          tokenUrl: https://auth.jowi.com/oauth/token
          scopes:
            club:read: Read club data
            club:write: Write club data
            supplier:read: Read supplier data
            supplier:write: Write supplier data
            marketplace:read: Read marketplace data
            marketplace:write: Write marketplace data

  # Common Schemas
  schemas:
    Meta:
      type: object
      properties:
        requestId:
          type: string
          format: uuid
        timestamp:
          type: string
          format: date-time
        version:
          type: string
          example: "2.0.0"
    
    SuccessResponse:
      type: object
      properties:
        data:
          type: object
        meta:
          $ref: '#/components/schemas/Meta'
    
    ErrorResponse:
      type: object
      properties:
        error:
          type: object
          properties:
            code:
              type: string
              example: "VALIDATION_ERROR"
            message:
              type: string
              example: "Invalid input data"
            details:
              type: array
              items:
                type: object
                properties:
                  field:
                    type: string
                  message:
                    type: string
        meta:
          $ref: '#/components/schemas/Meta'
    
    Pagination:
      type: object
      properties:
        page:
          type: integer
          minimum: 1
          default: 1
        limit:
          type: integer
          minimum: 1
          maximum: 100
          default: 20
        total:
          type: integer
          description: Total number of items
        totalPages:
          type: integer
          description: Total number of pages
        hasNext:
          type: boolean
        hasPrevious:
          type: boolean

  # Common Parameters
  parameters:
    Page:
      name: page
      in: query
      description: Page number
      schema:
        type: integer
        minimum: 1
        default: 1
    
    Limit:
      name: limit
      in: query
      description: Items per page
      schema:
        type: integer
        minimum: 1
        maximum: 100
        default: 20
    
    SortBy:
      name: sortBy
      in: query
      description: Field to sort by
      schema:
        type: string
    
    SortOrder:
      name: sortOrder
      in: query
      description: Sort direction
      schema:
        type: string
        enum: [asc, desc]
        default: asc

  # Common Responses
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    Unauthorized:
      description: Unauthorized
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    Forbidden:
      description: Forbidden
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    NotFound:
      description: Resource not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    TooManyRequests:
      description: Rate limit exceeded
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
```

### 2. Authentication Service

**Purpose:** Central authentication service for all JOWI services.

**File:** `specs/auth/auth-service.yaml`

**Key Endpoints:**
- `POST /v2/auth/login` - User login
- `POST /v2/auth/refresh` - Refresh access token
- `POST /v2/auth/logout` - Logout user
- `POST /v2/auth/register` - Register new user
- `GET /v2/auth/me` - Get current user
- `POST /v2/auth/api-keys` - Generate API key
- `DELETE /v2/auth/api-keys/{id}` - Revoke API key

**Authentication Flows:**

1. **User Authentication (Mobile/Web Apps)**
   - Email/Password → JWT access token (15 min) + refresh token (30 days)
   
2. **Service-to-Service (Internal)**
   - Static API Key in `X-API-Key` header
   - OR OAuth2 Client Credentials flow
   
3. **Partner Integration (External)**
   - OAuth2 Authorization Code flow
   - API Key + Secret for server-to-server

### 3. Club Service

**Purpose:** Club membership, loyalty points, and booking integration.

**File:** `specs/club/club-api.yaml`

**Key Endpoints:**
```yaml
paths:
  /v2/club/members:
    get:
      summary: List club members
      security:
        - BearerAuth: []
      parameters:
        - $ref: '../common/components.yaml#/components/parameters/Page'
        - $ref: '../common/components.yaml#/components/parameters/Limit'
      responses:
        '200':
          description: List of members
    
    post:
      summary: Create club member
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateMember'

  /v2/club/members/{memberId}/loyalty:
    get:
      summary: Get member loyalty points
      security:
        - BearerAuth: []
      parameters:
        - name: memberId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Loyalty points

  /v2/club/bookings:
    post:
      summary: Create restaurant booking
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - restaurantId
                - date
                - time
                - guests
              properties:
                restaurantId:
                  type: string
                date:
                  type: string
                  format: date
                time:
                  type: string
                  format: time
                guests:
                  type: integer
                  minimum: 1
      responses:
        '201':
          description: Booking created

  /v2/club/restaurants/{restaurantId}/availability:
    get:
      summary: Check restaurant availability
      security:
        - BearerAuth: []
      parameters:
        - name: restaurantId
          in: path
          required: true
          schema:
            type: string
        - name: date
          in: query
          required: true
          schema:
            type: string
            format: date
        - name: time
          in: query
          required: true
          schema:
            type: string
            format: time
        - name: guests
          in: query
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Available tables
```

### 4. Supplier Service

**Purpose:** Supplier portal for order management and product catalog.

**File:** `specs/supplier/supplier-api.yaml`

**Key Endpoints:**
```yaml
paths:
  /v2/supplier/products:
    get:
      summary: List supplier products
      security:
        - OAuth2: [supplier:read]
      parameters:
        - $ref: '../common/components.yaml#/components/parameters/Page'
        - $ref: '../common/components.yaml#/components/parameters/Limit'
        - name: category
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Product list
    
    post:
      summary: Add new product
      security:
        - OAuth2: [supplier:write]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateProduct'

  /v2/supplier/orders:
    get:
      summary: List orders from restaurants
      security:
        - OAuth2: [supplier:read]
      parameters:
        - $ref: '../common/components.yaml#/components/parameters/Page'
        - $ref: '../common/components.yaml#/components/parameters/Limit'
        - name: status
          in: query
          schema:
            type: string
            enum: [pending, confirmed, shipped, delivered]
      responses:
        '200':
          description: Order list

  /v2/supplier/orders/{orderId}/status:
    patch:
      summary: Update order status
      security:
        - OAuth2: [supplier:write]
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                  enum: [confirmed, shipped, delivered]
      responses:
        '200':
          description: Status updated
```

### 5. Marketplace Service

**Purpose:** Menu aggregation and order placement for marketplace partners.

**File:** `specs/marketplace/marketplace-api.yaml`

**Key Endpoints:**
```yaml
paths:
  /v2/marketplace/restaurants:
    get:
      summary: List available restaurants
      security:
        - ApiKeyAuth: []
      parameters:
        - $ref: '../common/components.yaml#/components/parameters/Page'
        - $ref: '../common/components.yaml#/components/parameters/Limit'
        - name: city
          in: query
          schema:
            type: string
        - name: cuisine
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Restaurant list

  /v2/marketplace/restaurants/{restaurantId}/menu:
    get:
      summary: Get restaurant menu
      security:
        - ApiKeyAuth: []
      parameters:
        - name: restaurantId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Menu data

  /v2/marketplace/orders:
    post:
      summary: Create marketplace order
      security:
        - ApiKeyAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - restaurantId
                - items
              properties:
                restaurantId:
                  type: string
                items:
                  type: array
                  items:
                    type: object
                deliveryAddress:
                  type: object
      responses:
        '201':
          description: Order created

  /v2/marketplace/orders/{orderId}:
    get:
      summary: Get order status
      security:
        - ApiKeyAuth: []
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Order details
```

### 6. POS Service

**Purpose:** POS terminal synchronization and offline-first operations.

**File:** `specs/pos/pos-api.yaml`

**Key Endpoints:**
```yaml
paths:
  /v2/pos/sync:
    post:
      summary: Bulk sync POS data
      description: Sync orders, payments, and receive updates
      security:
        - ApiKeyAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                terminalId:
                  type: string
                lastSyncTimestamp:
                  type: string
                  format: date-time
                orders:
                  type: array
                  description: Orders created offline
                payments:
                  type: array
      responses:
        '200':
          description: Sync response with updates

  /v2/pos/orders/{orderId}/status:
    patch:
      summary: Update order status from POS
      security:
        - ApiKeyAuth: []
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                  enum: [received, preparing, ready, served, paid]
      responses:
        '200':
          description: Status updated

  /v2/pos/menu/sync:
    get:
      summary: Get menu updates
      security:
        - ApiKeyAuth: []
      parameters:
        - name: terminalId
          in: query
          required: true
          schema:
            type: string
        - name: lastSyncTimestamp
          in: query
          schema:
            type: string
            format: date-time
      responses:
        '200':
          description: Menu changes since last sync
```

---

## Authorization System

### Token Types

| Token Type | Use Case | Lifetime | Storage | Security Level |
|-----------|----------|----------|---------|----------------|
| **JWT Access Token** | User authentication | 15 minutes | Memory (client) | High |
| **JWT Refresh Token** | Token renewal | 30 days | HTTPOnly cookie | Very High |
| **API Key** | Service-to-service | No expiry | Environment vars | High |
| **OAuth Access Token** | Partner integration | 1 hour | Partner system | High |

### Security Schemes Reference

```yaml
# How to use in any service spec:

paths:
  /protected-endpoint:
    get:
      security:
        - BearerAuth: []  # For user auth
      # OR
        - ApiKeyAuth: []  # For service auth
      # OR
        - OAuth2: [scope:read, scope:write]  # For partner auth
```

### Authorization Flow Examples

#### Flow 1: User Login (Mobile App)

```yaml
# Endpoint: POST /v2/auth/login
Request:
  {
    "email": "user@example.com",
    "password": "secure_password"
  }

Response:
  {
    "data": {
      "accessToken": "eyJhbGciOiJIUzI1...",
      "refreshToken": "eyJhbGciOiJIUzI1...",
      "expiresIn": 900,
      "tokenType": "Bearer"
    }
  }

# Subsequent requests:
Header: Authorization: Bearer eyJhbGciOiJIUzI1...
```

#### Flow 2: Service-to-Service (Internal)

```yaml
# Service A calling Service B
Header: X-API-Key: service-a-static-key-12345
Header: X-Service-ID: service-a

# API Gateway validates key and forwards request
```

#### Flow 3: Partner OAuth (Marketplace)

```yaml
# Step 1: Partner redirects user to authorization
GET /oauth/authorize?
  client_id=marketplace-client-id&
  redirect_uri=https://marketplace.com/callback&
  scope=marketplace:read+marketplace:write

# Step 2: User authorizes

# Step 3: Partner receives authorization code
Redirect: https://marketplace.com/callback?code=AUTH_CODE

# Step 4: Partner exchanges code for token
POST /oauth/token
{
  "grant_type": "authorization_code",
  "code": "AUTH_CODE",
  "client_id": "marketplace-client-id",
  "client_secret": "secret"
}

Response:
{
  "access_token": "...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

---

## Scalability Strategy

### Adding New Services

**Process:**
1. Copy `tools/templates/new-service-template.yaml`
2. Rename to `specs/{new-service}/{new-service}-api.yaml`
3. Update service info and paths
4. Reference common components: `$ref: '../common/components.yaml#/...'`
5. Run validation: `npm run validate`
6. Submit PR with new service

**Template Structure:**
```yaml
openapi: 3.1.0
info:
  title: {Service Name} API
  version: 1.0.0
  description: API for {service description}

servers:
  - url: https://api.jowi.com/v2/{service}
    description: Production
  - url: http://localhost:8080/v2/{service}
    description: Local development

tags:
  - name: {Resource}
    description: {Resource description}

paths:
  # Add your endpoints here
  /{resource}:
    get:
      summary: List {resources}
      security:
        - BearerAuth: []
      responses:
        '200':
          $ref: '../common/components.yaml#/components/responses/SuccessResponse'

components:
  schemas:
    # Service-specific schemas here
```

### Adding New Endpoints

**Process:**
1. Open relevant service file (e.g., `specs/club/club-api.yaml`)
2. Add new path under `paths:`
3. Use `$ref` to reference common components
4. Add service-specific schemas if needed
5. Run `npm run validate`
6. Update service README
7. Submit PR

**Example:**
```yaml
# Adding new endpoint to Club service

paths:
  /v2/club/events:
    get:
      summary: List club events
      tags: [Events]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '../common/components.yaml#/components/parameters/Page'
        - $ref: '../common/components.yaml#/components/parameters/Limit'
        - name: upcoming
          in: query
          schema:
            type: boolean
      responses:
        '200':
          description: Event list
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/Event'
                  pagination:
                    $ref: '../common/components.yaml#/components/schemas/Pagination'
```

### Versioning Strategy

**Approach:** URL-based versioning (e.g., `/v2/`, `/v3/`)

**Rules:**
1. **Non-breaking changes** - Add to current version
   - New optional fields
   - New endpoints
   - New query parameters (optional)

2. **Breaking changes** - Create new version
   - Removing fields
   - Changing field types
   - Removing endpoints
   - Required field changes

**Version Support:**
- Support N and N-1 versions simultaneously
- Deprecation notice 6 months before removal
- Add deprecation header: `Deprecation: true`

---

## Development Workflow

### Daily Development

```bash
# 1. Clone repository
git clone https://github.com/cloudcom-llc/jowi_openapi.git
cd jowi_openapi

# 2. Install dependencies
npm install

# 3. Create feature branch
git checkout -b feature/add-club-events-endpoint

# 4. Edit spec files
# Edit specs/club/club-api.yaml

# 5. Validate changes
npm run validate

# 6. Check for breaking changes
npm run check-breaking-changes specs/club/club-api.yaml

# 7. Generate documentation locally
npm run docs:serve
# Open http://localhost:8080

# 8. Commit and push
git add .
git commit -m "feat(club): add events endpoint"
git push origin feature/add-club-events-endpoint

# 9. Create Pull Request
# CI will run validation automatically
```

### CI/CD Pipeline

**GitHub Actions Workflow:**

```yaml
# .github/workflows/validate.yml

name: Validate OpenAPI Specs

on:
  pull_request:
    paths:
      - 'specs/**'
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Validate specs
        run: npm run validate
      
      - name: Check breaking changes
        if: github.event_name == 'pull_request'
        run: |
          npm run check-breaking-changes
      
      - name: Generate SDKs
        run: npm run generate-sdks
      
      - name: Run tests
        run: npm test
      
      - name: Deploy documentation
        if: github.ref == 'refs/heads/main'
        run: npm run docs:deploy
```

### Code Review Checklist

**For Reviewers:**
- [ ] Spec follows OpenAPI 3.1.0 standard
- [ ] Uses `$ref` for common components
- [ ] All endpoints have security defined
- [ ] Request/response examples provided
- [ ] No breaking changes (or version bumped)
- [ ] Service README updated
- [ ] CI pipeline passes

---

## Documentation Requirements

### Per-Service README

Each service directory must have a `README.md` with:

**Template:**
```markdown
# {Service Name} API

## Overview
Brief description of the service purpose and functionality.

## Base URL
- Production: `https://api.jowi.com/v2/{service}`
- Staging: `https://staging-api.jowi.com/v2/{service}`

## Authentication
Describe which auth method this service uses:
- Bearer Token (for user operations)
- API Key (for service-to-service)
- OAuth2 (for partner integrations)

## Quick Start

### 1. Get API Key
```bash
curl -X POST https://api.jowi.com/v2/auth/api-keys \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"name": "My Integration", "scopes": ["{service}:read"]}'
```

### 2. Make Your First Request
```bash
curl https://api.jowi.com/v2/{service}/{resource} \
  -H "X-API-Key: YOUR_API_KEY"
```

## Main Resources

### {Resource 1}
- `GET /{resource}` - List items
- `POST /{resource}` - Create item
- `GET /{resource}/{id}` - Get specific item
- `PATCH /{resource}/{id}` - Update item
- `DELETE /{resource}/{id}` - Delete item

### {Resource 2}
...

## Rate Limits
- Standard: 100 requests/minute
- Premium: 1000 requests/minute

## Error Codes
| Code | Description |
|------|-------------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

## Examples

### Create {Resource}
```bash
curl -X POST https://api.jowi.com/v2/{service}/{resource} \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example",
    "description": "Example description"
  }'
```

## Support
- Email: api-support@jowi.com
- Slack: #api-support
- Documentation: https://docs.jowi.com
```

### Main Documentation Portal

**Location:** `docs/`

**Required Pages:**

1. **Architecture Overview** (`docs/architecture.md`)
   - System architecture diagram
   - Service communication patterns
   - Technology stack

2. **Authentication Guide** (`docs/authentication.md`)
   - All auth methods explained
   - Code examples for each method
   - Security best practices

3. **Getting Started** (`docs/getting-started.md`)
   - Account setup
   - API key generation
   - First API call
   - SDKs installation

4. **Contribution Guide** (`docs/contribution-guide.md`)
   - How to add new endpoints
   - Coding standards
   - PR process

5. **Versioning Strategy** (`docs/versioning-strategy.md`)
   - Version support policy
   - Breaking vs non-breaking changes
   - Migration guides

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1-2)

**Goals:**
- Repository structure created
- Common components defined
- Auth service spec complete
- CI/CD pipeline setup

**Deliverables:**
- [ ] Repository initialized
- [ ] Common components.yaml created
- [ ] Auth service spec completed
- [ ] Validation pipeline working
- [ ] Documentation portal deployed

### Phase 2: Core Services (Week 3-4)

**Goals:**
- Club, Supplier, Marketplace specs complete
- SDK generation working
- Gateway configuration ready

**Deliverables:**
- [ ] Club API spec complete
- [ ] Supplier API spec complete
- [ ] Marketplace API spec complete
- [ ] TypeScript SDK generated
- [ ] Python SDK generated
- [ ] Gateway routes configured

### Phase 3: POS & Polish (Week 5-6)

**Goals:**
- POS sync API complete
- All documentation written
- Examples and tutorials ready

**Deliverables:**
- [ ] POS API spec complete
- [ ] All service READMEs written
- [ ] Integration examples created
- [ ] Postman collections exported
- [ ] Tutorial videos recorded

---

## Claude Code Prompt

Below is the complete prompt to provide to Claude Code for repository generation.

```
# JOWI OpenAPI Repository Generation

## Project Overview
Create a complete OpenAPI 3.1.0 repository for the JOWI restaurant ecosystem with 4 main services: Club, Supplier, Marketplace, and POS. The repository must be modular, extensible, and follow industry best practices.

## Repository Structure to Create

Generate the following directory structure with all necessary files:

```
jowi_openapi/
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── package.json
├── .spectral.yaml
├── .gitignore
├── .github/
│   └── workflows/
│       ├── validate.yml
│       ├── generate-sdks.yml
│       └── deploy-docs.yml
│
├── specs/
│   ├── common/
│   │   ├── components.yaml
│   │   ├── schemas/
│   │   │   ├── common-types.yaml
│   │   │   ├── error-responses.yaml
│   │   │   └── pagination.yaml
│   │   ├── parameters/
│   │   │   ├── common-params.yaml
│   │   │   └── pagination-params.yaml
│   │   ├── responses/
│   │   │   ├── success-responses.yaml
│   │   │   └── error-responses.yaml
│   │   └── security/
│   │       ├── security-schemes.yaml
│   │       └── oauth-flows.yaml
│   │
│   ├── auth/
│   │   ├── auth-service.yaml
│   │   └── README.md
│   │
│   ├── club/
│   │   ├── club-api.yaml
│   │   ├── club-schemas.yaml
│   │   └── README.md
│   │
│   ├── supplier/
│   │   ├── supplier-api.yaml
│   │   ├── supplier-schemas.yaml
│   │   └── README.md
│   │
│   ├── marketplace/
│   │   ├── marketplace-api.yaml
│   │   ├── marketplace-schemas.yaml
│   │   └── README.md
│   │
│   ├── pos/
│   │   ├── pos-api.yaml
│   │   ├── pos-sync-api.yaml
│   │   ├── pos-schemas.yaml
│   │   └── README.md
│   │
│   └── events/
│       ├── asyncapi.yaml
│       └── README.md
│
├── gateway/
│   ├── kong/
│   │   ├── routes.yaml
│   │   └── plugins.yaml
│   └── README.md
│
├── docs/
│   ├── architecture.md
│   ├── authentication.md
│   ├── getting-started.md
│   ├── contribution-guide.md
│   ├── versioning-strategy.md
│   └── examples/
│       ├── club-integration.md
│       ├── supplier-integration.md
│       └── marketplace-integration.md
│
├── tools/
│   ├── scripts/
│   │   ├── validate.sh
│   │   ├── generate-sdks.sh
│   │   ├── check-breaking-changes.sh
│   │   └── bundle-specs.sh
│   └── templates/
│       ├── new-service-template.yaml
│       └── new-endpoint-template.yaml
│
└── examples/
    ├── postman/
    │   └── README.md
    ├── curl/
    │   └── examples.sh
    └── code/
        └── README.md
```

## Detailed Requirements

### 1. Common Components (specs/common/components.yaml)

Create a comprehensive common components file with:

**Security Schemes:**
- BearerAuth (JWT for users)
- ApiKeyAuth (for services and partners)
- OAuth2 (authorization code flow with scopes)

**Common Schemas:**
- Meta (requestId, timestamp, version)
- SuccessResponse (data + meta)
- ErrorResponse (error code, message, details + meta)
- Pagination (page, limit, total, hasNext, hasPrevious)

**Common Parameters:**
- Page, Limit, SortBy, SortOrder

**Common Responses:**
- BadRequest (400)
- Unauthorized (401)
- Forbidden (403)
- NotFound (404)
- TooManyRequests (429)
- InternalServerError (500)

### 2. Authentication Service (specs/auth/auth-service.yaml)

Create complete auth service spec with endpoints:
- POST /v2/auth/login
- POST /v2/auth/refresh
- POST /v2/auth/logout
- POST /v2/auth/register
- GET /v2/auth/me
- POST /v2/auth/api-keys
- GET /v2/auth/api-keys
- DELETE /v2/auth/api-keys/{id}

Include full request/response examples.

### 3. Club Service (specs/club/club-api.yaml)

Create Club API with endpoints:
- GET /v2/club/members (list members with pagination)
- POST /v2/club/members (create member)
- GET /v2/club/members/{id} (get member)
- GET /v2/club/members/{id}/loyalty (get loyalty points)
- POST /v2/club/members/{id}/loyalty/award (award points)
- POST /v2/club/bookings (create restaurant booking)
- GET /v2/club/bookings/{id} (get booking)
- GET /v2/club/restaurants/{id}/availability (check availability)

All endpoints must:
- Use BearerAuth security
- Reference common components with $ref
- Have examples for requests and responses
- Include proper error responses

### 4. Supplier Service (specs/supplier/supplier-api.yaml)

Create Supplier API with endpoints:
- GET /v2/supplier/products
- POST /v2/supplier/products
- GET /v2/supplier/products/{id}
- PATCH /v2/supplier/products/{id}
- GET /v2/supplier/orders
- GET /v2/supplier/orders/{id}
- PATCH /v2/supplier/orders/{id}/status

Use OAuth2 security with supplier:read and supplier:write scopes.

### 5. Marketplace Service (specs/marketplace/marketplace-api.yaml)

Create Marketplace API with endpoints:
- GET /v2/marketplace/restaurants
- GET /v2/marketplace/restaurants/{id}/menu
- POST /v2/marketplace/orders
- GET /v2/marketplace/orders/{id}
- PATCH /v2/marketplace/orders/{id}/status

Use ApiKeyAuth security.

### 6. POS Service (specs/pos/pos-api.yaml)

Create POS API with offline-first sync endpoints:
- POST /v2/pos/sync (bulk sync)
- PATCH /v2/pos/orders/{id}/status
- GET /v2/pos/menu/sync
- POST /v2/pos/terminal/register

Use ApiKeyAuth security. Include conflict resolution logic in descriptions.

### 7. API Gateway Configuration (gateway/kong/routes.yaml)

Create Kong gateway configuration with:
- Routes for all services
- Plugin configurations (jwt, rate-limiting, cors, request-id)
- Per-service rate limits
- Security policies

### 8. Documentation Files

Create comprehensive documentation:

**docs/architecture.md:**
- System architecture diagram (Mermaid)
- Service responsibilities
- Communication patterns
- Technology stack

**docs/authentication.md:**
- Detailed explanation of each auth method
- Code examples in multiple languages
- Security best practices
- Token lifetime and refresh logic

**docs/getting-started.md:**
- Quick start guide
- First API call tutorial
- SDK installation instructions
- Common pitfalls

**docs/contribution-guide.md:**
- How to add new endpoints
- PR process
- Code review checklist
- Versioning guidelines

### 9. Automation Scripts (tools/scripts/)

Create bash scripts:

**validate.sh:**
```bash
#!/bin/bash
# Validate all OpenAPI specs using Spectral
npm install -g @stoplight/spectral-cli
spectral lint "specs/**/*.yaml"
```

**generate-sdks.sh:**
```bash
#!/bin/bash
# Generate SDKs for TypeScript and Python
openapi-generator-cli generate -i specs/club/club-api.yaml -g typescript-fetch -o sdks/typescript/club
openapi-generator-cli generate -i specs/club/club-api.yaml -g python -o sdks/python/club
# Repeat for other services
```

**check-breaking-changes.sh:**
```bash
#!/bin/bash
# Check for breaking changes between commits
openapi-diff main.yaml feature.yaml
```

### 10. Package Configuration (package.json)

Create package.json with scripts:
```json
{
  "name": "jowi_openapi",
  "version": "1.0.0",
  "scripts": {
    "validate": "spectral lint 'specs/**/*.yaml'",
    "generate-sdks": "./tools/scripts/generate-sdks.sh",
    "check-breaking": "./tools/scripts/check-breaking-changes.sh",
    "docs:serve": "redoc-cli serve specs/club/club-api.yaml",
    "docs:build": "redoc-cli bundle specs/club/club-api.yaml -o docs/index.html"
  },
  "devDependencies": {
    "@stoplight/spectral-cli": "^6.11.0",
    "@openapitools/openapi-generator-cli": "^2.7.0",
    "redoc-cli": "^0.13.21"
  }
}
```

### 11. Spectral Configuration (.spectral.yaml)

Create Spectral linting rules:
```yaml
extends: [[spectral:oas, all]]

rules:
  operation-operationId: error
  operation-tags: error
  operation-description: warn
  info-contact: error
  info-description: error
  no-$ref-siblings: error
  oas3-api-servers: error
  oas3-examples-value-or-externalValue: warn
  oas3-server-trailing-slash: error
  oas3-unused-component: warn
  oas3-valid-media-example: warn
  oas3-valid-schema-example: warn
  
  # Custom rules
  jowi-auth-required:
    description: All operations must have security defined
    severity: error
    given: $.paths[*][*]
    then:
      field: security
      function: truthy
```

### 12. GitHub Actions Workflows

Create CI/CD workflows:

**.github/workflows/validate.yml:**
- Runs on PR and push to main
- Validates all specs with Spectral
- Checks for breaking changes on PR
- Generates SDKs
- Deploys documentation on main branch

### 13. README Files

Create comprehensive READMEs:

**Main README.md:**
- Project overview
- Quick start
- Repository structure
- How to contribute
- Links to documentation

**Per-service README.md:**
- Service overview
- Authentication method
- Quick start example
- Main endpoints
- Rate limits
- Error codes

## Critical Requirements

1. **All $ref references must be relative paths** (e.g., `../common/components.yaml#/...`)
2. **Every endpoint must have security defined**
3. **All requests/responses must have examples**
4. **Use OpenAPI 3.1.0 specification**
5. **Follow RESTful naming conventions**
6. **Include comprehensive error responses**
7. **Add clear descriptions to all fields**
8. **Use semantic versioning for API versions**
9. **Include tags for endpoint grouping**
10. **Add operationId to all operations for SDK generation**

## Output Format

Please generate:
1. All YAML specification files with complete, valid OpenAPI 3.1.0 syntax
2. All documentation in Markdown format
3. All scripts as executable bash scripts
4. Configuration files (package.json, .spectral.yaml, etc.)
5. GitHub Actions workflows
6. Complete README files

Ensure all files are production-ready, well-documented, and follow best practices. Include comments where helpful for future developers.

## Success Criteria

The generated repository should allow developers to:
- Clone and immediately start using the specs
- Add new endpoints in under 30 minutes
- Generate SDKs automatically
- Deploy documentation with one command
- Validate specs in CI/CD
- Integrate with API Gateway directly

Focus on creating a maintainable, scalable foundation that will grow with the JOWI platform.
```

---

## Appendix

### Useful Resources

- **OpenAPI Specification:** https://spec.openapis.org/oas/v3.1.0
- **Spectral Documentation:** https://meta.stoplight.io/docs/spectral
- **OpenAPI Generator:** https://openapi-generator.tech
- **Kong Gateway:** https://docs.konghq.com
- **Redoc:** https://redoc.ly

### Contact Information

- **Technical Lead:** CTO Evgeny
- **API Support:** api-support@jowi.com
- **Slack Channel:** #api-development
- **Documentation:** https://docs.jowi.com

### Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-10-23 | Evgeny | Initial specification |

---

**End of Technical Specification**