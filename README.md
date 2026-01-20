# React + Vite
# PDF Tools (Vite + React)

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.
Client-side PDF tools demo (Merge, Split, Rotate, JPG↔PDF, etc.).

Currently, two official plugins are available:
## Local dev

- Install: `npm install`
- Run (frontend only): `npm run dev`
- Run (frontend + API): `npm run dev:full`
- Run (API only): `npm run dev:server`
- Build: `npm run build`
- Preview build: `npm run preview`

### Running without the server

You can run the UI without starting the API server:

- `npm run dev`

Note: tools that call `/api/*` (auth, office-to-pdf, pdfa, unlock/protect, etc.) will show network errors unless the API server is running.

## Deploy to AWS (S3 + CloudFront)

### 1) Build

- `npm run build`
- Output folder is `dist/`

### 2) Upload to S3

- Create an S3 bucket for static hosting (or use as CloudFront origin)
- Upload:
	- `aws s3 sync dist s3://YOUR_BUCKET_NAME --delete`

### 3) SPA routing (important)

This project uses React Router. If you use `BrowserRouter` (default), you must configure a fallback to `index.html` so deep links like `/tools/split-pdf` don’t 404.

**CloudFront (recommended)**
- In your CloudFront distribution → **Custom error responses**:
	- For **403** and **404**:
		- Response page path: `/index.html`
		- HTTP response code: **200**

**S3 static website hosting (no CloudFront)**
- In S3 Website Hosting settings:
	- Index document: `index.html`
	- Error document: `index.html`

### 4) If you don’t want to configure rewrites

You can switch to hash-based URLs (works on any static host):

- Create a `.env` file with:
	- `VITE_ROUTER_MODE=hash`

Then URLs will look like `/#/merge`.

### 5) Deploy under a subpath (optional)

If you serve the site under a path like `https://example.com/myapp/`, set:

- `VITE_BASE=/myapp/`

in `.env.production` (or your build environment variables).

After changing `VITE_BASE`, rebuild and redeploy.

## Notes

- All processing is client-side for the tools implemented so far.
- Some “advanced” tools (OCR, Office conversions) typically require a backend.


- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
