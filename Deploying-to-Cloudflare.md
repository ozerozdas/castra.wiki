# Deploying to Cloudflare

`castra deploy` does everything in one idempotent step. It provisions D1 and KV, applies the migrations remotely, checks
the schema snapshot, sets `BETTER_AUTH_SECRET` the first time, and runs `wrangler deploy`.

## 1. Create the token

Create a **Custom token**: dashboard → My Profile → API Tokens → Create Token → *Create Custom Token*. Give it these
account permissions:

| Permission | Level |
| --- | --- |
| Workers Scripts | Edit |
| D1 | Edit |
| Workers KV Storage | Edit |
| Workers R2 Storage | Edit (only with storage) |

Under **Account Resources** choose *Include → your account*, not *All accounts*. The full guide, with a screenshot,
is [docs/cloudflare-token.md](https://github.com/ozerozdas/castra/blob/master/docs/cloudflare-token.md).

**Check the prefix of what you copied:**

| Prefix | What it is | OK? |
| --- | --- | --- |
| `cfut_` | User API token (My Profile) | Yes |
| `cfat_` | Account API token (Manage Account) | Yes, but `CLOUDFLARE_ACCOUNT_ID` is required |
| `cfk_` | Global API Key | No, the CLI refuses it |

## 2. Deploy

```sh
export CLOUDFLARE_API_TOKEN=...       # never commit it
export CLOUDFLARE_ACCOUNT_ID=...      # dashboard → Workers & Pages → right sidebar "Account ID"
pnpm run deploy
```

Use `pnpm run deploy`, not `pnpm deploy`; the latter is a built-in pnpm command. When the deploy succeeds, it prints
the API, `/openapi.json` and `/mcp` URLs.

## 3. Check it

```sh
curl https://<worker>.<subdomain>.workers.dev/health          # {"ok":true}
curl https://<worker>.<subdomain>.workers.dev/openapi.json    # only the operations you opened
```

## Redeploying

Run `pnpm run deploy` again. Nothing is recreated: existing resources are found, only new migrations are applied, and
the existing secret is left unchanged.

After you change a migration, run `pnpm db:migrate:local` and then `pnpm generate`. Commit `castra/schema.json` and
`castra/db.d.ts`, then deploy. The deploy refuses to continue if the snapshot does not match the database.

## Upgrading Castra

All `@castra-kit/*` packages share one version. Upgrade them together:

```sh
pnpm up "@castra-kit/*@latest"
pnpm test && pnpm test:policies && pnpm run deploy
```
