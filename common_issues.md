# Common Issues FAQ

Frequently asked questions and solutions for common problems with the GlassLewis Platform.

## 🔍 Quick Search Guide

**Use Ctrl+F to search for your specific error message or issue type:**

- **Authentication Issues**: `AADSTS`, `401`, `403`, `login`, `token`
- **CORS Issues**: `CORS`, `Access-Control`, `preflight`
- **Build Issues**: `build`, `compile`, `restore`, `package`
- **Database Issues**: `database`, `connection`, `migration`, `EF`
- **Deployment Issues**: `deploy`, `Azure`, `GitHub Actions`
- **Performance Issues**: `slow`, `timeout`, `memory`, `CPU`

---

## 🔐 Authentication & Authorization

### Q: Getting "AADSTS50011: Reply URL mismatch" error

**A:** This means your redirect URI doesn't match what's registered in Azure.

**Solution:**
1. Check your Angular environment configuration:
   ```typescript
   // environment.ts
   msalConfig: {
     auth: {
       redirectUri: 'http://localhost:4200' // Must exactly match Azure
     }
   }
   ```

2. Verify Azure app registration:
   - Azure Portal → App registrations → Your client app → Authentication
   - Ensure redirect URI exactly matches (case-sensitive)
   - Include both `http://localhost:4200` and `http://localhost:4200/`

**Common mistakes:**
- Missing trailing slash: `http://localhost:4200` vs `http://localhost:4200/`
- HTTP vs HTTPS mismatch
- Wrong port number

---

### Q: Authentication works but API calls return 401 Unauthorized

**A:** This is usually a token audience or scope issue.

**Solution:**
1. Check your API configuration:
   ```json
   // appsettings.json
   {
     "AzureAd": {
       "ClientId": "your-api-client-id", // NOT the client app ID
       "Authority": "https://your-tenant.ciamlogin.com/"
     }
   }
   ```

2. Verify Angular is requesting correct scopes:
   ```typescript
   // environment.ts
   apiConfig: {
     scopes: ['api://your-api-client-id/Company.Read'], // Use API client ID
     uri: 'https://localhost:5001/api/v1/'
   }
   ```

3. Debug token claims:
   - Use [jwt.io](https://jwt.io) to decode your access token
   - Check `aud` (audience) claim matches your API client ID
   - Check `scp` (scope) claim includes required permissions

---

### Q: "AADSTS65001: User or administrator has not consented" error

**A:** Admin consent hasn't been granted for API permissions.

**Solution:**
1. Go to Azure Portal → App registrations → Your client app → API permissions
2. Click "Grant admin consent for [Your Organization]"
3. Verify all permissions show green checkmarks
4. If still failing, try these steps:
   ```bash
   # Clear browser cache and cookies
   # Open incognito/private window
   # Try authentication again
   ```

---

### Q: Authentication works locally but fails in production

**A:** Production URLs not configured in Azure app registrations.

**Solution:**
1. Update client app registration redirect URIs:
   ```
   Add: https://your-production-domain.com
   Add: https://your-production-domain.com/auth/callback
   ```

2. Update CORS configuration in API:
   ```csharp
   // Program.cs
   app.UseCors(policy => 
       policy.WithOrigins("https://your-production-domain.com")
             .AllowAnyMethod()
             .AllowAnyHeader()
             .AllowCredentials());
   ```

3. Update Angular production environment:
   ```typescript
   // environment.prod.ts
   export const environment = {
     msalConfig: {
       auth: {
         redirectUri: 'https://your-production-domain.com'
       }
     }
   };
   ```

---

## 🌐 CORS Issues

### Q: Getting CORS errors when calling API from Angular

**A:** CORS policy not configured correctly for your frontend domain.

**Solution:**
1. Check API CORS configuration:
   ```csharp
   // Program.cs
   builder.Services.AddCors(options =>
   {
       options.AddPolicy("AllowedOrigins", policy =>
       {
           policy.WithOrigins(
               "http://localhost:4200",        // Local development
               "https://your-app.azurestaticapps.net" // Production
           )
           .AllowAnyMethod()
           .AllowAnyHeader()
           .AllowCredentials();
       });
   });
   
   app.UseCors("AllowedOrigins");
   ```

2. Verify CORS middleware order:
   ```csharp
   // Correct order in Program.cs
   app.UseRouting();
   app.UseCors("AllowedOrigins");  // Before authentication
   app.UseAuthentication();
   app.UseAuthorization();
   app.MapControllers();
   ```

3. Check for multiple CORS configurations:
   ```bash
   # Search for multiple CORS configurations
   grep -r "UseCors\|AddCors" src/
   ```

---

### Q: CORS preflight request failing

**A:** API not handling OPTIONS requests correctly.

**Solution:**
1. Ensure CORS policy allows all methods:
   ```csharp
   policy.AllowAnyMethod()  // Includes OPTIONS
   ```

2. Check if authentication is blocking preflight:
   ```csharp
   // Don't require auth on OPTIONS requests
   app.UseWhen(context => context.Request.Method != "OPTIONS", 
       app => app.UseAuthentication());
   ```

3. Test preflight manually:
   ```bash
   curl -X OPTIONS \
     -H "Origin: http://localhost:4200" \
     -H "Access-Control-Request-Method: GET" \
     -H "Access-Control-Request-Headers: Authorization" \
     https://localhost:5001/api/v1/companies
   ```

---

## 🏗️ Build & Compilation Issues

### Q: "dotnet command not found" error

**A:** .NET SDK not installed or not in PATH.

**Solution:**
1. **Windows:**
   ```powershell
   winget install Microsoft.DotNet.SDK.8
   # Or download from https://dotnet.microsoft.com/download
   ```

2. **macOS:**
   ```bash
   brew install --cask dotnet-sdk
   ```

3. **Linux:**
   ```bash
   wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb
   sudo dpkg -i packages-microsoft-prod.deb
   sudo apt-get update
   sudo apt-get install -y dotnet-sdk-8.0
   ```

4. **Verify installation:**
   ```bash
   dotnet --version  # Should show 8.0.x
   ```

---

### Q: "ng command not found" error

**A:** Angular CLI not installed globally.

**Solution:**
```bash
# Uninstall any existing versions
npm uninstall -g @angular/cli

# Clear npm cache
npm cache clean --force

# Install latest Angular CLI
npm install -g @angular/cli@17

# Verify installation
ng version
```

---

### Q: NuGet package restore fails

**A:** Package sources not configured or network issues.

**Solution:**
1. **Check package sources:**
   ```bash
   dotnet nuget list source
   ```

2. **Clear NuGet cache:**
   ```bash
   dotnet nuget locals all --clear
   ```

3. **Restore with verbose logging:**
   ```bash
   dotnet restore --verbosity detailed
   ```

4. **Check for corporate proxy:**
   ```bash
   # If behind corporate firewall
   dotnet nuget add source https://api.nuget.org/v3/index.json --name nuget.org
   ```

---

### Q: Angular build fails with memory errors

**A:** Node.js running out of memory during build.

**Solution:**
1. **Increase Node.js memory:**
   ```bash
   export NODE_OPTIONS="--max-old-space-size=8192"
   ng build --configuration production
   ```

2. **Use incremental builds:**
   ```bash
   ng build --configuration production --optimization=false
   ```

3. **Check for circular dependencies:**
   ```bash
   npm install -g madge
   madge --circular src/
   ```

---

## 🗄️ Database Issues

### Q: "Cannot connect to SQL Server" error

**A:** Database server not running or connection string incorrect.

**Solution:**
1. **Check LocalDB status (Windows):**
   ```powershell
   SqlLocalDB info
   SqlLocalDB start MSSQLLocalDB
   ```

2. **Test connection string:**
   ```bash
   # From API project directory
   dotnet user-secrets list
   # Verify ConnectionStrings:DefaultConnection is set
   ```

3. **Use Docker SQL Server:**
   ```bash
   docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" \
     -p 1433:1433 --name glasslewis-sql \
     -d mcr.microsoft.com/mssql/server:2022-latest
   
   # Update connection string to:
   # Server=localhost,1433;Database=GlassLewisDb;User Id=sa;Password=YourStrong!Passw0rd;Encrypt=false;
   ```

4. **Use SQLite for simplicity:**
   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Data Source=GlassLewisDb.sqlite"
   ```

---

### Q: Entity Framework migrations fail

**A:** Migration conflicts or database schema issues.

**Solution:**
1. **Check migration status:**
   ```bash
   cd src/GlassLewis.Api
   dotnet ef migrations list
   ```

2. **Reset migrations (development only):**
   ```bash
   # Remove all migrations
   rm -rf Migrations/
   
   # Create fresh migration
   dotnet ef migrations add InitialCreate
   dotnet ef database update
   ```

3. **Handle migration conflicts:**
   ```bash
   # Remove last migration
   dotnet ef migrations remove
   
   # Create new migration
   dotnet ef migrations add FixConflict
   ```

4. **Update database manually:**
   ```bash
   dotnet ef database update --verbose
   ```

---

### Q: Database exists but tables are missing

**A:** Migrations haven't been applied.

**Solution:**
```bash
cd src/GlassLewis.Api

# Apply pending migrations
dotnet ef database update

# Verify tables created
dotnet ef dbcontext info
```

---

## 🚀 Deployment Issues

### Q: GitHub Actions deployment fails

**A:** Usually authentication or permission issues.

**Solution:**
1. **Check GitHub secrets:**
   ```yaml
   # Verify these secrets exist in GitHub repository settings:
   AZURE_CREDENTIALS  # JSON with service principal details
   API_CLIENT_ID      # API app registration ID
   CLIENT_APP_ID      # Client app registration ID
   TENANT_ID          # Azure tenant ID
   ```

2. **Verify service principal permissions:**
   ```bash
   # Test service principal login
   az login --service-principal \
     --username $SERVICE_PRINCIPAL_ID \
     --password $SERVICE_PRINCIPAL_SECRET \
     --tenant $TENANT_ID
   
   # Check permissions
   az role assignment list --assignee $SERVICE_PRINCIPAL_ID
   ```

3. **Check Azure resource group exists:**
   ```bash
   az group show --name rg-glasslewis-prod
   ```

4. **Review GitHub Actions logs:**
   - Go to GitHub → Actions → Failed workflow
   - Expand failed steps
   - Look for specific error messages

---

### Q: Azure App Service deployment succeeds but app doesn't start

**A:** Configuration or startup issues.

**Solution:**
1. **Check Application Insights logs:**
   ```bash
   az monitor app-insights events show \
     --app ai-glasslewis-prod \
     --resource-group rg-glasslewis-prod
   ```

2. **Check App Service logs:**
   ```bash
   az webapp log tail \
     --name app-glasslewis-api-prod \
     --resource-group rg-glasslewis-prod
   ```

3. **Verify app settings:**
   ```bash
   az webapp config appsettings list \
     --name app-glasslewis-api-prod \
     --resource-group rg-glasslewis-prod
   ```

4. **Test locally with production configuration:**
   ```bash
   export ASPNETCORE_ENVIRONMENT=Production
   dotnet run
   ```

---

### Q: Static Web App deployment fails

**A:** Build configuration or routing issues.

**Solution:**
1. **Check build configuration:**
   ```yaml
   # .github/workflows/azure-static-web-apps.yml
   app_location: "clients/glasslewis.client.angular"
   output_location: "dist/glasslewis-client"
   ```

2. **Verify Angular build succeeds:**
   ```bash
   cd clients/glasslewis.client.angular
   npm ci
   ng build --configuration production
   ```

3. **Check Static Web App routing:**
   ```json
   # staticwebapp.config.json
   {
     "routes": [
       {
         "route": "/api/*",
         "allowedRoles": ["authenticated"]
       },
       {
         "route": "/*",
         "serve": "/index.html",
         "statusCode": 200
       }
     ]
   }
   ```

---

## ⚡ Performance Issues

### Q: API responses are very slow

**A:** Database performance or inefficient queries.

**Solution:**
1. **Enable query logging:**
   ```json
   // appsettings.Development.json
   {
     "Logging": {
       "LogLevel": {
         "Microsoft.EntityFrameworkCore.Database.Command": "Information"
       }
     }
   }
   ```

2. **Check database indexes:**
   ```csharp
   // Verify indexes are created
   modelBuilder.Entity<Company>()
       .HasIndex(c => c.Isin)
       .IsUnique();
   ```

3. **Use async methods:**
   ```csharp
   // Use async database operations
   await _context.Companies.ToListAsync();
   ```

4. **Profile with Application Insights:**
   ```bash
   # Check dependency calls in Azure Portal
   az monitor app-insights events show --app ai-glasslewis-prod --event-types dependencies
   ```

---

### Q: Angular app loads slowly

**A:** Bundle size or loading issues.

**Solution:**
1. **Analyze bundle size:**
   ```bash
   ng build --configuration production --stats-json
   npx webpack-bundle-analyzer dist/glasslewis-client/stats.json
   ```

2. **Enable lazy loading:**
   ```typescript
   // app-routing.module.ts
   const routes: Routes = [
     {
       path: 'companies',
       loadChildren: () => import('./companies/companies.module').then(m => m.CompaniesModule)
     }
   ];
   ```

3. **Optimize images and assets:**
   ```bash
   # Compress images
   npm install -g imagemin-cli
   imagemin src/assets/images/* --out-dir=dist/assets/images
   ```

4. **Use OnPush change detection:**
   ```typescript
   @Component({
     changeDetection: ChangeDetectionStrategy.OnPush
   })
   ```

---

## 🔧 Development Environment

### Q: Port already in use errors

**A:** Another process using the same port.

**Solution:**
1. **Find process using port:**
   ```bash
   # Windows
   netstat -ano | findstr :5001
   
   # macOS/Linux
   lsof -i :5001
   ```

2. **Kill process:**
   ```bash
   # Windows
   taskkill /PID <process-id> /F
   
   # macOS/Linux
   kill -9 <process-id>
   ```

3. **Use different ports:**
   ```bash
   # For .NET API
   dotnet run --urls="https://localhost:5002;http://localhost:5003"
   
   # For Angular
   ng serve --port 4201
   ```

---

### Q: Hot reload not working

**A:** File watching or compilation issues.

**Solution:**
1. **For .NET hot reload:**
   ```bash
   dotnet watch run --verbosity detailed
   ```

2. **For Angular hot reload:**
   ```bash
   ng serve --poll=2000  # Poll every 2 seconds
   ```

3. **Check file system watchers:**
   ```bash
   # Linux: Increase inotify watchers
   echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
   sudo sysctl -p
   ```

---

### Q: SSL certificate errors in development

**A:** Development certificates not trusted.

**Solution:**
```bash
# Clean and recreate certificates
dotnet dev-certs https --clean
dotnet dev-certs https --trust

# Verify certificate
dotnet dev-certs https --check --trust
```

**For Chrome users:**
- Go to `chrome://flags/#allow-insecure-localhost`
- Enable "Allow invalid certificates for resources loaded from localhost"

---

## 🎯 Testing Issues

### Q: Unit tests fail in CI but pass locally

**A:** Environment differences or missing dependencies.

**Solution:**
1. **Check test environment:**
   ```yaml
   # .github/workflows/ci.yml
   - name: Run tests
     run: dotnet test --configuration Release --logger trx --results-directory "TestResults"
     env:
       ASPNETCORE_ENVIRONMENT: Testing
   ```

2. **Use InMemory database for tests:**
   ```csharp
   // Test setup
   services.AddDbContext<CompanyDbContext>(options =>
       options.UseInMemoryDatabase($"TestDb_{Guid.NewGuid()}"));
   ```

3. **Mock external dependencies:**
   ```csharp
   var mockHttpClient = new Mock<HttpClient>();
   services.AddSingleton(mockHttpClient.Object);
   ```

---

### Q: E2E tests fail inconsistently

**A:** Timing issues or flaky selectors.

**Solution:**
1. **Add explicit waits:**
   ```csharp
   // Playwright
   await Page.WaitForSelectorAsync("[data-testid='company-list']");
   await Page.WaitForLoadStateAsync(LoadState.NetworkIdle);
   ```

2. **Use stable selectors:**
   ```html
   <!-- Use data-testid instead of classes -->
   <button data-testid="save-company">Save</button>
   ```

3. **Run tests in headed mode:**
   ```bash
   dotnet test -- Playwright.LaunchOptions.Headless=false
   ```

---

## Related wiki pages

- **[Authentication Troubleshooting](authentication_troubleshooting)** - Detailed auth issues
- **[Azure Setup Guide](azure_setup_guide)** - Complete setup instructions