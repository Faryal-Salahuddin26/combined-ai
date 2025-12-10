# Vercel Deployment Fix

## Issue: Project Not Deploying on Vercel

The project wasn't deploying because Vercel was trying to build from the root directory, but the Next.js app is in the `frontend/` subdirectory.

## Solution

### Option 1: Configure Root Directory in Vercel Dashboard (Recommended)

1. Go to your Vercel project settings
2. Navigate to **Settings** → **General** → **Root Directory**
3. Set Root Directory to: `frontend`
4. Save changes
5. Redeploy

### Option 2: Use Root vercel.json (Already Created)

A `vercel.json` file has been created at the root that:
- Changes directory to `frontend/` before building
- Sets correct output directory
- Configures build commands

## Vercel Project Settings

### Required Settings:

1. **Root Directory**: `frontend`
2. **Framework Preset**: Next.js
3. **Build Command**: `npm run build` (or leave empty for auto-detection)
4. **Output Directory**: `.next` (auto-detected)
5. **Install Command**: `npm install` (auto-detected)

### Environment Variables:

Set these in Vercel Dashboard → Settings → Environment Variables:

```
NEXT_PUBLIC_API_URL=https://your-backend-url.com
NEXT_PUBLIC_SITE_URL=https://your-vercel-app.vercel.app
```

**Important**: Replace `your-backend-url.com` with your actual backend URL (e.g., Render, Fly.io, or Railway).

## Deployment Steps

1. **Connect Repository**:
   - Go to Vercel Dashboard
   - Click "Add New Project"
   - Import from GitHub: `Faryal-Salahuddin26/AI-DESK`

2. **Configure Project**:
   - Root Directory: `frontend`
   - Framework: Next.js (auto-detected)
   - Build Command: Leave empty (auto-detected)
   - Output Directory: Leave empty (auto-detected)

3. **Set Environment Variables**:
   - `NEXT_PUBLIC_API_URL` = Your backend API URL
   - `NEXT_PUBLIC_SITE_URL` = Your Vercel app URL (will be provided after first deploy)

4. **Deploy**:
   - Click "Deploy"
   - Vercel will automatically build and deploy

## Troubleshooting

### Build Fails

**Error**: "Cannot find module"
- **Fix**: Ensure Root Directory is set to `frontend`

**Error**: "Build command failed"
- **Fix**: Check build logs in Vercel dashboard
- **Fix**: Ensure all dependencies are in `package.json`

**Error**: "Environment variables not found"
- **Fix**: Add environment variables in Vercel dashboard

### Deployment Succeeds But Site Doesn't Work

**Issue**: API calls failing
- **Fix**: Check `NEXT_PUBLIC_API_URL` is set correctly
- **Fix**: Ensure backend CORS allows your Vercel domain

**Issue**: Images not loading
- **Fix**: Check `next.config.ts` has correct image domains
- **Fix**: Verify image URLs are accessible

## Current Configuration

- ✅ `vercel.json` created at root
- ✅ `frontend/vercel.json` exists
- ✅ `package.json` has correct build scripts
- ✅ `next.config.ts` configured

## Next Steps

1. Go to Vercel Dashboard
2. Set Root Directory to `frontend`
3. Add environment variables
4. Trigger a new deployment

## Verify Deployment

After deployment:
1. Visit your Vercel URL
2. Check browser console for errors
3. Test API connectivity
4. Verify images load correctly

