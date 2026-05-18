# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Smart Water (智慧水务) is a GIS-based smart water management system built as an ASP.NET WebForms application (.NET Framework 4.5.2). The frontend is static HTML/JS/CSS with all dependencies vendored (no npm/Node package management). The backend uses C# `.ashx` HTTP handlers with Oracle/PostgreSQL via the Robin EntLib ORM.

### Running the frontend locally

Since the backend requires .NET Framework 4.5.2 (Windows/IIS), on Linux the frontend can be served as static files:

```
cd Smart.Water.Web
python3 -m http.server 8080
```

Then open `http://localhost:8080/index.html` in a browser.

### Key caveats

- **No package manager**: All JavaScript libraries (ArcGIS JS API 4.16, jQuery, Bootstrap, EasyUI, ECharts, jsPanel, DataTables, etc.) are vendored in the repository under `Smart.Water.Web/js/` and `Smart.Water.Web/css/`. There is no `npm install` or equivalent step.
- **No automated tests**: The repository contains no test framework or test files.
- **No linter configuration**: No ESLint, JSHint, or similar linting tools are configured.
- **Backend cannot run on Linux**: The ASP.NET WebForms backend (`.ashx` handlers in `Smart.Water.Web/Handler/`) requires Windows + IIS + .NET Framework 4.5.2. Backend API calls (e.g., data CRUD operations) will fail when serving as static files, but the GIS map UI, menu navigation, ECharts charts, and map widgets all work independently.
- **External tile services**: The map uses Tianditu (天地图) tile services and ArcGIS online feature layers, which require internet access.
- **`package.json` files in the repo**: These belong to vendored ArcGIS/Dojo libraries, not to the project itself. Do not run `npm install` at the repo root.
