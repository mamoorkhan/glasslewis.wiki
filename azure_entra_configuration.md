# Azure Entra Configuration - Advanced Guide

Comprehensive guide for advanced Azure Entra External ID configuration, including custom policies, user flows, and enterprise-grade authentication features.

## 📋 Prerequisites

- **Azure subscription** with Azure Entra External ID tenant
- **Global Administrator** or **Application Administrator** privileges
- **Completed basic setup** from [Azure Setup Guide](Azure-Setup-Guide)
- **Understanding** of OAuth 2.0 and OpenID Connect protocols

---

## 🎯 Overview

This guide covers advanced Azure Entra External ID configurations beyond basic app registrations:

```mermaid
graph TB
    subgraph "Azure Entra External ID"
        A[User Flows] --> B[Custom Policies]
        B --> C[Branded Experience]
        C --> D[MFA & Conditional Access]
        D --> E[User Management]
        E --> F[Token Configuration]
        F --> G[API Protection]
    end
    
    subgraph "Integration Points"
        H[Angular SPA] --> A
        I[.NET Web API] --> G
        J[External IdPs] --> B
    end
```

---

## 🌊 User Flows Configuration

User flows define the authentication experience for your users.

### 1.1 Sign-up and Sign-in Flow

**Create User Flow:**
1. **Navigate to Azure Portal**
   - **Microsoft Entra External ID** → **User flows**
   - **New user flow** → **Sign up and sign in**

2. **Configure Basic Settings**
   ```
   Name: B2C_1_signupsignin
   Identity providers:
   ✅ Email signup
   ✅ Local accounts
   ✅ Social identity providers (optional)
   
   User attributes and token claims:
   ✅ Email Address (collect + return)
   ✅ Display Name (collect + return)
   ✅ Given Name (collect + return)
   ✅ Surname (collect + return)
   ✅ User's Object ID (return)
   ```

3. **Advanced Configuration**
   ```
   Session behavior:
   - Session timeout: 24 hours
   - Rolling session timeout: Enabled
   - Require re-authentication: 8 hours
   
   Password configuration:
   - Minimum length: 12 characters
   - Character sets: 3 of 4 (uppercase, lowercase, number, symbol)
   - Password expiry: 90 days
   ```

### 1.2 Profile Editing Flow

**Create Profile Edit Flow:**
```
Name: B2C_1_profileedit
Allow users to edit:
✅ Display Name
✅ Given Name
✅ Surname
✅ Job Title
❌ Email Address (keep immutable)
```

### 1.3 Password Reset Flow

**Create Password Reset Flow:**
```
Name: B2C_1_passwordreset
Verification method:
✅ Email verification
✅ SMS verification (optional)

Reset options:
✅ Self-service password reset
✅ Administrator reset
```

---

## 🎨 Custom Branding Configuration

### 2.1 Page Layout Customization

**Upload Custom HTML Templates:**

1. **Create HTML Template**
   ```html
   <!DOCTYPE html>
   <html>
   <head>
       <title>GlassLewis - Sign In</title>
       <meta charset="utf-8">
       <meta name="viewport" content="width=device-width, initial-scale=1.0">
       <link rel="stylesheet" type="text/css" href="https://your-cdn.com/styles.css">
   </head>
   <body>
       <div class="container">
           <div class="header">
               <img src="https://your-cdn.com/logo.png" alt="GlassLewis" class="logo">
               <h1>Welcome to GlassLewis Platform</h1>
           </div>
           <div id="api" data-name="Unified"></div>
           <div class="footer">
               <p>&copy; 2025 GlassLewis. All rights reserved.</p>
           </div>
       </div>
   </body>
   </html>
   ```

2. **Configure Page Layout**
   - **User flows** → **B2C_1_signupsignin** → **Page layouts**
   - **Unified sign-up or sign-in page** → **Use custom page content**
   - **Custom page URI**: `https://your-storage.blob.core.windows.net/templates/signin.html`

### 2.2 CSS Customization

**Create Custom Stylesheet:**
```css
/* GlassLewis Custom Theme */
:root {
    --primary-color: #0066cc;
    --secondary-color: #f8f9fa;
    --accent-color: #28a745;
    --error-color: #dc3545;
    --text-color: #333333;
}

.container {
    max-width: 400px;
    margin: 50px auto;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    background: white;
}

.header {
    text-align: center;
    margin-bottom: 30px;
}

.logo {
    max-width: 200px;
    height: auto;
    margin-bottom: 20px;
}

/* Override default B2C styles */
#api {
    background: transparent;
}

.entry-item {
    margin-bottom: 15px;
}

.entry-item input {
    width: 100%;
    padding: 12px;
    border: 2px solid #e1e5e9;
    border-radius: 4px;
    font-size: 16px;
}

.entry-item input:focus {
    border-color: var(--primary-color);
    outline: none;
    box-shadow: 0 0 0 3px rgba(0, 102, 204, 0.1);
}

.buttons button {
    background: var(--primary-color);
    color: white;
    border: none;
    padding: 12px 24px;
    border-radius: 4px;
    font-size: 16px;
    cursor: pointer;
    width: 100%;
}

.buttons button:hover {
    background: #0056b3;
}

.error {
    color: var(--error-color);
    font-size: 14px;
    margin-top: 5px;
}
```

### 2.3 Company Branding

**Configure Organization Branding:**
1. **Microsoft Entra ID** → **Company branding**
2. **Configure branding elements:**
   ```
   Sign-in page background image: 1920x1080px (max 300KB)
   Banner logo: 280x60px (max 10KB)
   Username hint: "Enter your email address"
   Sign-in page text: "Welcome to GlassLewis Platform"
   
   Advanced settings:
   ✅ Show option to remain signed in
   ✅ Show "Forgot my password" link
   ❌ Show "Create account" link (if using invitation-only)
   ```

---

## 🔐 Multi-Factor Authentication (MFA)

### 3.1 Conditional Access Policies

**Create MFA Policy:**
1. **Microsoft Entra ID** → **Security** → **Conditional Access**
2. **New policy** → **GlassLewis MFA Policy**

**Policy Configuration:**
```
Assignments:
Users: All users (or specific groups)
Cloud apps: GlassLewis API and Client apps
Conditions:
- Sign-in risk: Medium and high
- Device platforms: All platforms
- Locations: Exclude trusted locations

Access controls:
Grant: Require multi-factor authentication
Session: Sign-in frequency = 24 hours
```

### 3.2 MFA Methods Configuration

**Configure Available Methods:**
```
Microsoft Entra ID → Security → Authentication methods

Enabled methods:
✅ Microsoft Authenticator app
✅ SMS text message
✅ Voice call
❌ Email OTP (less secure)
❌ Hardware tokens (enterprise only)

Default method: Microsoft Authenticator app
Backup method: SMS text message
```

### 3.3 Custom MFA in User Flows

**Add MFA to User Flow:**
1. **User flows** → **B2C_1_signupsignin** → **Properties**
2. **Multifactor authentication**
   ```
   MFA enforcement: Conditional
   MFA method: 
   ✅ Email
   ✅ Phone (SMS/Call)
   
   Conditional MFA triggers:
   ✅ Always require MFA for new devices
   ✅ Require MFA for sign-in risk
   ✅ Require MFA from untrusted locations
   ```

---

## 👥 User Management & Provisioning

### 4.1 User Registration Policies

**Configure Registration Requirements:**
```
Microsoft Entra External ID → User flows → B2C_1_signupsignin

User attributes (required):
✅ Email Address
✅ Display Name
✅ Given Name
✅ Surname

Optional attributes:
✅ Job Title
✅ Department
✅ Company Name

Email verification:
✅ Require email verification before account creation
✅ Block disposable email domains
```

### 4.2 Invitation-Only Registration

**Restrict to Invited Users:**
1. **External Identities** → **User settings**
2. **Configure collaboration settings:**
   ```
   Guest invite settings:
   - Only admins and users in the Guest Inviter role can invite
   - Members can invite: No
   - Guests can invite: No
   
   Collaboration restrictions:
   - Allow invitations only to specified domains
   - Allowed domains: your-company.com, partner-company.com
   ```

3. **Create Invitation Flow:**
   ```powershell
   # PowerShell script for bulk invitations
   $users = Import-Csv "users.csv"
   foreach ($user in $users) {
       New-MgInvitation -InvitedUserEmailAddress $user.Email `
                       -InviteRedirectUrl "https://your-app.com" `
                       -SendInvitationMessage $true
   }
   ```

### 4.3 User Lifecycle Management

**Automated User Provisioning:**
```
Microsoft Entra ID → Enterprise applications → New application

Configuration:
✅ SCIM 2.0 endpoint for user provisioning
✅ Automatic user creation
✅ Automatic user updates
✅ Automatic user deactivation

Attribute mappings:
- Email → userPrincipalName
- DisplayName → displayName
- Department → department
- JobTitle → jobTitle
```

---

## 🎟️ Advanced Token Configuration

### 5.1 Custom Claims Configuration

**Add Custom Claims to Tokens:**
1. **App registrations** → **GlassLewis API** → **Token configuration**
2. **Add optional claim**

**ID Token Claims:**
```json
{
  "name": "Display Name",
  "email": "user@company.com",
  "given_name": "John",
  "family_name": "Doe",
  "oid": "user-object-id",
  "tid": "tenant-id",
  "roles": ["User", "CompanyAdmin"],
  "department": "Finance",
  "job_title": "Senior Analyst"
}
```

**Access Token Claims:**
```json
{
  "aud": "api://glasslewis-api",
  "iss": "https://your-tenant.ciamlogin.com/",
  "scp": "Company.Read Company.ReadWrite",
  "roles": ["User"],
  "department": "Finance",
  "cost_center": "CC-001"
}
```

### 5.2 Claims Transformation

**Transform Claims with Custom Policies:**
```xml
<!-- Custom policy for claims transformation -->
<ClaimsTransformation Id="CreateRolesClaim" TransformationMethod="CreateStringClaim">
  <InputParameters>
    <InputParameter Id="value" DataType="string" Value="User" />
  </InputParameters>
  <OutputClaims>
    <OutputClaim ClaimTypeReferenceId="roles" />
  </OutputClaims>
</ClaimsTransformation>

<ClaimsTransformation Id="AddDepartmentFromExtension" TransformationMethod="GetClaimFromJson">
  <InputClaims>
    <InputClaim ClaimTypeReferenceId="extension_Department" />
  </InputClaims>
  <OutputClaims>
    <OutputClaim ClaimTypeReferenceId="department" />
  </OutputClaims>
</ClaimsTransformation>
```

### 5.3 Token Lifetime Configuration

**Configure Token Lifetimes:**
```
Microsoft Entra ID → App registrations → GlassLewis API → Token configuration

Access token lifetime: 1 hour
ID token lifetime: 1 hour
Refresh token lifetime: 14 days
Refresh token sliding window: 90 days

Single sign-on session:
Maximum session age: 24 hours
Require re-authentication: 8 hours
```

---

## 🔒 API Protection & Scopes

### 6.1 Advanced Scope Configuration

**Define Granular API Scopes:**
```
App registrations → GlassLewis API → Expose an API

Scopes:
- Company.Read: Read company information
- Company.Write: Create and update companies
- Company.Delete: Delete companies
- User.Read: Read user profile
- User.Write: Update user profile
- Analytics.Read: Access analytics data
- Admin.Full: Full administrative access

Scope combinations:
- Standard User: Company.Read, User.Read, User.Write
- Power User: Company.Read, Company.Write, User.Read, User.Write
- Administrator: All scopes
```

### 6.2 Application Roles

**Configure Application Roles:**
```json
// App registration manifest
"appRoles": [
  {
    "allowedMemberTypes": ["User"],
    "displayName": "Company Administrator",
    "id": "admin-role-guid",
    "isEnabled": true,
    "description": "Full access to company management",
    "value": "CompanyAdmin"
  },
  {
    "allowedMemberTypes": ["User"],
    "displayName": "Analyst",
    "id": "analyst-role-guid",
    "isEnabled": true,
    "description": "Read-only access to company data",
    "value": "Analyst"
  },
  {
    "allowedMemberTypes": ["User"],
    "displayName": "Standard User",
    "id": "user-role-guid",
    "isEnabled": true,
    "description": "Basic user access",
    "value": "User"
  }
]
```

### 6.3 Conditional API Access

**Implement Conditional Access for APIs:**
```csharp
// API: Role-based authorization
[Authorize(Roles = "CompanyAdmin")]
[HttpDelete("api/v1/companies/{id}")]
public async Task<IActionResult> DeleteCompany(Guid id)
{
    // Only company administrators can delete companies
}

[Authorize(Policy = "RequireAnalystOrHigher")]
[HttpGet("api/v1/analytics")]
public async Task<IActionResult> GetAnalytics()
{
    // Require Analyst role or higher
}

// Program.cs: Policy configuration
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("RequireAnalystOrHigher", policy =>
        policy.RequireAssertion(context =>
            context.User.IsInRole("Analyst") ||
            context.User.IsInRole("CompanyAdmin")));
});
```

---

## 🌐 External Identity Providers

### 7.1 Azure AD Integration (B2B)

**Configure Azure AD as External IdP:**
1. **External Identities** → **All identity providers** → **New Azure Active Directory**
2. **Configuration:**
   ```
   Name: Partner Organization Azure AD
   Client ID: partner-app-registration-id
   Client Secret: partner-client-secret
   Tenant: partner-tenant.onmicrosoft.com
   
   Claims mapping:
   - Email → email
   - Name → name
   - Given name → given_name
   - Surname → family_name
   ```

### 7.2 Google Workspace Integration

**Configure Google as IdP:**
```
External Identities → All identity providers → New Google

Configuration:
Client ID: your-google-client-id.apps.googleusercontent.com
Client Secret: google-client-secret

Authorized domains:
- your-company.com
- partner-company.com

Claims mapping:
- Email → email
- Name → name
- Picture → picture
```

### 7.3 SAML Enterprise Integration

**Configure SAML 2.0 IdP:**
```xml
<!-- SAML Configuration -->
<EntityDescriptor xmlns="urn:oasis:names:tc:SAML:2.0:metadata">
  <SPSSODescriptor>
    <AssertionConsumerService
      Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
      Location="https://your-tenant.ciamlogin.com/your-tenant.onmicrosoft.com/B2C_1_signupsignin/samlp/sso/assertionconsumer"
      index="0" isDefault="true" />
  </SPSSODescriptor>
</EntityDescriptor>
```

---

## 📊 Monitoring & Analytics

### 8.1 Azure AD Sign-in Logs

**Configure Sign-in Monitoring:**
```
Microsoft Entra ID → Monitoring → Sign-in logs

Filters to monitor:
- Application: GlassLewis API and Client
- Status: Failures and interruptions
- User risk: High and medium
- Sign-in risk: High and medium

Alerts:
✅ Failed sign-in attempts > 10 in 5 minutes
✅ Sign-ins from new countries
✅ Multiple failed MFA attempts
✅ Impossible travel scenarios
```

### 8.2 Application Insights Integration

**Connect Azure AD with Application Insights:**
```csharp
// API: Custom telemetry
public class AuthenticationTelemetryMiddleware
{
    private readonly TelemetryClient _telemetryClient;
    
    public async Task InvokeAsync(HttpContext context)
    {
        if (context.User.Identity.IsAuthenticated)
        {
            _telemetryClient.TrackEvent("UserAuthenticated", new Dictionary<string, string>
            {
                ["UserId"] = context.User.FindFirst("oid")?.Value,
                ["UserEmail"] = context.User.FindFirst("email")?.Value,
                ["Roles"] = string.Join(",", context.User.FindAll("roles").Select(c => c.Value)),
                ["Department"] = context.User.FindFirst("department")?.Value
            });
        }
        
        await _next(context);
    }
}
```

### 8.3 Custom Analytics Dashboard

**Create Power BI Dashboard:**
```sql
-- KQL queries for Azure AD analytics
SigninLogs
| where AppDisplayName == "GlassLewis"
| where TimeGenerated >= ago(30d)
| summarize 
    TotalSignIns = count(),
    UniqueUsers = dcount(UserPrincipalName),
    FailedSignIns = countif(ResultType != 0)
    by bin(TimeGenerated, 1d)
| order by TimeGenerated desc
```

---

## 🚨 Security Best Practices

### 9.1 Security Monitoring

**Configure Security Alerts:**
```
Microsoft Entra ID → Security → Identity Protection

Risk policies:
✅ User risk policy: High risk = Block/Require password change
✅ Sign-in risk policy: Medium/High = Require MFA
✅ MFA registration policy: Require for all users

Investigation alerts:
✅ Leaked credentials detected
✅ Sign-ins from anonymous IP addresses
✅ Impossible travel to atypical locations
✅ Sign-ins from unfamiliar locations
```

### 9.2 Access Reviews

**Implement Regular Access Reviews:**
```
Microsoft Entra ID → Identity Governance → Access reviews

Review configuration:
- Review frequency: Quarterly
- Reviewers: Department managers + IT admins
- Scope: All users with application access
- Auto-apply results: Remove access if not reviewed

Review questions:
1. Does this user still require access?
2. Are the assigned roles appropriate?
3. Should MFA requirements be adjusted?
```

### 9.3 Emergency Access Accounts

**Configure Break-Glass Accounts:**
```
Emergency access configuration:
- Account 1: emergency-admin-1@yourdomain.com
- Account 2: emergency-admin-2@yourdomain.com

Security settings:
✅ Exclude from all Conditional Access policies
✅ Exclude from MFA requirements
✅ Use strong, randomly generated passwords
✅ Store credentials in physical safe
✅ Monitor usage with alerts
```

---

## 🔧 Troubleshooting Advanced Scenarios

### 10.1 Custom Policy Debugging

**Debug Custom Policies:**
```xml
<!-- Enable detailed logging -->
<TechnicalProfile Id="JourneyInsights">
  <DisplayName>Journey Insights</DisplayName>
  <Protocol Name="Proprietary" Handler="Web.TPEngine.Providers.AzureApplicationInsightsProvider" />
  <Metadata>
    <Item Key="InstrumentationKey">your-app-insights-key</Item>
    <Item Key="DeveloperMode">true</Item>
    <Item Key="DisableTelemetry">false</Item>
  </Metadata>
</TechnicalProfile>
```

**Common Issues:**
- **Policy validation errors**: Check XML syntax and references
- **Claims not appearing**: Verify claims transformation logic
- **Custom attributes missing**: Check extension app registration

### 10.2 Token Validation Issues

**Debug Token Problems:**
```bash
# Decode and validate tokens
curl -X POST "https://your-tenant.ciamlogin.com/your-tenant.onmicrosoft.com/B2C_1_signupsignin/oauth2/v2.0/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code&client_id=your-client-id&code=auth-code&redirect_uri=your-redirect-uri"

# Validate token at jwt.io
# Check claims in Application Insights
```

### 10.3 Performance Optimization

**Optimize Authentication Performance:**
```
Configuration optimizations:
✅ Enable token caching in applications
✅ Use appropriate token lifetimes
✅ Implement proper retry logic
✅ Monitor authentication latency

Monitoring queries:
- Average authentication time
- Token refresh frequency
- Failed authentication patterns
```

---

## 📚 Additional Resources

### Microsoft Documentation
- **[Azure AD B2C Custom Policies](https://docs.microsoft.com/en-us/azure/active-directory-b2c/custom-policy-overview)**
- **[Identity Protection Documentation](https://docs.microsoft.com/en-us/azure/active-directory/identity-protection/)**
- **[Conditional Access Best Practices](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/)**

### Related Wiki Pages
- **[Azure Setup Guide](azure_setup_guide)** - Complete app registration setup
- **[Local Development Setup](local_development_setup)** - Development environment configuration
- **[Common Issues](common_issues)** - FAQ and general troubleshooting

### External Tools
- **[JWT.io](https://jwt.io)** - Token debugging and validation
- **[Azure AD B2C Community Samples](https://github.com/Azure-Samples/active-directory-b2c-custom-policy-starterpack)**
- **[Microsoft Identity Platform Samples](https://github.com/AzureAD/microsoft-authentication-library-for-js)**