# Vercel DEPLOYMENT_NOT_FOUND Error - Complete Guide

## 1. The Fix

### Immediate Steps to Resolve:

1. **Verify Project Connection**
   ```bash
   # Check if project is linked to Vercel
   vercel ls
   
   # If not linked, connect your project
   vercel link
   ```

2. **Deploy the Project**
   ```bash
   # Deploy to production
   vercel --prod
   
   # Or deploy via Git (recommended)
   git push origin main
   ```

3. **Check Build Configuration**
   - Ensure `package.json` has a `build` script: `"build": "vite build"`
   - Vercel should auto-detect Vite, but explicit config helps
   - The updated `vercel.json` now includes explicit build settings

4. **Verify Environment Variables**
   - Go to Vercel Dashboard → Your Project → Settings → Environment Variables
   - Ensure all required env vars are set (especially for production)

5. **Check Deployment Status**
   - Visit Vercel Dashboard → Your Project → Deployments
   - Look for failed builds or missing deployments
   - Check build logs for errors

### Updated Configuration

The `vercel.json` has been updated with explicit build settings:
- `buildCommand`: Explicitly tells Vercel how to build
- `outputDirectory`: Points to `dist` (Vite's default output)
- `framework`: Helps Vercel optimize for Vite

---

## 2. Root Cause Analysis

### What Was Happening vs. What Should Happen

**What Was Happening:**
- You were trying to access `engineering-project-dashboard.vercel.app/signup`
- Vercel returned `DEPLOYMENT_NOT_FOUND` because:
  - No deployment exists for that URL
  - The project might not be connected to Vercel
  - The deployment might have been deleted or expired
  - The build might have failed, preventing deployment creation

**What Should Happen:**
- A successful deployment should exist before accessing the URL
- Vercel creates deployments when:
  - You push to a connected Git branch
  - You manually deploy via CLI
  - A build completes successfully

### Conditions That Trigger This Error

1. **No Deployment Exists**
   - Project never deployed
   - All deployments deleted
   - Deployment expired (rare, but possible for preview deployments)

2. **Project Not Connected**
   - Repository not linked to Vercel project
   - Wrong Vercel account/project
   - Project deleted from Vercel

3. **Build Failure**
   - Build errors prevent deployment creation
   - Missing dependencies
   - Environment variable issues
   - TypeScript/compilation errors

4. **Wrong URL/Branch**
   - Accessing a preview deployment that doesn't exist
   - Using wrong project name/URL
   - Branch-specific deployment not created

### The Misconception

**Common Misconception:**
> "If I have a `vercel.json` file, my project is automatically deployed"

**Reality:**
- `vercel.json` is just configuration
- You must explicitly deploy (via Git push or CLI)
- Vercel doesn't auto-deploy just because config exists
- The file tells Vercel HOW to deploy, not that it SHOULD deploy

---

## 3. Understanding the Concept

### Why This Error Exists

**Purpose of DEPLOYMENT_NOT_FOUND:**
- **Protection**: Prevents serving stale/broken deployments
- **Clarity**: Distinguishes "deployment doesn't exist" from "deployment failed"
- **Security**: Ensures only valid, verified deployments are served
- **Resource Management**: Vercel doesn't serve non-existent resources

### The Mental Model

Think of Vercel deployments like this:

```
Git Repository → Build Process → Deployment → Live URL
     ↓              ↓              ↓            ↓
  Your Code    npm run build   Artifacts   Your Site
```

**Key Concepts:**

1. **Deployment = Built Artifact**
   - Not your source code
   - The compiled, optimized output (`dist/` folder)
   - Created by running `npm run build`

2. **Deployment Lifecycle**
   ```
   Code Push → Trigger Build → Build Success → Create Deployment → Serve at URL
                      ↓
                 Build Fails → No Deployment → DEPLOYMENT_NOT_FOUND
   ```

3. **Deployment Types**
   - **Production**: Main branch, permanent URL
   - **Preview**: Feature branches, temporary URLs
   - **Development**: Local previews

### How This Fits Into Vercel's Framework

**Vercel's Architecture:**
- **Projects**: Container for your app
- **Deployments**: Instances of built apps
- **Domains**: URLs that point to deployments
- **Builds**: Process that creates deployments

**The Flow:**
```
Project (Configuration)
    ↓
Build (Process)
    ↓
Deployment (Artifact)
    ↓
Domain (URL)
```

When you access a URL, Vercel:
1. Checks if a deployment exists for that domain
2. If yes → serves it
3. If no → returns `DEPLOYMENT_NOT_FOUND`

---

## 4. Warning Signs & Prevention

### Red Flags to Watch For

1. **Configuration Without Deployment**
   - ✅ `vercel.json` exists
   - ❌ No deployments in Vercel dashboard
   - **Action**: Deploy the project

2. **Build Script Issues**
   - ❌ Missing `build` script in `package.json`
   - ❌ Build script fails locally
   - **Action**: Test `npm run build` locally first

3. **Git Integration Problems**
   - ❌ Repository not connected to Vercel
   - ❌ Wrong branch configured
   - ❌ No recent commits
   - **Action**: Verify Git connection in Vercel dashboard

4. **Environment Variable Warnings**
   - ⚠️ Build succeeds locally but fails on Vercel
   - ⚠️ Missing env vars in Vercel dashboard
   - **Action**: Sync environment variables

5. **Output Directory Mismatch**
   - ❌ `vercel.json` points to wrong output directory
   - ❌ Build outputs to different folder than expected
   - **Action**: Verify build output location

### Code Smells & Patterns

**Pattern 1: "Config but No Deploy"**
```json
// vercel.json exists
// But no vercel deployments
// → Deploy needed
```

**Pattern 2: "Local Works, Vercel Doesn't"**
```bash
npm run build  # Works locally
# But Vercel build fails
# → Check environment variables, Node version
```

**Pattern 3: "Wrong Output Directory"**
```json
// vercel.json says "outputDirectory": "build"
// But Vite outputs to "dist"
// → Mismatch causes issues
```

### Similar Mistakes to Avoid

1. **Assuming Auto-Deployment**
   - Don't assume Vercel auto-deploys
   - Always verify deployment exists

2. **Ignoring Build Errors**
   - Failed builds = no deployment
   - Always check build logs

3. **Environment Variable Assumptions**
   - Local `.env` doesn't sync to Vercel
   - Must set in Vercel dashboard

4. **Branch Configuration**
   - Production branch must be configured
   - Preview deployments are branch-specific

---

## 5. Alternative Approaches & Trade-offs

### Approach 1: Git-Based Deployment (Recommended)

**How It Works:**
- Connect Git repository to Vercel
- Push to main branch → auto-deploy
- Push to feature branch → preview deployment

**Pros:**
- ✅ Automatic deployments
- ✅ Preview URLs for PRs
- ✅ Deployment history
- ✅ Rollback capability

**Cons:**
- ❌ Requires Git repository
- ❌ Must push to trigger

**Setup:**
```bash
# In Vercel Dashboard:
# 1. Import Git Repository
# 2. Configure build settings
# 3. Deploy
```

### Approach 2: CLI-Based Deployment

**How It Works:**
- Use `vercel` CLI to deploy manually
- Good for one-off deployments

**Pros:**
- ✅ Quick manual deployment
- ✅ No Git required
- ✅ Good for testing

**Cons:**
- ❌ Manual process
- ❌ No automatic updates
- ❌ No preview deployments

**Setup:**
```bash
npm i -g vercel
vercel login
vercel --prod
```

### Approach 3: Vercel API Deployment

**How It Works:**
- Use Vercel API to trigger deployments
- Programmatic control

**Pros:**
- ✅ Full control
- ✅ CI/CD integration
- ✅ Custom workflows

**Cons:**
- ❌ More complex
- ❌ Requires API tokens
- ❌ More setup

### Approach 4: Alternative Platforms

**Netlify:**
- Similar to Vercel
- Good for static sites
- Different configuration format

**AWS Amplify:**
- More control
- More complex setup
- Better for AWS ecosystem

**Cloudflare Pages:**
- Fast CDN
- Simple setup
- Good performance

### Trade-off Comparison

| Approach | Ease | Automation | Control | Best For |
|----------|------|------------|---------|----------|
| Git-Based | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Most projects |
| CLI-Based | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | Quick tests |
| API-Based | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Advanced workflows |
| Alternatives | ⭐⭐⭐ | Varies | Varies | Specific needs |

---

## Quick Checklist

Before accessing your Vercel URL, verify:

- [ ] Project is connected to Vercel (check dashboard)
- [ ] At least one deployment exists (check deployments tab)
- [ ] Build script works locally (`npm run build`)
- [ ] Environment variables are set in Vercel
- [ ] `vercel.json` is correctly configured
- [ ] Output directory matches build output
- [ ] Git repository is linked (if using Git deployment)
- [ ] Recent deployment is successful (not failed)

---

## Next Steps

1. **Deploy your project:**
   ```bash
   vercel --prod
   ```

2. **Or connect Git and push:**
   ```bash
   git push origin main
   ```

3. **Verify deployment:**
   - Check Vercel dashboard
   - Look for successful deployment
   - Access the provided URL

4. **Monitor builds:**
   - Watch for build errors
   - Check deployment logs
   - Verify environment variables

---

## Summary

The `DEPLOYMENT_NOT_FOUND` error means exactly what it says: **no deployment exists** for the URL you're accessing. This isn't a code error—it's a deployment state issue. The fix is to create a deployment by either:

1. Pushing to a connected Git branch, or
2. Running `vercel --prod` via CLI

Your `vercel.json` configuration is correct for a Vite SPA—it just needed explicit build settings. Now that it's updated, your next deployment should work correctly.

