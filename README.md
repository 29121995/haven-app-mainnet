# Haven app Mainnet

This folder contains the supplied Pi payment API handlers and validation key, plus the ES module configuration for Vercel. It does not include the Haven frontend.

## Deploy to Vercel

1. Upload the contents of this folder to the root of your GitHub repository. If the repository already contains the Haven frontend, merge these files into it.
2. Import the repository into Vercel. For this standalone API folder, select the Other framework preset and use the repository root as the project root. No custom build command is required.
3. Set `PI_SECRET_KEY` to the secret belonging to your Mainnet Pi app in Vercel's environment variables. The API endpoint is the same as in the supplied handlers; the Mainnet app credentials and frontend SDK configuration must match.
4. For Supabase recording, also set `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`.
5. Deploy or redeploy after setting the variables.

The included `package.json` declares `"type": "module"` so Vercel recognizes the handlers' `export default` syntax.

## Domain verification

The Mainnet validation key supplied on December 14, 2026 is included at both `validation-key.txt` and `well-known/validation-key.txt`. The root file serves the required `/validation-key.txt` path. The previous attachment contained a different key.

Use the exact key shown for the Mainnet app and domain in the Pi Developer Portal. If it differs from the attached key, replace the two copies before deploying. Confirm that `https://YOUR-HOST/validation-key.txt` returns the key as plain text, and that the Pi app's hosting URL points to this deployment.

### Fix the current verification failure

1. Upload all files in this project to `29121995/haven-app-mainnet`, preserving the folder paths. The repository was missing the root `validation-key.txt` and `package.json` when checked on December 14, 2026. Extract the ZIP before uploading; uploading a ZIP alone does not publish its contents.
2. In Vercel, confirm which project is connected to this repository and deploy the updated `main` branch to production. If the project contains the Haven frontend separately, its public hosting domain must also serve this validation file.
3. The URL in Pi's screenshot is `https://havenapp-agg26.vercel.app/validation-key.txt`. An unauthenticated request to this URL returned HTTP 302 to Vercel sign-in on December 14, 2026. In the relevant project's Settings > Deployment Protection, check whether Vercel Authentication protects this domain. Use the project's public production domain in Pi's hosting settings, or configure public access to the intended hosting domain. Pi cannot verify a file behind a sign-in page.
4. Open the exact validation URL in a private browser window while signed out of Vercel. It must return HTTP 200 and only the complete Mainnet validation key, starting with `23469d4ecaa8`, without a login page or 404.
5. Click Verify Domain in the Pi Developer Portal after the public URL works.

## Frontend configuration

In the separate Haven frontend, initialize the Pi SDK for Mainnet with `sandbox: false` and send payment callbacks to this deployment's `/api/pi/approve` and `/api/pi/complete` routes. This folder does not change the existing frontend or its SDK settings.

Mainnet credentials are not included. No deployment or payment is performed by creating this folder.
