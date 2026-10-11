# Castra wiki

Castra is a self-hosted backend on Cloudflare Workers + D1: policies compiled to SQL, Better Auth, auto REST and a
read-only MCP server for AI agents. The project is at [v0.1.0](https://github.com/ozerozdas/castra/releases/tag/v0.1.0).

This wiki holds practical, hands-on notes. The reference documentation lives in the repository, so it is versioned
with the code.

## Start here

```sh
npm create @castra-kit@latest my-app
cd my-app
cp .dev.vars.example .dev.vars    # set BETTER_AUTH_SECRET: openssl rand -base64 32
pnpm db:migrate:local
pnpm dev
```

## Wiki pages

- [[Deploying to Cloudflare]]: token, account id, first deploy, redeploys
- [[Troubleshooting]]: errors people actually hit, and the fix
- [[FAQ]]: what Castra is for, and how it compares
- [[Roadmap]]: what comes after v0.1

## Reference (in the repository)

- [Getting started](https://github.com/ozerozdas/castra/blob/master/docs/getting-started.md)
- [Concepts and configuration](https://github.com/ozerozdas/castra/blob/master/docs/concepts.md)
- [REST API](https://github.com/ozerozdas/castra/blob/master/docs/rest-api.md) · [Auth](https://github.com/ozerozdas/castra/blob/master/docs/auth.md) · [MCP](https://github.com/ozerozdas/castra/blob/master/docs/mcp.md) · [CLI](https://github.com/ozerozdas/castra/blob/master/docs/cli.md)
- [Status and limits](https://github.com/ozerozdas/castra/blob/master/docs/limits.md) · [Security model](https://github.com/ozerozdas/castra/blob/master/docs/SECURITY.md)
- [Problem types](https://castra.mehmetozer.dev/problems/): every error code the API returns

Questions go to [Discussions](https://github.com/ozerozdas/castra/discussions). Vulnerabilities go to a
[private advisory](https://github.com/ozerozdas/castra/security/advisories/new), never to an issue.
