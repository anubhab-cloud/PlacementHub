# PlacementHub

PlacementHub is a placement-preparation platform for computer science students. The project brings together coding practice, code execution, AI-assisted learning insights, GitHub synchronization, student progress tracking, and a browser extension.

> **Project status:** This repository contains an evolving student project. The modules and integrations described below depend on their corresponding environment variables and third-party services. Verify each integration in your local environment before treating it as production-ready.

## Key areas

### Coding workspace
- Monaco Editor-based coding interface.
- Language support configured for C++, Java, Python, JavaScript, and SQL.
- Backend compilation route integrated with Judge0 CE.
- Execution results are returned to the workspace for review.

### GitHub synchronization
- Uses the GitHub API through Octokit.
- The documented workflow can create or use a `DSA-Problems` repository and organize accepted solutions by topic.
- Requires a GitHub token with only the permissions needed for the selected repository workflow.

### AI-assisted practice insights
- Gemini integration is intended to summarize student activity and provide practice suggestions.
- The quality of insights depends on the activity data available and the configured model provider.
- Treat generated suggestions as study guidance, not as an objective assessment of interview readiness.

### Browser extension
- A Manifest V3 extension is included under `extension/`.
- The documented integration is intended to sync supported coding-platform activity to the user's configured PlacementHub/GitHub workflow.
- Review the extension permissions and the target platform's terms before enabling it. Do not use it to collect credentials, private content, or data unrelated to the user's own coding activity.

### Student dashboard and portfolio
- Progress and activity views backed by the configured application data.
- A student-facing portfolio route with configurable visual themes and project presentation.

## Architecture at a glance

```mermaid
flowchart TD
    Student[Student] --> Web[Next.js application]
    Extension[Browser extension] --> API[Application API routes]
    Web --> API
    API --> Judge0[Judge0 code execution]
    API --> Gemini[Gemini AI insights]
    API --> GitHub[GitHub API / Octokit]
    API --> DB[Supabase / PostgreSQL]
```

The exact routes, providers, and data persistence behavior should be confirmed against the current source code and environment configuration. External services may be unavailable when credentials, quotas, or network access are missing.

## Technology stack

| Area | Technology |
|---|---|
| Web application | Next.js 16 |
| Code editor | Monaco Editor |
| Code execution | Judge0 CE API |
| AI integration | Google Gemini API |
| GitHub integration | Octokit / GitHub REST API |
| Database and authentication | Supabase / PostgreSQL |
| Browser extension | Chrome Extension Manifest V3 |
| Styling | CSS Modules and CSS custom properties |

## Local setup

### 1. Clone and install

```bash
git clone https://github.com/anubhab-cloud/PlacementHub.git
cd PlacementHub
npm install --legacy-peer-deps
```

### 2. Configure environment variables

Create a local `.env.local` file in the application root. Use your own credentials and keep this file out of version control.

```env
# Judge0 / RapidAPI
JUDGE0_API_KEY=your_judge0_api_key
JUDGE0_API_HOST=judge0-ce.p.rapidapi.com

# Gemini
GEMINI_API_KEY=your_gemini_api_key

# GitHub integration
GITHUB_TOKEN=your_github_token
GITHUB_USERNAME=your_github_username

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use a least-privilege GitHub token. Never place a service-role key, private API key, or write-capable credential in a `NEXT_PUBLIC_*` variable or browser-side code. If a credential has ever been committed, revoke and rotate it; deleting it from the latest README is not sufficient.

### 3. Start the development server

```bash
npm run dev
```

Open [http://localhost:3001](http://localhost:3001) if the configured development server uses port 3001. Otherwise, use the URL printed by Next.js in the terminal.

## Before deploying

- Configure environment variables in the hosting provider's secret manager.
- Confirm that compilation requests are validated and protected against abuse.
- Verify Judge0 request limits, timeouts, supported language IDs, and error handling.
- Restrict GitHub token permissions to the intended repository operations.
- Confirm Supabase Row Level Security policies protect each user's records.
- Review extension permissions, supported websites, and user consent behavior.
- Add tests for authentication, authorization, API validation, and external-provider failures.
- Do not claim production readiness until deployment, security, and integration tests have been completed.

## License

The repository declares the MIT License. See [LICENSE](LICENSE) for the applicable terms.
