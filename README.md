# AI OS for Engineering Managers

Use the dashboard to review engineering activity, see where work is blocked, and prepare a weekly team update. The app combines team metrics with AI-generated summaries and a chat interface for follow-up questions.

## How data moves through the app

1. [Inngest jobs](src/inngest/) coordinate dashboard syncs and summary generation.
2. [Repositories](src/repositories/) read and write team activity, blockers, metrics, and reports in Supabase.
3. [Next.js API routes](src/app/api/) serve dashboard data, summaries, and chat sessions to the interface.

For the rules behind individual metrics, see the workflows for [stale pull requests](docs/workflows/stale-prs.md), [blockers](docs/workflows/blockers.md), and [weekly reports](docs/workflows/weekly-report.md).

## Local development

```sh
npm ci
cp -n .env.template .env.local
```

Fill in `.env.local` with development credentials for Supabase, Composio, Anthropic, and Inngest. Review the [database schema](docs/db/schema.md) before connecting a new Supabase project. Keep the service role key and provider secrets on the server.

```sh
npm run dev
```

Open [localhost:3000](http://localhost:3000). To populate the dashboard, configure the external integrations and run the sync workflow. Starting Next.js alone only starts the web app.

Run `npm run lint` and `npm run build` to check changes. See the [architecture guide](docs/architecture.md) for the wider system design.
