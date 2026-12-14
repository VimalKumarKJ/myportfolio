# Vimal Kumar K J · Portfolio

The site is a React portfolio with a separate Sanity Studio for editing projects, experience, skills and other site content.

## Project structure

| Directory | Purpose |
| --- | --- |
| `frontend/` | Create React App site, Sass styles, animation, navigation and Sanity content queries. |
| `backend/` | Sanity Studio and schemas for the content displayed by the site. |

## Local development

Use a development Sanity project and dataset with test content. Confirm the project and dataset settings in `backend/sanity.config.ts` and `frontend/src/client.js`. Match the frontend origin in the development project’s CORS configuration and use published test content for the read path.

From the `backend/` directory, install dependencies and start Studio.

```sh
npm ci
npm run dev
```

From the `frontend/` directory, install dependencies and start the site.

```sh
npm ci
npm start
```

Use a Node release supported by the legacy CRA and `node-sass` dependencies. The frontend reads its CMS configuration from the source and environment at build time. Only browser-safe configuration belongs in the frontend bundle. Keep privileged CMS tokens on the server.

## Build and current limitations

Run `npm run build` in `frontend/` for a static build, or in `backend/` to build Studio. The site content depends on the configured dataset. The current contact form attempts a browser-side CMS write and requires a security review before enabling it in a new deployment. Validate the browsing and accessibility flows and dependency compatibility before publishing.
