# Node.js + GitHub Actions — CI (Build + Test)

This is a minimal, **ready-to-run** Node.js project that runs **build & tests** on every push/PR via **GitHub Actions**. No deployment steps are included.

## ✨ What you get
- Express app (`src/app.js`) with a single route `/`
- Jest + Supertest test (`test/app.test.js`)
- GitHub Actions workflow (`.github/workflows/nodejs-ci.yml`) testing on Node **18.x** and **20.x**
- Coverage uploaded as an artifact

## 🚀 Quickstart (Local)

```bash
npm ci
npm test
npm start  # http://localhost:3000
```

## 🔁 Enable CI on GitHub

1. Create a new GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "Node.js CI-only template"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. Open **GitHub → Actions** and watch the CI run on Node **18** and **20**.
3. Download coverage from the workflow **Artifacts**.

## 🧩 Useful tweaks

- **Pin Node versions**: edit `.github/workflows/nodejs-ci.yml` `matrix.node-version`.
- **Add ESLint/Prettier**: add dev deps & replace the `lint` script.
- **More jobs**: split build/test/lint into separate jobs with dependency graph using `needs:`.

---

**Author:** Generated for Ajay Bongani • AJDevOpsSolutions
