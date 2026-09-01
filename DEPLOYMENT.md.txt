# Deployment Instructions — ContextoMap AI

ContextoMap AI is built strictly using client-side technologies (HTML5, Vanilla CSS, and modular Vanilla JS). This allows it to be hosted on any static web server at **zero cost**.


## 🐙 Option 2: GitHub Pages

GitHub Pages is ideal for hosting prototypes directly from your repository.

### Step 1: Manual Setup
1. Push your project files to your repository on GitHub.
2. In the repository dashboard, navigate to **Settings** → **Pages** (in the left sidebar).
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose your branch (typically `main`) and folder (typically `/root`).
5. Click **Save**.
6. Wait 1-2 minutes; GitHub will publish your site to `https://<your-username>.github.io/<repository-name>`.


## 🔒 Security & API Keys

Since ContextoMap AI runs entirely client-side, **no API keys are hardcoded in the codebase**. This protects your Gemini and OpenRouteService keys from public exposure:
- Users input their own keys in the settings modal.
- Keys are saved locally in the browser's sandbox using `localStorage`.
- No server-side components parse or cache keys, guaranteeing privacy.
