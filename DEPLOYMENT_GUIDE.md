# Setup and GitHub publishing guide

This guide assumes the repository name `web-designing-lab-solutions` and GitHub username `axyment-rgb`. Create the repository under your own GitHub account before using the URLs below.

## 1. Create the GitHub repository

1. Sign in to GitHub as `axyment-rgb`.
2. Select **New repository**.
3. Set the repository name to `web-designing-lab-solutions`.
4. Choose **Public** if you need GitHub Pages on the standard free plan.
5. Do not initialize it with a README, license, or `.gitignore` because this folder already contains the project files.
6. Create the repository.

## 2. Upload all files (browser method)

1. Download and extract the supplied `Sahil_Gupta_Web_Design_Lab_Reconstruction.zip`.
2. Open the new empty repository on GitHub.
3. Choose **Add file → Upload files**.
4. Open the extracted `web-designing-lab-solutions` folder on your computer and select its contents (the folders and files inside it, not the outer ZIP).
5. Drag the selected contents into the GitHub upload page. Keep all 12 `week...` folders at the repository root.
6. Enter a commit message such as `Add all 12 Web Designing Lab experiments` and select **Commit changes**.

For a large upload or future updates, use Git instead:

```bash
git clone https://github.com/axyment-rgb/web-designing-lab-solutions.git
# Copy the reconstructed project files into the cloned folder.
cd web-designing-lab-solutions
git add .
git commit -m "Add Web Designing Lab experiments"
git push origin main
```

If you downloaded the ZIP locally and want to publish its contents as the first commit, open a terminal inside the extracted project folder and run:

```bash
git init
git branch -M main
git add .
git commit -m "Initial Web Designing Lab submission"
git remote add origin https://github.com/axyment-rgb/web-designing-lab-solutions.git
git push -u origin main
```

If GitHub reports that the remote already contains commits, clone the empty remote first and copy the project files into that clone instead of force-pushing.

## 3. Enable GitHub Pages for static experiments

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then save.
4. Wait for the Pages deployment workflow to finish.
5. The expected site root is `https://axyment-rgb.github.io/web-designing-lab-solutions/`.

The root index links to all 12 experiment folders. GitHub Pages can serve the static pages and already-built React assets, but it cannot run Express/Node servers or host a MongoDB database.

## 4. Local testing

From the repository root, start a simple static server:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/`. This checks the root index and static pages. For Vite projects, use their package scripts as described below. For APIs, start the Node server in the relevant folder.

## 5. Experiment-specific setup

### Experiments 1–6: static pages

These use HTML, CSS, and browser JavaScript. They can be tested through the local static server and hosted on GitHub Pages. Experiment 5 uses the Open-Meteo API; it does not require a personal API key in the supplied client code.

### Experiment 7: React Notes App

```bash
cd week7-notes-app
npm install
npm run dev
```

For a production build:

```bash
npm run build
npm run preview
```

The Vite base path is configured for `/web-designing-lab-solutions/week7-notes-app/`, so the built assets are intended for the repository's GitHub Pages path. After pushing, test `https://axyment-rgb.github.io/web-designing-lab-solutions/week7-notes-app/`.

### Experiment 8: Books REST API

This is an Express server and cannot run on GitHub Pages. Locally:

```bash
cd week8-books-api
npm install
node server.js
```

Open `http://localhost:3000/` for the API description. Endpoints are listed in the response. To make it public, deploy this folder as a Node web service on a host that supports Node.js; use its assigned port (`process.env.PORT`) if required by the provider. The current example uses an in-memory array, so data resets when the server restarts.

### Experiment 9: JWT Authentication

```bash
cd week9-jwt-auth
npm install
```

Copy `.env.example` to `.env`, then set your own values:

```env
PORT=5000
MONGO_URI=mongodb+srv://<your-user>:<your-password>@<your-cluster>/<your-database>
JWT_SECRET=<long-random-secret>
```

Run with `npm start` and open `http://localhost:5000/`. For a public deployment, deploy the folder as a Node web service and configure `MONGO_URI` and `JWT_SECRET` as environment variables in the host dashboard. Do not commit `.env`; only `.env.example` belongs in Git. Configure MongoDB Atlas network access and a database user with limited permissions. Use a long, unique JWT secret.

### Experiment 10: Static game and dynamic API

- Static game: host `week10-cloud-deploy/static-game/` on GitHub Pages or another static host.
- Dynamic API: deploy `week10-cloud-deploy/dynamic-api/` as a Node web service. Locally run `npm install` then `npm start` inside `dynamic-api/` (default port 5001).
- The parent `week10-cloud-deploy/index.html` is a deployment overview page. `netlify.toml` is included for the static deployment configuration; confirm the publish directory and provider settings before using it.

### Experiment 11: Web Optimization

```bash
cd week11-web-optimization
npm install
npm run build
```

This runs `build.js` to regenerate minified assets. Test the page using a local web server. Service Worker caching is scoped to the served path; after changing files, clear the browser's site data or update the service-worker cache version if an old cached page persists.

### Experiment 12: MERN Snippet Manager

1. Create your own MongoDB Atlas database and database user.
2. Copy `week12-mern-deploy/.env.example` to `week12-mern-deploy/.env` and fill in your own `MONGO_URI`.
3. From `week12-mern-deploy/`, run:

```bash
npm run install-all
npm run build
npm start
```

4. Open `http://localhost:5002/`. The Express server serves the built React frontend and the `/api/snippets` API.
5. For cloud deployment, deploy the `week12-mern-deploy/` folder as a Node web service with build command `npm run install-all && npm run build`, start command `npm start`, and environment variable `MONGO_URI` set in the hosting dashboard. Do not put database credentials in source code or commit `.env`.

## 6. Important checks before submission

- Confirm the GitHub repository is `axyment-rgb/web-designing-lab-solutions`.
- Confirm all 12 folders are at the repository root.
- Check the root GitHub Pages URL and each static experiment link.
- Test backend projects locally or deploy them separately; a GitHub Pages link does not prove a backend is live.
- Add your own screenshots only after you run the projects. Do not submit fabricated deployment screenshots or claim that an external service is deployed when it is not.
- Review the academic requirements for your lab record and add any required aim, procedure, output, and conclusion pages separately if your instructor expects them.
