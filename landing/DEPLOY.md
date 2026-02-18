# Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in (or sign up with GitHub).
2. Click **Add New…** → **Project**.
3. **Import Git Repository**: choose **GitHub** and authorize Vercel if prompted. Select the `ClaudeFluent` repo.
4. **Configure project**:
   - **Root Directory**: click **Edit**, set to `landing`, then **Continue**. (So only the landing page is deployed.)
   - **Framework Preset**: leave as **Other** (static).
   - **Build and Output**: leave defaults (no build needed).
5. Click **Deploy**. Vercel will build and give you a URL (e.g. `claude-fluent-xxx.vercel.app`).
6. Optional: add a custom domain under **Settings → Domains**.

Future pushes to `master` on GitHub will trigger automatic deployments.
