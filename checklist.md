# CipherStudio – Developer TODO List

**Website:** [https://cipherschools.com](https://cipherschools.com)  
**Email:** support@cipherschools.com  
**Contact:** +91-7206810246  

---

## 📘 Project Title  
**Build CipherStudio – Your Browser-Based React IDE**

---

## 🎯 Objective
Design and implement a browser-based React IDE called **CipherStudio**, where users can:
- Create and manage multiple files for a React project.
- Write React code in the browser.
- Run and preview their project live.
- Save and reload their projects later.

Goal: simulate a real online React development environment like CodeSandbox or NextLeap.js.

---

## 🧩 Core Features (Required)
1. File Management – create, delete, and organize project files.
2. Code Editor – write React components in the browser.
3. Live Preview – render React project in real time.
4. Save & Load Projects – store project state and reload later via `projectId`.
5. Clean & intuitive UI (vanilla CSS).

---

## 💡 Optional / Bonus Features
- Theme switcher (dark/light)
- Rename files/folders
- Login/Register
- Deployment/Hosting
- Autosave toggle
- Responsive UI (desktop/tablet)

---

## ⚙️ Tech Stack

| Layer | Technology |
|--------|-------------|
| Frontend | React / Next.js |
| Code Execution | Sandpack (CodeSandbox) |
| Editor | Monaco Editor or Sandpack Editor |
| Database | MongoDB Atlas, AWS S3 for files |
| Backend | Node.js / Express.js |
| Deployment | Vercel (Frontend) + Render/Railway/Cyclic (Backend) |

---

## 🧱 1. Repo & Initial Setup
- Create GitHub repo `cipherstudio`:
  - `/frontend` → Next.js app  
  - `/backend` → Express.js API  
  - `/docs` → README, architecture, demo notes
- Add `.gitignore`, LICENSE (MIT), placeholder `README.md`.
- Branches:
  - `main` – stable
  - `dev` – development

---

## ⚡ 2. Project Scaffolding

### Frontend
- Scaffold: `npx create-next-app frontend`
- Install:
  - `@codesandbox/sandpack-react`
  - `@monaco-editor/react` or `monaco-editor`
- Structure:
  - `/pages/index.js` – Landing
  - `/pages/studio/[projectId].js` – IDE
- Use plain CSS (no frameworks).

### Backend
- Scaffold Node/Express app.
- Install:
  - `express`, `cors`, `mongoose`, `dotenv`, `body-parser`
- Create `server.js`.

---

## 🗃️ 3. Database & API Design
### MongoDB Schema
```js
Project {
  _id: ObjectId,
  name: String,
  files: [
    { path: String, content: String, type: String, isEntry: Boolean }
  ],
  createdAt: Date,
  updatedAt: Date,
  meta: { theme: String, autosave: Boolean }
}
```

### REST Endpoints
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | /api/projects | Create new project |
| GET | /api/projects/:id | Load existing project |
| PUT | /api/projects/:id | Update project |
| DELETE | /api/projects/:id | Delete project |
| POST | /api/projects/:id/files | *(optional)* Create file |
| DELETE | /api/projects/:id/files/:path | *(optional)* Delete file |

---

## 🖥️ 4. Frontend Features (Core)
- **Layout**  
  Left: File explorer  
  Center: Code editor  
  Right: Live preview  
  Top: Project name, Save, Theme toggle, Autosave toggle (optional)
- **File Management**  
  - Create/Delete files  
  - Optional: folders/rename  
- **Code Editor**  
  - Monaco or Sandpack editor  
  - Sync with app state (`activeFilePath`)  
- **Live Preview**  
  - Sandpack Preview or iframe  
  - Auto-refresh on code change  
- **Save & Load**  
  - Save → `PUT /api/projects/:id`  
  - Load → `GET /api/projects/:id`  
  - Store backup in `localStorage`
- **UI/UX**  
  - Vanilla CSS only  
  - Simple buttons, visible feedback  
  - Responsive for desktop/tablet

---

## ⚙️ 5. Backend Implementation
- Connect to MongoDB Atlas.
- Implement all CRUD routes.
- Handle JSON payloads with files array.
- Add CORS for frontend.
- (Optional) Integrate AWS S3 for file uploads.

---

## 🧠 6. Sandpack Integration
- Use `SandpackProvider` with dynamic files mapping.
- Example:
  ```js
  <SandpackProvider
    template="react"
    files={{ "/App.js": { code: currentCode } }}
  >
  ```
- Auto-update preview on edit events.
- Restrict to React + built-in packages for MVP.

---

## 🧪 7. Local Development & Testing
**Scripts**
```bash
# Frontend
npm run dev
npm run build
npm run start

# Backend
npm run dev
npm start
```

**Tests**
- Create → Edit → Preview → Save → Reload
- Delete file → Verify persistence
- Invalid JS → Preview shows error

---

## 💾 8. Persistence & Autosave
- Generate unique `projectId` (Mongo `_id`).
- Save project → display permalink `/studio/:projectId`.
- Load project via URL.
- Autosave *(optional)*: toggle with debounce.

---

## 🎨 9. CSS & UI
- Use **vanilla CSS** only.
- Define design tokens:
  - Colors, spacing, font-size.
- Add responsive rules for tablet.
- Provide hover/focus states for accessibility.

---

## 🌐 10. Deployment
- **Frontend (Vercel):**
  - Configure build output and environment variables.
- **Backend (Render/Railway):**
  - Deploy API, set `MONGO_URI` & `AWS` keys.
- **MongoDB Atlas:**
  - Cluster setup + access config.
- **AWS S3:** *(optional)*  
  - Configure bucket & CORS.

---

## 📦 11. Deliverables
1. **GitHub Repository**
   - `/frontend`, `/backend` source code
   - `README.md` with setup & usage
2. **Documentation**
   - Architecture diagram & design decisions
3. **Live Demo (optional)**
   - Vercel frontend + Render backend
4. **Video Demo (optional)**
   - 2–3 minute screen recording:  
     Create → Edit → Preview → Save → Reload

---

## 🧮 12. Assessment Criteria

| Category | Weight |
|-----------|---------|
| Core Functionality | 35% |
| Code Structure & Readability | 15% |
| CSS (Vanilla) | 20% |
| UI/UX Clarity | 10% |
| Creativity & Bonus Features | 10% |
| Documentation & Demo | 10% |

---

## 🗓️ 13. 3-Day Plan

### Day 1 – MVP Setup
- Scaffold frontend & backend
- Integrate Sandpack editor
- Build file explorer & basic preview

### Day 2 – Persistence
- Implement MongoDB schema & APIs
- Save/load project from backend
- Test all flows locally

### Day 3 – Polish & Deploy
- Add vanilla CSS and responsive layout
- Write README & architecture doc
- Deploy on Vercel + Render

---

## ✅ 14. Final Checklist
- [ ] File management (create/delete)  
- [ ] Editor integrated (Monaco/Sandpack)  
- [ ] Live preview updates  
- [ ] Save/load project via backend  
- [ ] Vanilla CSS styling  
- [ ] MongoDB persistence working  
- [ ] Responsive layout  
- [ ] README and architecture docs  
- [ ] Deployment verified  
- [ ] *(Optional)* Bonus features added  

---

**End of TODO.md**
