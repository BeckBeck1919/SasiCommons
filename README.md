# Sasi Commons — Vercel Ready

This folder is prepared as a static Vercel deployment package.

## Deploy with Vercel CLI
1. Extract this ZIP.
2. Open a terminal inside the extracted folder.
3. Run `npx vercel`.
4. For production, run `npx vercel --prod`.

## Deploy with Vercel Dashboard
Upload/push the extracted folder to a GitHub repository, then import the repository in Vercel. Framework Preset can remain `Other`/auto-detected. No build command or output directory is required.

The application uses ESM CDN modules at runtime and local image assets in `/assets`.
