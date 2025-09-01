# Railway Deployment Guide

## 🚀 Backend Deployment Steps

### 1. Railway Setup
1. Go to [railway.app](https://railway.app) and sign in with GitHub
2. Click "New Project" → "Deploy from GitHub repo"
3. Select your `CodeCohort` repository
4. Set **Root Directory** to `backend`

### 2. Environment Variables
In Railway dashboard → Variables tab, add these environment variables:

```env
MONGODB_URI=mongodb+srv://shashankrai0805:ShashankRai0805@cluster0.8riu6dg.mongodb.net/codecohort
JWT_SECRET=CodeCohort-Railway-Production-Secret-Key-2025-September-SuperSecure-32Plus-Characters
JWT_EXPIRES_IN=7d
NODE_ENV=production
PORT=5000
FRONTEND_URL=https://your-vercel-app.vercel.app
GITHUB_CLIENT_ID=Ov23limG3njrRV6oB2vv
GITHUB_CLIENT_SECRET=3547e178a217f77f8ce820aea91445652bad96b6
GITHUB_CALLBACK_URL=https://your-railway-app.railway.app/api/v1/auth/github/callback
CLOUDINARY_CLOUD_NAME=dnecjzcog
CLOUDINARY_API_KEY=438426423559794
CLOUDINARY_API_SECRET=Mdy-nXleQpGlMBzhdoHVHkv48cw
GOOGLE_AI_KEY=AIzaSyBZUvdvNh9TxPA4KcADJehtsFmGPe7kzm4
SESSION_SECRET=CodeCohort-Session-Secret-Key-Railway-Production-2025
```

### 3. GitHub OAuth Configuration
1. Go to GitHub → Settings → Developer settings → OAuth Apps
2. Update your OAuth app:
   - **Homepage URL**: `https://your-vercel-app.vercel.app`
   - **Authorization callback URL**: `https://your-railway-app.railway.app/api/v1/auth/github/callback`

### 4. MongoDB Atlas Network Access
Ensure your MongoDB Atlas allows connections:
1. Go to MongoDB Atlas → Network Access
2. Add IP Address: `0.0.0.0/0` (Allow access from anywhere)
3. Or add Railway's IP ranges if available

### 5. Deploy
Railway will automatically deploy when you push to main branch.

## 🔗 URLs After Deployment
- **Backend API**: `https://your-app-name.railway.app`
- **Health Check**: `https://your-app-name.railway.app/health`
- **API Health**: `https://your-app-name.railway.app/api/v1/health`

## 🛠 Features Configured for Railway
- ✅ Port configuration (`process.env.PORT`)
- ✅ CORS for Vercel domains
- ✅ Enhanced health checks
- ✅ Graceful shutdown handling
- ✅ Connection retry logic
- ✅ Railway-optimized database connections
- ✅ Production environment settings

## 🔍 Testing Deployment
After deployment, test these endpoints:
- `GET /health` - Basic health check
- `GET /api/v1/health` - Detailed health check
- `GET /api/v1/auth/github` - GitHub OAuth redirect

## 📝 Next Steps
1. Deploy frontend to Vercel
2. Update `FRONTEND_URL` in Railway with Vercel domain
3. Update GitHub OAuth callback URL
4. Test end-to-end functionality
