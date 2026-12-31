# AGENTS.md

## Component role

This path-local static browser client normalizes text, computes sentence
lengths and SVG path data, posts generation requests to the SVG Lambda in
`../api/`, and asks an external PNG service to rasterize the result. It also
builds and deploys the public Word Art gallery page. The original algorithm
reference is in `../cli-reference/`.

Read `../docs/SYSTEM_ARCHITECTURE.md` before changing request fields, checksums,
result URLs, or storage behavior. Read `../docs/REVIVAL_AUDIT.md` before
modernization or admin work.

## Runtime and commands

- Install: `npm ci`
- Test: `npm test`
- Build: `npm run build`
- Local server: `npm start` (builds once, then serves `dist/` on `http://127.0.0.1:8080`; override port with `WORD_ART_PORT`)

Use Node.js 24.11 or newer. The build uses Webpack 5 and Babel 8; keep future
dependency changes isolated from product behavior changes.

## Source boundaries

- `src/`: app (`word-art.js`, `form.js`, `util.js`, `components.js`, `config.js`, `colors.js`, `index.html`, `app.css`) and gallery (`gallery-entry.js`, `aws-photo-gallery.js`, `word-art-gallery.html`, `gallery.css`) sources
- `src/word-art.min.js`: historical artifact, not a Webpack entry point
- `dist/`: tracked generated deployment output; never hand-edit it (edit `src/`, test, then rebuild with `npm run build`)
- `deploy.ps1` and `upload.sh`: canonical dry-run-first production deployment script and its bash wrapper
- `serve.js`: dependency-free local static server; never proxy production APIs through it
- `test/`: Mocha suites (`test.js`, `contract.test.js`, `colors.test.js`, `ui.test.js`, `gallery-module.test.js`, `gallery-ui.test.js`, `deploy.test.js`, `server.test.js`) and PowerShell script tests (`deploy-script.test.ps1`)

## Cross-component contract

- The SVG request is consumed by `../api/handler.py`.
- `simple_path`, `split_pre_parsed`, `checksum`, colors, and split fields are part of the shared wire contract.
- The PNG endpoint and its source are not in this repository. Do not invent its behavior; preserve the observed `{ url, bg_color }` request and `svg_url` response until its implementation is found or replaced.
- If a contract field changes, update `../contract/`, the API handler and tests, the frontend tests, and `../docs/SYSTEM_ARCHITECTURE.md` together.

## Safety

- `deploy.ps1` is dry-run-only unless `-Apply` is supplied. Never run `deploy.ps1 -Apply` or `upload.sh -Apply` without explicit user approval.
- Do not POST probes to production generation endpoints during diagnosis: generation can create public S3 objects and incur AWS cost.
- Never put AWS credentials in browser code. A future local admin must call S3 from a trusted local backend or CLI.
- Treat bucket objects as user submissions. Default all cleanup tools to dry-run and require explicit confirmation for deletion.

## Verification

Run `npm test` for utility, request-shaping, gallery, or local-server changes and `npm run build` for any frontend source change. Smoke-test `npm start` after build-tool changes. For UI changes, also exercise the form locally at desktop and mobile widths without submitting to production unless authorized. Gallery changes must keep `test/gallery-module.test.js` and `test/gallery-ui.test.js` passing; the gallery depends on the public bucket-listing ACL of `word-art-pngs`, and tests must not list the real bucket.

For deployment-script changes, run `npm test`, parse `deploy.ps1` with the PowerShell parser, and exercise only the default dry-run path unless production deployment is explicitly approved.
