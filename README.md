# <img src="frontend/app/icon.svg" width="32" height="32" alt=""> TisiOps

**TisiOps turns plain-English deployment requests into plans you can review.** Use the same dashboard to follow builds, inspect logs, and manage servers over SSH.

[Run locally](#run-locally) · [Deployment templates](#deployment-templates) · [Development](#development) · [Architecture](architecture.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/console-dark.png">
  <img src="docs/screenshots/console-light.png" alt="TisiOps AI Console showing the proposed AWS region, server size, software stack, cost warning, and approval button for an n8n deployment.">
</picture>

*AI Console preview with demo data. The managed n8n plan is waiting for approval.*

## How it works

1. **Ask or choose a template.** The AI Console recognizes requests such as “Show my deployments” and “Deploy n8n for me.” You can also start from **New Deployment**.
2. **Review the plan.** For n8n, check the region, instance size, network access, and services. Open **Advanced settings** to change the configuration before approving.
3. **Follow the job.** The Express API records the job in PostgreSQL and queues it through Redis. A BullMQ worker runs the deployment. Open **Deployments** for progress and **Logs** to investigate a failed step.

## Deployment templates

Start with a Vercel frontend, an Ubuntu server, n8n, or PostgreSQL. Cards marked **Wizard** open the configuration flow. Available targets depend on the template and your provider connections.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/templates-dark.png">
  <img src="docs/screenshots/templates-light.png" alt="New Deployment page with a start-from-scratch option and cards for Vercel, Ubuntu, n8n, PostgreSQL, AWS Linux, and Node.js.">
</picture>

### Server access and AI Gateway

- **Servers** lets you connect an existing host over SSH, check its health, and open a browser terminal.
- **AI Gateway** lets you issue and revoke API keys, call models through `POST /api/v1/ai/chat`, and track requests and token usage.

## Run locally

Use **Node.js 24** with npm, an empty **PostgreSQL** database, **Redis** for background jobs, and a **Clerk** development application. You can explore the dashboard without cloud credentials or an AI provider key.

### 1. Install both workspaces

```sh
git clone https://github.com/ParampreetSingh23/TisiOps.git
cd TisiOps
npm ci
```

### 2. Configure the API and web app

Create the two files below and replace the placeholders. Use the same Clerk application and database in both workspaces. Keep both files out of version control.

**`server/.env`**

```dotenv
DATABASE_URL=<postgres-connection-url>
DIRECT_URL=<direct-postgres-connection-url>
REDIS_URL=redis://127.0.0.1:6379
CLERK_PUBLISHABLE_KEY=<clerk-publishable-key>
CLERK_SECRET_KEY=<clerk-secret-key>
AWS_CREDENTIAL_ENCRYPTION_KEY=<base64-encoded-32-byte-key>
MANAGED_N8N_ENABLED=false
```

For local PostgreSQL, use the same unpooled URL for both database variables. If you use a pooler, set `DIRECT_URL` to the direct connection for migrations. Generate the encryption key once with `openssl rand -base64 32` and keep it stable so stored credentials remain readable.

**`frontend/.env.local`**

```dotenv
DATABASE_URL=<same-postgres-connection-url>
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<clerk-publishable-key>
CLERK_SECRET_KEY=<clerk-secret-key>
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/dashboard
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/dashboard
NEXT_PUBLIC_API_URL=http://localhost:5001
```

Next.js reads dashboard data on the server. Keep `DATABASE_URL` and `CLERK_SECRET_KEY` private. Only variables intended for the browser should use the `NEXT_PUBLIC_` prefix.

### 3. Initialize the database and start TisiOps

Run these commands from the repository root with PostgreSQL and Redis running.

```sh
npm run db:generate
npm exec --workspace @tisiops/server -- prisma migrate deploy
npm run dev
```

Open [localhost:3000](http://localhost:3000), create an account, and visit the [dashboard](http://localhost:3000/dashboard). For a first walkthrough, open **New Deployment** and browse the templates. The [in-app docs](http://localhost:3000/docs) explain each workflow.

Check [API health](http://localhost:5001/health) for `"status":"ok"` and [database health](http://localhost:5001/health/db) for `"database":"connected"`. The API starts the workers by default. If jobs stay queued, check `REDIS_URL` and the worker startup logs.

### Optional integrations

| To use | Configure |
| --- | --- |
| Model responses in the AI Console | Set `MISTRAL_API_KEY` for the default model or `GEMINI_API_KEY` for Gemini in `server/.env`. |
| GitHub and Vercel previews | Enable GitHub in Clerk, grant repository access, and set `VERCEL_TOKEN` on the API. |
| Managed n8n on AWS | Install Terraform on the worker, configure AWS credentials, and set `MANAGED_N8N_ENABLED=true` on the API. |
| Traces and metrics | Follow the [SigNoz setup guide](infra/signoz/README.md). |

> **Before approving a deployment**, check the target account and network access. Managed n8n can create billable AWS resources for signed-in users. The PostgreSQL quick start exposes port 5432 publicly with password authentication and is intended for testing only.

See [server/.env.example](server/.env.example) for additional provider, Terraform state, and worker settings.

## Development

| Location | Contents |
| --- | --- |
| [frontend/](frontend/) | Next.js 16 App Router, React 19, Tailwind CSS, and Clerk |
| [server/](server/) | Express 5 API, TypeScript services, and Prisma schema |
| [server/workers/](server/workers/) | BullMQ deployment and monitoring workers |
| [server/templates/](server/templates/) | YAML manifests for n8n and PostgreSQL |
| [server/infra/terraform/](server/infra/terraform/) | AWS infrastructure modules and root configuration |

Run `npm run dev:web` and `npm run dev:api` in separate terminals to split the logs.

### Local checks

```sh
npm run check:agent-routing -w @tisiops/server
npm run check:intent -w @tisiops/server
npm run check:templates -w @tisiops/server
npm run check:queue -w @tisiops/server
```

See the [architecture overview](architecture.md) for the request and worker flows and the [design guide](DESIGN.md) for UI conventions.
