# carrental-frontend — Docker build/run

This folder contains a sample `Dockerfile` for building a JavaScript frontend and serving the static files with `nginx`.

Build (from workspace root) — change path if required:

```powershell
Set-Location "C:\Users\venka\OneDrive\Desktop\end lab\carrental-frontend"
docker build -t carrental-frontend:latest .
```

Alternative: build without changing directory

```powershell
docker build -f "C:\Users\venka\OneDrive\Desktop\end lab\carrental-frontend\Dockerfile" -t carrental-frontend:latest "C:\Users\venka\OneDrive\Desktop\end lab\carrental-frontend"
```

Run the container:

```powershell
docker run --rm -p 8080:80 carrental-frontend:latest
# then open http://localhost:8080
```

Notes & variants:
- If your frontend uses Yarn, replace `npm ci` with `yarn install --frozen-lockfile` and `npm run build` with `yarn build`.
- For Angular projects, the production build output is usually under `/dist/<project-name>`; update the `COPY --from=build` path accordingly.
- For Vue CLI, the build output is typically `/dist`.

If you want me to tailor this Dockerfile to your actual frontend framework (React / Angular / Vue) or to add custom `nginx` configuration (single-page-app routing), tell me which framework you use and I will update the Dockerfile accordingly.# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
"# CICD-END-LAB-FRONTEND" 
