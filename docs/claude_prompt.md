# CLAUDE CODE PROMPT: JOWI OpenAPI Repository Generation

Copy and paste this entire prompt into Claude Code to generate the complete repository.

---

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
- OAuth2 (authorization code flow with scopes: club:read, club:write, supplier:read, supplier:write, marketplace:read, marketplace:write)

**Common Schemas:**
- Meta (requestId: uuid, timestamp: date-time, version: string)
- SuccessResponse (data: object, meta: Meta)
- ErrorResponse (error: {code, message, details[]}, meta: Meta)
- Pagination (page, limit, total, totalPages, hasNext, hasPrevious)

**Common Parameters:**
- Page (query, integer, min 1, default 1)
- Limit (query, integer, min 1, max 100, default 20)
- SortBy (query, string)
- SortOrder (query, enum [asc, desc], default asc)

**Common Responses:**
- BadRequest (400)
- Unauthorized (401)
- Forbidden (403)
- NotFound (404)
- TooManyRequests (429)
- InternalServerError (500)

### 2. Authentication Service (specs/auth/auth-service.yaml)

Create complete auth service spec with endpoints:

**POST /v2/auth/login**
- Request: {email, password}
- Response: {accessToken, refreshToken, expiresIn, tokenType}

**POST /v2/auth/refresh**
- Request: {refreshToken}
- Response: {accessToken, expiresIn}

**POST /v2/auth/logout**
- Request: {refreshToken}
- Response: 204 No Content

**POST /v2/auth/register**
- Request: {email, password, name, phone}
- Response: {user, accessToken, refreshToken}

**GET /v2/auth/me**
- Security: BearerAuth
- Response: {id, email, name, role, permissions}

**POST /v2/auth/api-keys**
- Security: BearerAuth
- Request: {name, scopes[]}
- Response: {id, key, secret, name, scopes, createdAt}

**GET /v2/auth/api-keys**
- Security: BearerAuth
- Response: [{id, name, scopes, createdAt, lastUsed}]

**DELETE /v2/auth/api-keys/{id}**
- Security: BearerAuth
- Response: 204 No Content

Include full request/response examples with realistic data.

### 3. Club Service (specs/club/club-api.yaml)

Create Club API with endpoints:

**GET /v2/club/members**
- Security: BearerAuth
- Parameters: page, limit, status (active/inactive)
- Response: {data: [members], pagination}

**POST /v2/club/members**
- Security: BearerAuth
- Request: {name, email, phone, loyaltyTier}
- Response: {id, name, email, phone, loyaltyTier, points, createdAt}

**GET /v2/club/members/{id}**
- Security: BearerAuth
- Response: {member details}

**GET /v2/club/members/{id}/loyalty**
- Security: BearerAuth
- Response: {points, tier, history[], rewards[]}

**POST /v2/club/members/{id}/loyalty/award**
- Security: BearerAuth
- Request: {points, reason, transactionId}
- Response: {newBalance, transaction}

**POST /v2/club/bookings**
- Security: BearerAuth
- Request: {restaurantId, date, time, guests, specialRequests}
- Response: {id, confirmationCode, restaurant, date, time, table}

**GET /v2/club/bookings/{id}**
- Security: BearerAuth
- Response: {booking details with status}

**GET /v2/club/restaurants/{id}/availability**
- Security: BearerAuth
- Parameters: date, time, guests
- Response: {available: boolean, tables: [{id, number, capacity, location}], floorPlan}

All endpoints must:
- Use BearerAuth security
- Reference common components with $ref
- Have examples for requests and responses
- Include proper error responses

### 4. Supplier Service (specs/supplier/supplier-api.yaml)

Create Supplier API with endpoints:

**GET /v2/supplier/products**
- Security: OAuth2 [supplier:read]
- Parameters: page, limit, category, available
- Response: {data: [products], pagination}

**POST /v2/supplier/products**
- Security: OAuth2 [supplier:write]
- Request: {name, description, category, price, unit, availability}
- Response: {product created}

**GET /v2/supplier/products/{id}**
- Security: OAuth2 [supplier:read]
- Response: {product details}

**PATCH /v2/supplier/products/{id}**
- Security: OAuth2 [supplier:write]
- Request: {name?, price?, availability?}
- Response: {updated product}

**GET /v2/supplier/orders**
- Security: OAuth2 [supplier:read]
- Parameters: page, limit, status [pending, confirmed, shipped, delivered]
- Response: {data: [orders], pagination}

**GET /v2/supplier/orders/{id}**
- Security: OAuth2 [supplier:read]
- Response: {order details with items[]}

**PATCH /v2/supplier/orders/{id}/status**
- Security: OAuth2 [supplier:write]
- Request: {status: [confirmed, shipped, delivered], trackingNumber?, estimatedDelivery?}
- Response: {updated order}

### 5. Marketplace Service (specs/marketplace/marketplace-api.yaml)

Create Marketplace API with endpoints:

**GET /v2/marketplace/restaurants**
- Security: ApiKeyAuth
- Parameters: page, limit, city, cuisine, isOpen
- Response: {data: [restaurants], pagination}

**GET /v2/marketplace/restaurants/{id}/menu**
- Security: ApiKeyAuth
- Response: {categories: [], dishes: [{id, name, description, price, image, available}]}

**POST /v2/marketplace/orders**
- Security: ApiKeyAuth
- Request: {restaurantId, items: [{dishId, quantity, modifiers}], deliveryAddress, customerPhone}
- Response: {id, orderNumber, status, estimatedDelivery, total}

**GET /v2/marketplace/orders/{id}**
- Security: ApiKeyAuth
- Response: {order details with tracking}

**PATCH /v2/marketplace/orders/{id}/status**
- Security: ApiKeyAuth
- Request: {status, courierInfo}
- Response: {updated order}

### 6. POS Service (specs/pos/pos-api.yaml)

Create POS API with offline-first sync endpoints:

**POST /v2/pos/sync**
- Security: ApiKeyAuth
- Description: Bulk sync for offline-first POS terminals
- Request: {terminalId, lastSyncTimestamp, orders: [], payments: [], menuChanges: []}
- Response: {syncTimestamp, updates: {menu: [], prices: [], stoplist: []}, conflicts: []}

**PATCH /v2/pos/orders/{id}/status**
- Security: ApiKeyAuth
- Request: {status: [received, preparing, ready, served, paid], timestamp}
- Response: {updated order}

**GET /v2/pos/menu/sync**
- Security: ApiKeyAuth
- Parameters: terminalId, lastSyncTimestamp
- Response: {changes: [{type: add/update/delete, item}]}

**POST /v2/pos/terminal/register**
- Security: ApiKeyAuth
- Request: {terminalId, restaurantId, location}
- Response: {registered, syncInterval}

Include detailed conflict resolution descriptions and offline-first patterns.

### 7. AsyncAPI Events (specs/events/asyncapi.yaml)

Create AsyncAPI 3.0.0 specification for events:

**Channels:**
- order.created
- order.updated
- order.completed
- loyalty.points.awarded
- booking.created
- booking.confirmed

**Messages:**
- OrderCreated: {orderId, restaurantId, items, timestamp}
- OrderUpdated: {orderId, status, timestamp}
- LoyaltyPointsAwarded: {memberId, points, reason}
- BookingCreated: {bookingId, restaurantId, date, time}

### 8. API Gateway Configuration (gateway/kong/routes.yaml)

Create Kong gateway configuration with:

```yaml
services:
  - name: auth-service
    url: http://auth-service:8080
    routes:
      - paths: [/v2/auth]
        methods: [GET, POST, PUT, DELETE]
  
  - name: club-service
    url: http://club-service:8081
    routes:
      - paths: [/v2/club]
        plugins:
          - name: jwt
          - name: rate-limiting
            config:
              minute: 100
          - name: cors
  
  - name: supplier-service
    url: http://supplier-service:8082
    routes:
      - paths: [/v2/supplier]
        plugins:
          - name: oauth2
          - name: rate-limiting
            config:
              minute: 200
  
  - name: marketplace-service
    url: http://marketplace-service:8083
    routes:
      - paths: [/v2/marketplace]
        plugins:
          - name: key-auth
          - name: rate-limiting
            config:
              minute: 500
  
  - name: pos-service
    url: http://pos-service:8084
    routes:
      - paths: [/v2/pos]
        plugins:
          - name: key-auth
          - name: rate-limiting
            config:
              minute: 1000

global_plugins:
  - name: correlation-id
    config:
      header_name: X-Request-ID
  - name: request-transformer
    config:
      add:
        headers:
          - X-Gateway-Version:2.0
```

### 9. Documentation Files

Create comprehensive documentation:

**docs/architecture.md:**
- System architecture diagram using Mermaid
- Service responsibilities table
- Communication patterns (sync vs async)
- Technology stack breakdown
- Deployment architecture

**docs/authentication.md:**
- Detailed explanation of JWT authentication
- API Key usage for services
- OAuth2 flow diagrams
- Code examples in TypeScript, Python, curl
- Token lifetime and refresh logic
- Security best practices

**docs/getting-started.md:**
- Prerequisites
- Account setup steps
- Generating API key
- Making first API call (with curl example)
- Installing SDKs (TypeScript, Python)
- Common errors and troubleshooting

**docs/contribution-guide.md:**
- How to add new endpoints (step-by-step)
- Coding standards for OpenAPI specs
- PR process and review checklist
- Testing requirements
- Documentation requirements

**docs/versioning-strategy.md:**
- URL-based versioning explained (/v2/, /v3/)
- What constitutes a breaking change
- Version support policy (N and N-1)
- Deprecation process (6 months notice)
- Migration guides template

**docs/examples/club-integration.md:**
Complete integration example showing:
1. Authentication
2. Fetching member loyalty points
3. Creating a booking
4. Error handling
Code examples in TypeScript and Python

### 10. Automation Scripts (tools/scripts/)

Create executable bash scripts:

**validate.sh:**
```bash
#!/bin/bash
set -e

echo "Installing Spectral..."
npm install -g @stoplight/spectral-cli

echo "Validating OpenAPI specifications..."
spectral lint "specs/**/*.yaml" --fail-severity warn

echo "✅ All specifications are valid!"
```

**generate-sdks.sh:**
```bash
#!/bin/bash
set -e

echo "Installing OpenAPI Generator..."
npm install -g @openapitools/openapi-generator-cli

SERVICES=("club" "supplier" "marketplace" "pos")

for service in "${SERVICES[@]}"; do
  echo "Generating TypeScript SDK for $service..."
  openapi-generator-cli generate \
    -i specs/$service/${service}-api.yaml \
    -g typescript-fetch \
    -o sdks/typescript/$service \
    --additional-properties=npmName=@jowi/${service}-api
  
  echo "Generating Python SDK for $service..."
  openapi-generator-cli generate \
    -i specs/$service/${service}-api.yaml \
    -g python \
    -o sdks/python/$service \
    --additional-properties=packageName=jowi_${service}_api
done

echo "✅ All SDKs generated successfully!"
```

**check-breaking-changes.sh:**
```bash
#!/bin/bash
set -e

if [ $# -lt 2 ]; then
  echo "Usage: $0 <old-spec.yaml> <new-spec.yaml>"
  exit 1
fi

OLD_SPEC=$1
NEW_SPEC=$2

echo "Checking for breaking changes..."
npx openapi-diff $OLD_SPEC $NEW_SPEC

if [ $? -eq 0 ]; then
  echo "✅ No breaking changes detected"
else
  echo "⚠️  Breaking changes detected!"
  exit 1
fi
```

**bundle-specs.sh:**
```bash
#!/bin/bash
set -e

echo "Bundling OpenAPI specifications..."

SERVICES=("club" "supplier" "marketplace" "pos")

mkdir -p dist

for service in "${SERVICES[@]}"; do
  echo "Bundling $service..."
  npx swagger-cli bundle specs/$service/${service}-api.yaml \
    -o dist/${service}-api-bundled.yaml \
    -t yaml
done

echo "✅ All specs bundled to dist/"
```

### 11. Package Configuration (package.json)

```json
{
  "name": "jowi_openapi",
  "version": "1.0.0",
  "description": "OpenAPI specifications for JOWI restaurant ecosystem",
  "scripts": {
    "validate": "./tools/scripts/validate.sh",
    "generate-sdks": "./tools/scripts/generate-sdks.sh",
    "check-breaking": "./tools/scripts/check-breaking-changes.sh",
    "bundle": "./tools/scripts/bundle-specs.sh",
    "docs:serve": "redoc-cli serve specs/club/club-api.yaml --watch",
    "docs:build": "npm run docs:build:club && npm run docs:build:supplier && npm run docs:build:marketplace && npm run docs:build:pos",
    "docs:build:club": "redoc-cli bundle specs/club/club-api.yaml -o docs/html/club.html",
    "docs:build:supplier": "redoc-cli bundle specs/supplier/supplier-api.yaml -o docs/html/supplier.html",
    "docs:build:marketplace": "redoc-cli bundle specs/marketplace/marketplace-api.yaml -o docs/html/marketplace.html",
    "docs:build:pos": "redoc-cli bundle specs/pos/pos-api.yaml -o docs/html/pos.html",
    "test": "npm run validate && npm run check-breaking"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/cloudcom-llc/jowi_openapi.git"
  },
  "keywords": [
    "openapi",
    "api",
    "restaurant",
    "jowi"
  ],
  "author": "JOWI Team",
  "license": "MIT",
  "devDependencies": {
    "@stoplight/spectral-cli": "^6.11.0",
    "@openapitools/openapi-generator-cli": "^2.7.0",
    "redoc-cli": "^0.13.21",
    "swagger-cli": "^4.0.4",
    "openapi-diff": "^0.27.0"
  }
}
```

### 12. Spectral Configuration (.spectral.yaml)

```yaml
extends: [[spectral:oas, all]]

rules:
  # Mandatory fields
  operation-operationId: error
  operation-tags: error
  operation-description: warn
  info-contact: error
  info-description: error
  
  # Best practices
  no-$ref-siblings: error
  oas3-api-servers: error
  oas3-examples-value-or-externalValue: warn
  oas3-server-trailing-slash: error
  oas3-unused-component: warn
  oas3-valid-media-example: warn
  oas3-valid-schema-example: warn
  
  # Custom JOWI rules
  jowi-auth-required:
    description: All operations must have security defined
    severity: error
    given: $.paths[*][*]
    then:
      field: security
      function: truthy
  
  jowi-error-responses:
    description: All operations must define error responses
    severity: warn
    given: $.paths[*][*].responses
    then:
      - field: "400"
        function: truthy
      - field: "401"
        function: truthy
      - field: "500"
        function: truthy
  
  jowi-examples-required:
    description: Request and response bodies should have examples
    severity: warn
    given: $.paths[*][*]..content..schema
    then:
      field: example
      function: truthy
```

### 13. GitHub Actions Workflows

**.github/workflows/validate.yml:**
```yaml
name: Validate OpenAPI Specs

on:
  pull_request:
    paths:
      - 'specs/**/*.yaml'
  push:
    branches: [main, develop]

jobs:
  validate:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        with:
          fetch-depth: 0
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Validate OpenAPI specs
        run: npm run validate
      
      - name: Check for breaking changes
        if: github.event_name == 'pull_request'
        run: |
          git fetch origin main
          CHANGED_FILES=$(git diff --name-only origin/main...HEAD | grep 'specs/.*\.yaml$' || true)
          if [ -n "$CHANGED_FILES" ]; then
            for file in $CHANGED_FILES; do
              if git show origin/main:$file > /tmp/old.yaml 2>/dev/null; then
                echo "Checking $file for breaking changes..."
                npm run check-breaking /tmp/old.yaml $file
              fi
            done
          fi
      
      - name: Generate SDKs
        run: npm run generate-sdks
      
      - name: Bundle specifications
        run: npm run bundle
      
      - name: Upload bundled specs
        uses: actions/upload-artifact@v3
        with:
          name: bundled-specs
          path: dist/
```

**.github/workflows/deploy-docs.yml:**
```yaml
name: Deploy Documentation

on:
  push:
    branches: [main]
    paths:
      - 'specs/**/*.yaml'
      - 'docs/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build documentation
        run: npm run docs:build
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs/html
          cname: api-docs.jowi.com
```

### 14. README Files

**Main README.md:**
```markdown
# JOWI OpenAPI Repository

Central OpenAPI specifications for the JOWI restaurant ecosystem.

## Overview

This repository contains OpenAPI 3.1.0 specifications for all JOWI services:
- **Club Service** - Membership and loyalty management
- **Supplier Service** - Supplier portal and order management
- **Marketplace Service** - Menu aggregation and ordering
- **POS Service** - Point-of-sale terminal synchronization

## Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation
```bash
git clone https://github.com/cloudcom-llc/jowi_openapi.git
cd jowi_openapi
npm install
```

### Validate Specifications
```bash
npm run validate
```

### View Documentation Locally
```bash
npm run docs:serve
# Open http://localhost:8080
```

### Generate SDKs
```bash
npm run generate-sdks
# SDKs available in sdks/ directory
```

## Repository Structure

```
jowi_openapi/
├── specs/          # OpenAPI specifications
│   ├── common/     # Shared components
│   ├── auth/       # Authentication service
│   ├── club/       # Club service
│   ├── supplier/   # Supplier service
│   ├── marketplace/# Marketplace service
│   └── pos/        # POS service
├── docs/           # Documentation
├── tools/          # Scripts and templates
├── gateway/        # API Gateway configuration
└── examples/       # Integration examples
```

## Documentation

- [Architecture Overview](docs/architecture.md)
- [Authentication Guide](docs/authentication.md)
- [Getting Started](docs/getting-started.md)
- [Contribution Guide](docs/contribution-guide.md)
- [Versioning Strategy](docs/versioning-strategy.md)

## API Documentation

Interactive API documentation:
- [Club API](https://api-docs.jowi.com/club.html)
- [Supplier API](https://api-docs.jowi.com/supplier.html)
- [Marketplace API](https://api-docs.jowi.com/marketplace.html)
- [POS API](https://api-docs.jowi.com/pos.html)

## SDKs

Auto-generated SDKs available:
- TypeScript: `npm install @jowi/club-api`
- Python: `pip install jowi-club-api`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Adding new endpoints
- Modifying existing specs
- Submitting pull requests

## Support

- Email: api-support@jowi.com
- Slack: #api-development
- Issues: [GitHub Issues](https://github.com/cloudcom-llc/jowi_openapi/issues)

## License

MIT License - see [LICENSE](LICENSE) file
```

**Per-service README.md template** (customize for each service):
```markdown
# {Service Name} API

## Overview
Brief description of service purpose and capabilities.

## Base URLs
- Production: `https://api.jowi.com/v2/{service}`
- Staging: `https://staging-api.jowi.com/v2/{service}`
- Local: `http://localhost:8080/v2/{service}`

## Authentication

This service uses **{Auth Method}**:

### Getting API Key
```bash
curl -X POST https://api.jowi.com/v2/auth/api-keys \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"name": "My App", "scopes": ["{service}:read", "{service}:write"]}'
```

### Using API Key
```bash
curl https://api.jowi.com/v2/{service}/{resource} \
  -H "X-API-Key: YOUR_API_KEY"
```

## Quick Start

### 1. List Resources
```bash
curl https://api.jowi.com/v2/{service}/{resources} \
  -H "X-API-Key: YOUR_KEY"
```

### 2. Create Resource
```bash
curl -X POST https://api.jowi.com/v2/{service}/{resources} \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example",
    "description": "Example description"
  }'
```

## Main Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/{resources}` | List all resources |
| POST | `/{resources}` | Create resource |
| GET | `/{resources}/{id}` | Get resource |
| PATCH | `/{resources}/{id}` | Update resource |
| DELETE | `/{resources}/{id}` | Delete resource |

## Rate Limits
- Standard: 100 requests/minute
- Premium: 1000 requests/minute

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Invalid or missing API key |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |

## Examples

See [examples/](../../examples/{service}/) for complete integration examples.

## Support
- Documentation: https://docs.jowi.com/{service}
- Email: api-support@jowi.com
```

### 15. Templates

**tools/templates/new-service-template.yaml:**
```yaml
openapi: 3.1.0
info:
  title: {Service Name} API
  version: 1.0.0
  description: API for {service description}
  contact:
    name: JOWI API Support
    email: api-support@jowi.com
    url: https://docs.jowi.com

servers:
  - url: https://api.jowi.com/v2/{service}
    description: Production
  - url: https://staging-api.jowi.com/v2/{service}
    description: Staging
  - url: http://localhost:8080/v2/{service}
    description: Local development

tags:
  - name: {Resource}
    description: Operations on {resources}

paths:
  /{resources}:
    get:
      summary: List {resources}
      description: Retrieve a paginated list of {resources}
      operationId: list{Resources}
      tags: [{Resource}]
      security:
        - BearerAuth: []
      parameters:
        - $ref: '../common/components.yaml#/components/parameters/Page'
        - $ref: '../common/components.yaml#/components/parameters/Limit'
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/{Resource}'
                  pagination:
                    $ref: '../common/components.yaml#/components/schemas/Pagination'
                  meta:
                    $ref: '../common/components.yaml#/components/schemas/Meta'
        '401':
          $ref: '../common/components.yaml#/components/responses/Unauthorized'
        '500':
          $ref: '../common/components.yaml#/components/responses/InternalServerError'
    
    post:
      summary: Create {resource}
      description: Create a new {resource}
      operationId: create{Resource}
      tags: [{Resource}]
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Create{Resource}'
      responses:
        '201':
          description: {Resource} created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    $ref: '#/components/schemas/{Resource}'
                  meta:
                    $ref: '../common/components.yaml#/components/schemas/Meta'
        '400':
          $ref: '../common/components.yaml#/components/responses/BadRequest'
        '401':
          $ref: '../common/components.yaml#/components/responses/Unauthorized'

components:
  securitySchemes:
    BearerAuth:
      $ref: '../common/components.yaml#/components/securitySchemes/BearerAuth'
  
  schemas:
    {Resource}:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        description:
          type: string
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
    
    Create{Resource}:
      type: object
      required:
        - name
      properties:
        name:
          type: string
        description:
          type: string
```

## Critical Requirements

### Must-Have Features

1. **All $ref references must use relative paths**
   - Example: `../common/components.yaml#/components/schemas/Meta`
   - Never use absolute paths or URLs

2. **Every endpoint must have security defined**
   - Use BearerAuth, ApiKeyAuth, or OAuth2
   - No endpoint should be publicly accessible without explicit decision

3. **All requests and responses must have examples**
   - Real-world data examples
   - Cover both success and error cases

4. **Use OpenAPI 3.1.0 specification**
   - Not 3.0.x or 2.0

5. **Follow RESTful conventions**
   - Use correct HTTP methods (GET, POST, PATCH, DELETE)
   - Use plural nouns for resources (/users, not /user)
   - Use kebab-case for paths (/user-profiles, not /userProfiles)

6. **Include comprehensive error responses**
   - 400, 401, 403, 404, 429, 500 for all endpoints
   - Reference common error response schemas

7. **Add clear descriptions**
   - Every field should have a description
   - Every endpoint should have summary and description

8. **Use semantic versioning**
   - API version in URL (/v2/)
   - Spec version in info.version

9. **Include tags for organization**
   - Group related endpoints with tags
   - Tags should match resource names

10. **Add operationId to all operations**
    - Used for SDK generation
    - Format: {verb}{Resource} (e.g., listMembers, createBooking)

### Code Quality Standards

- **No hardcoded values** - Use parameters and schemas
- **Consistent naming** - camelCase for properties, kebab-case for paths
- **Complete schemas** - All fields documented with type and description
- **Realistic examples** - Use actual business data, not "string" or "example"
- **Error handling** - Every endpoint defines error responses
- **Rate limits** - Document in descriptions or custom extensions

## Output Format

Generate complete, production-ready files including:

1. **All YAML specification files**
   - Valid OpenAPI 3.1.0 syntax
   - Complete schemas and examples
   - Proper $ref references

2. **All Markdown documentation**
   - Clear and comprehensive
   - Code examples in multiple languages
   - Diagrams using Mermaid

3. **All bash scripts**
   - Executable (chmod +x)
   - Error handling (set -e)
   - Clear echo messages

4. **Configuration files**
   - package.json with all scripts
   - .spectral.yaml with custom rules
   - .gitignore for node_modules, dist/

5. **GitHub Actions workflows**
   - Validate on PR
   - Deploy docs on merge
   - Generate SDKs automatically

6. **README files**
   - Main repo README
   - Per-service READMEs
   - Examples and tutorials

## Success Criteria

The generated repository should allow:

✅ **Immediate Use**
- Clone and run `npm install && npm run validate` successfully
- View docs locally with `npm run docs:serve`

✅ **Easy Extension**
- Add new endpoint in < 30 minutes
- Copy template, fill in details, validate

✅ **Automatic Workflows**
- CI validates all changes
- SDKs generated automatically
- Docs deployed on merge

✅ **Partner Integration**
- Partner can integrate in < 1 day using SDK
- Clear documentation and examples

✅ **Gateway Ready**
- Kong/Tyk can import specs directly
- Routes and plugins configured

## Additional Notes

### Priority Order
1. Common components (foundation)
2. Auth service (critical)
3. Club service (pilot)
4. Other services (can be added incrementally)

### Best Practices to Follow
- Keep schemas DRY (Don't Repeat Yourself)
- Use examples liberally
- Document rate limits
- Include security considerations
- Add deprecation warnings when needed

### What to Avoid
- Don't duplicate schemas - use $ref
- Don't hardcode URLs - use servers
- Don't skip validation - always run Spectral
- Don't forget examples - they're crucial for users
- Don't mix versions - stick to OpenAPI 3.1.0

## Final Checklist

Before considering the generation complete, verify:

- [ ] All directories created as specified
- [ ] All YAML files are valid OpenAPI 3.1.0
- [ ] All $ref references resolve correctly
- [ ] All scripts are executable and work
- [ ] All documentation is complete
- [ ] package.json scripts all work
- [ ] Spectral validation passes
- [ ] Examples are realistic and complete
- [ ] READMEs have all sections filled
- [ ] No TODOs or placeholders left

---

## Generation Instructions

Please generate the complete repository structure with all files as specified above. Create production-ready, well-documented code that follows OpenAPI best practices. Include helpful comments where appropriate for future maintainers.

Focus on:
1. Correctness (valid specs)
2. Completeness (all required files)
3. Consistency (naming, structure)
4. Clarity (documentation, examples)
5. Maintainability (templates, scripts)

The repository should be ready for immediate use by developers and serve as the foundation for JOWI's API ecosystem.