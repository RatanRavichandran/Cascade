# Cascade

Cascade turns a public GitHub repository into an interactive map of its code, tests, and supporting files. Start with a repository URL, explore how the project fits together, then use the optional Ripple Analysis workflow to investigate what a proposed change might affect.

Built for the **Band of Agents Hackathon**.

## Run locally

Use Node.js 22 and npm.

```sh
git clone https://github.com/RatanRavichandran/Cascade.git
cd Cascade
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), enter a public repository such as `docker/getting-started-todo-app`, and click **Analyze**. Pick a bucket to see its files, or open the graph to follow relationships such as imports and test coverage links inferred from the repository.

The dashboard can run anonymously. GitHub limits anonymous API requests, so start with a small repository or configure a token for repeated analyses.

## Optional configuration

Copy [`.env.example`](.env.example) to `.env.local` and fill in the settings you need. In PowerShell, use `Copy-Item .env.example .env.local`.

| Feature | Settings |
| --- | --- |
| Higher GitHub API quota | `GITHUB_TOKEN` |
| AI-generated graph summaries | `OPENAI_API_KEY` |
| GitHub sign-in and analysis history | `AUTH_SECRET`, `AUTH_GITHUB_ID`, `AUTH_GITHUB_SECRET` |
| Shared graph and history storage | `KV_REST_API_URL`, `KV_REST_API_TOKEN` |
| Ripple Analysis in Band | GitHub sign-in, the Band variables in `.env.example`, and the [Python agent service](cascade-agents/README.md) |

For local GitHub sign-in, set the OAuth callback URL to `http://localhost:3000/api/auth/callback/github`. Use your deployed domain for a hosted instance. Generate a secret with `npx auth secret`.

Local storage writes to `graphs/` and `histories/`. Configure Upstash Redis when deploying to a serverless host so requests can share persisted data.

## How it works

1. Cascade fetches the GitHub file tree and selected file contents.
2. Path, manifest, README, and content signals classify artifacts into ten buckets. Tree-sitter extracts code structure where a grammar is available.
3. The pipeline infers and checks relationships, optionally adds AI summaries, and persists the graph. The dashboard receives progress over a server-sent event stream.
4. With Ripple Analysis configured, a signed-in user can submit a change request. Cascade opens a Band room, where the agents use repository context to report likely impact and propose a change plan.

The graph is a structural snapshot. Inferred relationships and agent findings should be checked against the source before implementation.

| Path | Purpose |
| --- | --- |
| [`app/`](app/) | Next.js dashboard and API routes |
| [`components/`](components/) | Repository input, artifact browser, graph, and Ripple Analysis UI |
| [`lib/kg/`](lib/kg/) | GitHub ingestion, classification, parsing, enrichment, and graph storage |
| [`cascade-agents/`](cascade-agents/) | Python service for the Band integration |
| [`tests/`](tests/) and [`fixtures/`](fixtures/) | TypeScript tests and sample repository data |

## Development

Run `npm test`, `npm run typecheck`, and `npm run lint` to check changes. Use `npm run build` and `npm start` to build and serve the production app.

The parser pins `web-tree-sitter` to `0.22.6` for compatibility with the bundled WASM grammars. Update the runtime and grammars together if migrating the parser.

[MIT License](LICENSE)
