# CI/CD Pipeline Guide

This comprehensive guide explains the GlassLewis Platform's CI/CD pipeline architecture, workflows, and deployment strategies.

## 📋 Table of Contents

- [Pipeline Architecture](#-pipeline-architecture)
- [Workflow Files Overview](#-workflow-files-overview)
- [Deployment Strategies](#-deployment-strategies)
- [Environment Configuration](#-environment-configuration)
- [Pipeline Triggers](#-pipeline-triggers)
- [Security & Secrets](#-security--secrets)
- [Troubleshooting](#-troubleshooting)
- [Best Practices](#-best-practices)

## 🏗️ Pipeline Architecture

Our CI/CD pipeline is built on **GitHub Actions** with a modular, reusable workflow design that promotes consistency and maintainability across all environments.

### Core Principles

- **🔄 Reusable Workflows**: Common tasks are extracted into reusable workflows to avoid duplication
- **🛡️ Progressive Deployment**: Strict environment progression prevents untested code from reaching production
- **🧪 Quality Gates**: Automated testing at multiple levels ensures code quality
- **📦 Infrastructure as Code**: All infrastructure is version-controlled and automated
- **🔐 Security First**: Proper secret management and environment protection

### Pipeline Flow Diagram

```mermaid
graph TB
    subgraph "Triggers"
        T1[Push to main]
        T2[Create tag v*]
        T3[GitHub Release]
        T4[Manual Dispatch]
    end
    
    subgraph "Build Stage"
        B1[Build Angular Client]
        B2[Build .NET API]
        B3[Run Unit Tests]
        B4[Run Integration Tests]
        B5[Create Artifacts]
    end
    
    subgraph "Environment Deployment"
        E1[Deploy Infrastructure]
        E2[Run DB Migrations]
        E3[Deploy Applications]
        E4[Post-Deploy Tests]
    end
    
    subgraph "Environments"
        ENV1[Development]
        ENV2[QA]
        ENV3[Staging]
        ENV4[Pre-Production]
        ENV5[Production]
    end
    
    T2 --> B1
    T3 --> B1
    T1 --> B1
    T4 --> B1
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    
    B5 --> E1
    E1 --> E2
    E2 --> E3
    E3 --> E4
    
    E4 --> ENV1
    ENV1 --> ENV2
    ENV2 --> ENV3
    ENV3 --> ENV4
    ENV4 --> ENV5
    
    style ENV5 fill:#ff6b6b,stroke:#ff5252,color:#fff
    style ENV4 fill:#ffa726,stroke:#ff9800,color:#fff
    style ENV3 fill:#ffee58,stroke:#ffeb3b,color:#000
    style ENV2 fill:#66bb6a,stroke:#4caf50,color:#fff
    style ENV1 fill:#42a5f5,stroke:#2196f3,color:#fff
```

## 📁 Workflow Files Overview

### Primary Workflows

#### 1. `main.yaml` - Main CI Pipeline
**Purpose**: Primary orchestration workflow that coordinates the entire build and deployment process.

**Triggers**:
- Push to `main` branch (build and test only)
- Tags matching `v*` pattern (full deployment pipeline)
- GitHub releases (full deployment pipeline)
- Manual workflow dispatch

**Key Features**:
- Builds and tests all projects
- Creates deployment artifacts
- Triggers progressive environment deployments
- Only deploys on official releases (tags/releases)

```yaml
# Example trigger conditions
on:
  push:
    branches: [main]
    tags: ['v*']
  release:
    types: [published]
  workflow_dispatch:
```

#### 2. `release.yml` - Release Management
**Purpose**: Handles deployment of specific releases to chosen environments.

**Use Cases**:
- Deploying hotfixes to specific environments
- Rolling back to previous versions
- Manual deployment control

### Reusable Workflows

#### 3. `build-and-test.yml` - Build & Test Pipeline
**Purpose**: Comprehensive build and test process for both frontend and backend.

**Components**:
- **Angular Build Job**:
  - Node.js 22 setup
  - npm install dependencies
  - ESLint code quality checks
  - Jest unit tests with coverage
  - Production build generation
  - Artifact upload

- **,NET Build Job**:
  - .NET 8 SDK setup
  - NuGet package restoration
  - Solution compilation
  - Unit and integration test execution
  - Code coverage collection
  - API publication
  - Artifact upload

**Artifacts Created**:
```
📦 angular-build/          # Angular production build
📦 dotnet-api/            # .NET API published files
📦 test-results/          # Test results and coverage
```

#### 4. `deploy-infrastructure.yml` - Infrastructure Deployment
**Purpose**: Deploys and manages Azure infrastructure using Bicep templates.

**Process**:
1. Azure CLI authentication
2. Resource group creation/verification
3. Bicep template deployment
4. Output extraction for downstream jobs

**Infrastructure Components**:
- Azure App Service (API hosting)
- Azure Static Web Apps (Angular hosting)
- Azure SQL Database
- Application Insights (monitoring)
- Key Vault (secrets management)

#### 5. `run-migrations.yml` - Database Management
**Purpose**: Handles Entity Framework Core database migrations.

**Process**:
1. Retrieve database connection string from Azure
2. Install EF Core tools
3. Build solution
4. Execute `dotnet ef database update`
5. Verify database connectivity

**Safety Features**:
- Automatic rollback on failure
- Connection string validation
- Verbose logging for troubleshooting

#### 6. `deploy-applications.yml` - Application Deployment
**Purpose**: Deploys both Angular and .NET applications to Azure.

**Angular Deployment**:
- Downloads build artifacts
- Retrieves Static Web App deployment token
- Deploys using `Azure/static-web-apps-deploy` action
- Configures routing and environment settings

**.NET API Deployment**:
- Downloads published API artifacts
- Creates deployment package
- Deploys to Azure App Service using Azure CLI
- Configures application settings

**Post-Deployment Verification**:
- Health endpoint checks
- Basic connectivity tests

#### 7. `run-post-deployment-tests.yml` - Quality Assurance
**Purpose**: Executes comprehensive testing after deployment.

**Test Categories**:
- **System Tests**: API integration and functionality tests
- **UI Tests**: End-to-end browser automation tests using Playwright
- **Performance Tests**: Basic load and response time validation

#### 8. `deploy-to-environment.yml` - Environment Orchestrator
**Purpose**: Orchestrates complete deployment to a specific environment.

**Workflow Steps**:
1. Infrastructure deployment
2. Database migrations (optional)
3. Application deployment
4. Post-deployment testing (optional)

**Input Parameters**:
```yaml
inputs:
  environment: string         # Target environment
  artifact_name: string      # Artifact identifier
  artifact_version: string   # Version to deploy
  skip_tests: boolean        # Skip post-deployment tests
  skip_migrations: boolean   # Skip database migrations
```

## 🚀 Deployment Strategies

### Progressive Deployment Model

Our pipeline implements a **progressive deployment strategy** that ensures code quality and system stability through incremental rollouts.

#### Environment Progression Rules

| Environment | Deployment Trigger | Approval Required | Test Requirements |
|-------------|-------------------|-------------------|-------------------|
| **Development** | Automatic on tag/release | ❌ No | Unit + Integration |
| **QA** | After dev success | ❌ No | + System Tests |
| **Staging** | After QA success | ❌ No | + UI Tests |
| **Pre-Production** | After staging success | ❌ No | + Performance Tests |
| **Production** | After preprod success | ✅ Manual | All tests + Approval |

#### Deployment Conditions

```yaml
# Example: QA deploys only after dev succeeds
deploy-qa:
  needs: [deploy-dev]
  if: |
    (startsWith(github.ref, 'refs/tags/') || github.event_name == 'release') && 
    needs.deploy-dev.result == 'success'
```

### Release Versioning

We use **semantic versioning** with Git tags to trigger deployments:

- `v1.0.0` - Major release (breaking changes)
- `v1.1.0` - Minor release (new features)
- `v1.1.1` - Patch release (bug fixes)
- `v1.2.0-beta.1` - Pre-release versions

## 🌍 Environment Configuration

### Environment Variables

Each environment maintains its own configuration through GitHub environment secrets:

#### Required Secrets

| Secret | Description | Example |
|--------|-------------|---------|
| `AZURE_CREDENTIALS` | Service principal for Azure access | JSON object with clientId, secret, etc. |
| `API_CLIENT_ID` | Azure AD API app registration ID | `12345678-1234-1234-1234-123456789012` |
| `CLIENT_APP_ID` | Azure AD client app registration ID | `87654321-4321-4321-4321-210987654321` |
| `TENANT_ID` | Azure AD tenant identifier | `abcdef12-3456-7890-abcd-ef1234567890` |

#### Environment-Specific Parameters

**Development**:
```yaml
environment: dev
location: northeurope
sku: B1                    # Basic tier for cost optimization
database_sku: Basic        # Minimal database tier
```

**Production**:
```yaml
environment: prod
location: northeurope
sku: P1V3                  # Premium tier for performance
database_sku: S2           # Standard tier with better performance
backup_retention: 35       # Extended backup retention
```

### Infrastructure Parameterization

Infrastructure configurations are stored in Bicep parameter files:

```
infra/
├── main.bicep                 # Main infrastructure template
└── params/
    ├── dev.bicepparam        # Development parameters
    ├── qa.bicepparam         # QA parameters
    ├── staging.bicepparam    # Staging parameters
    ├── preprod.bicepparam    # Pre-production parameters
    └── prod.bicepparam       # Production parameters
```

## 🔗 Pipeline Triggers

### Automatic Triggers

#### 1. **Push to Main Branch**
```yaml
on:
  push:
    branches: [main]
```
**Action**: Build and test only, no deployment
**Purpose**: Validate code changes before release

#### 2. **Tag Creation**
```yaml
on:
  push:
    tags: ['v*']
```
**Action**: Full deployment pipeline (dev → prod)
**Purpose**: Deploy versioned releases

#### 3. **GitHub Release**
```yaml
on:
  release:
    types: [published]
```
**Action**: Full deployment pipeline
**Purpose**: Deploy official releases with release notes

### Manual Triggers

#### 1. **Workflow Dispatch**
```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [dev, qa, staging, preprod, prod]
      artifact_name:
        required: true
      # ... other inputs
```
**Purpose**: Manual deployment control for specific scenarios

### Trigger Decision Matrix

| Scenario | Trigger Type | Deployment Scope | Use Case |
|----------|--------------|------------------|----------|
| Feature development | Push to main | Build/test only | Code validation |
| Release preparation | Create tag `v*` | Full pipeline | Official releases |
| Hotfix deployment | Manual dispatch | Specific environment | Emergency fixes |
| Rollback requirement | Manual dispatch | Specific environment | Issue resolution |

## 🔐 Security & Secrets

### Secret Management Strategy

#### GitHub Environment Secrets
- **Environment Protection**: Each environment has its own secret scope
- **Approval Requirements**: Production requires manual approval
- **Secret Rotation**: Automated rotation where possible

### Access Control

#### Service Principal Permissions
```json
{
  "subscription": {
    "role": "Contributor",
    "scope": "/subscriptions/{subscription-id}"
  },
  "resourceGroups": {
    "role": "Owner",
    "scope": "/subscriptions/{subscription-id}/resourceGroups/rg-glasslewis-*"
  }
}
```

#### Environment Protection Rules
- **Development**: No restrictions
- **QA/Staging**: Team lead approval
- **Pre-Production**: Senior dev approval  
- **Production**: Multiple approvals + timing restrictions

## 🔧 Troubleshooting

### Common Pipeline Issues

#### 1. **Authentication Failures**
**Symptoms**:
```bash
Error: Failed to authenticate with Azure
```

**Solutions**:
- Verify `AZURE_CREDENTIALS` secret format
- Check service principal permissions
- Ensure subscription access

#### 2. **Database Migration Failures**
**Symptoms**:
```bash
Error: Unable to create connection to database
```

**Solutions**:
- Verify connection string format
- Check database server firewall rules
- Ensure migration order dependencies

#### 3. **Static Web App Deployment Issues**
**Symptoms**:
```bash
Error: Failed to upload files to static web app
```

**Solutions**:
- Verify deployment token
- Check file path configurations
- Ensure build output directory exists

### Debug Strategies

#### 1. **Enable Verbose Logging**
```yaml
- name: Debug step
  run: |
    echo "Debug information:"
    env | sort
    ls -la
  env:
    RUNNER_DEBUG: 1
```

#### 2. **Artifact Inspection**
```yaml
- name: List artifacts
  run: |
    echo "Checking artifact contents:"
    find ./artifact-directory -type f | head -20
```

#### 3. **Connection Testing**
```yaml
- name: Test connectivity
  run: |
    curl -v https://${{ inputs.environment }}.api.glasslewis.mamoorkhan.com/health
```

### Pipeline Monitoring

#### GitHub Actions Monitoring
- **Workflow Run History**: Track success/failure patterns
- **Step Duration Analysis**: Identify performance bottlenecks  
- **Resource Usage**: Monitor runner costs and efficiency

#### Azure Application Insights
- **Deployment Metrics**: Track deployment frequency and success rates
- **Application Performance**: Monitor post-deployment application health
- **Custom Events**: Track business-specific deployment events

## 📋 Best Practices

### Development Workflow

#### 1. **Feature Branch Strategy**
```bash
# Create feature branch
git checkout -b feature/new-functionality

# Work on feature with regular commits
git add .
git commit -m "feat: add new functionality"

# Push and create PR
git push origin feature/new-functionality
# Create PR targeting main branch
```

#### 2. **Release Process**
```bash
# Create release branch
git checkout -b release/v1.2.0

# Update version numbers, changelog
# Test thoroughly

# Create tag
git tag v1.2.0
git push origin v1.2.0

# This triggers full deployment pipeline
```

### Pipeline Optimization

#### 1. **Artifact Efficiency**
- Use specific file patterns for artifacts
- Set appropriate retention periods
- Compress large artifacts

#### 2. **Parallel Execution**
```yaml
jobs:
  test-frontend:
    runs-on: ubuntu-latest
    # Frontend tests
    
  test-backend:
    runs-on: ubuntu-latest  
    # Backend tests
    
  deploy:
    needs: [test-frontend, test-backend]
    # Deploy only after both test jobs succeed
```

#### 3. **Cache Optimization**
```yaml
- name: Cache node_modules
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### Security Best Practices

#### 1. **Secret Management**
- Never hardcode secrets in workflows
- Use environment-specific secrets
- Rotate secrets regularly
- Monitor secret access

#### 2. **Principle of Least Privilege**
- Grant minimal required permissions
- Use environment-specific service principals
- Regularly audit access permissions

#### 3. **Dependency Security**
```yaml
- name: Security audit
  run: |
    npm audit --audit-level moderate
    dotnet list package --vulnerable
```

### Monitoring and Alerting

#### 1. **Pipeline Notifications**
```yaml
- name: Notify on failure
  if: failure()
  uses: 8398a7/action-slack@v3
  with:
    status: failure
    text: "Pipeline failed in ${{ github.workflow }}"
```

#### 2. **Performance Monitoring**
- Track deployment duration trends
- Monitor resource consumption
- Alert on unusual patterns

### Deployment Rollback Strategy

#### 1. **Automated Rollback Triggers**
- Health check failures
- Error rate thresholds
- Performance degradation

#### 2. **Manual Rollback Process**
```bash
# Deploy previous version
gh workflow run release.yml \
  -f environment=prod \
  -f release_tag=v1.1.9
```

## 📚 Additional Resources

### Documentation Links
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Azure Bicep Documentation](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/)
- [Entity Framework Migrations](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/)

### Internal Resources
- **[Azure Setup Guide](azure_setup_guide)** - Complete Azure Entra External ID and app registration setup
- **[Authentication Troubleshooting](authentication_troubleshooting)** - Detailed solutions for common auth issues
- **[Common Issues FAQ](common_issues)** - Quick answers to frequently encountered problems

---

*Last updated: June 2025*
*For questions or issues with the CI/CD pipeline, please contact the DevOps team or create an issue in the repository.*