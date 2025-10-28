# CipherStudio Setup Documentation

## ✅ Installation Complete

The CipherStudio project has been successfully bootstrapped!

## 📊 System Information
- **Node.js Version:** v20.18.0
- **npm Version:** 11.2.0
- **Current Branch:** dev
- **Project Location:** C:\Users\Hp\OneDrive\Desktop\cipherschool

## 📁 Project Structure

```
cipherschool/
├── frontend/               # Next.js React application
│   ├── node_modules/      # Dependencies (418 packages)
│   ├── pages/             
│   │   ├── studio/        # IDE pages
│   │   ├── _app.js        # Next.js app wrapper
│   │   └── index.js       # Landing page
│   ├── components/        # React components
│   ├── styles/            # CSS files
│   ├── utils/             # Utility functions
│   ├── package.json       
│   └── ...
│
├── backend/               # Express.js API server
│   ├── node_modules/      # Dependencies (116 packages)
│   ├── server.js          # Main server file
│   ├── .env.example       # Environment variables template
│   └── package.json       
│
├── docs/                  # Documentation
│   └── SETUP.md          # This file
│
├── .gitignore            # Git ignore rules
├── LICENSE               # MIT License
├── README.md             # Main project README
└── checklist.md          # Original project spec

```

## 📦 Installed Dependencies

### Frontend
- **Framework:** Next.js 16.0.0 with React
- **Code Editor:** 
  - @codesandbox/sandpack-react
  - @monaco-editor/react
- **Dev Tools:** TypeScript, ESLint

### Backend
- **Runtime:** Node.js + Express.js 5.1.0
- **Database:** Mongoose 8.19.2 (MongoDB driver)
- **Middleware:** 
  - cors 2.8.5
  - body-parser 2.2.0
  - dotenv 17.2.3
- **Dev Tools:** nodemon 3.1.10

## 🚀 Quick Start

### Backend
```bash
cd backend
# Create .env file from template
copy .env.example .env

# Edit .env and add your MongoDB URI
# MONGO_URI=mongodb://localhost:27017/cipherstudio
# or use MongoDB Atlas connection string

# Start development server
npm run dev
```
Server will run on: http://localhost:5000

### Frontend
```bash
cd frontend
npm run dev
```
Frontend will run on: http://localhost:3000

## 📝 Next Steps

### 1. Backend Setup
- [ ] Set up MongoDB Atlas account (or install MongoDB locally)
- [ ] Update `.env` file with MongoDB connection string
- [ ] Test API endpoints using Postman or curl
  - GET http://localhost:5000/api/health

### 2. Frontend Development
- [ ] Create landing page (`pages/index.js`)
- [ ] Build IDE page (`pages/studio/[projectId].js`)
- [ ] Create components:
  - FileExplorer
  - CodeEditor (Monaco/Sandpack wrapper)
  - LivePreview
  - Toolbar
- [ ] Implement vanilla CSS styling

### 3. Integration
- [ ] Connect frontend to backend API
- [ ] Implement file management
- [ ] Set up Sandpack for live preview
- [ ] Add save/load functionality
- [ ] Test full workflow

### 4. Polish
- [ ] Add error handling
- [ ] Implement responsive design
- [ ] Add loading states
- [ ] Write documentation
- [ ] Create demo video

### 5. Deployment
- [ ] Deploy frontend to Vercel
- [ ] Deploy backend to Render/Railway
- [ ] Configure environment variables
- [ ] Test production build

## 🧪 Testing Commands

### Backend
```bash
cd backend

# Test health endpoint
npm run dev
# Then visit: http://localhost:5000/api/health

# Test with curl (PowerShell)
Invoke-RestMethod -Uri "http://localhost:5000/api/health"
```

### Frontend
```bash
cd frontend

# Development mode
npm run dev

# Production build
npm run build
npm start
```

## 🔧 Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running locally, or
- Use MongoDB Atlas and whitelist your IP address
- Check `.env` file has correct `MONGO_URI`

### Port Already in Use
- Backend: Change `PORT` in `.env`
- Frontend: Kill process on port 3000 or use different port

### npm Install Failures
- Clear cache: `npm cache clean --force`
- Delete `node_modules` and reinstall
- Check Node.js version (requires v18+)

## 📚 Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Sandpack Documentation](https://sandpack.codesandbox.io/)
- [Monaco Editor](https://microsoft.github.io/monaco-editor/)
- [Express.js Guide](https://expressjs.com/)
- [MongoDB Atlas Setup](https://www.mongodb.com/cloud/atlas)

## 🎯 Development Workflow

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes & Commit**
   ```bash
   git add .
   git commit -m "feat: your feature description"
   ```

3. **Merge to Dev**
   ```bash
   git checkout dev
   git merge feature/your-feature-name
   ```

4. **Deploy to Main** (when stable)
   ```bash
   git checkout main
   git merge dev
   ```

---

**Setup completed on:** October 28, 2025  
**Status:** ✅ Ready for development
