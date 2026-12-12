# Currency Exchange MCP

Generated with the stable MCP TypeScript SDK 2.4.0 for protocol 2026-07-28.

Run `npm install && npm run build && npm start`. Diagnostics use stderr for stdio safety.

## Testing

Run `npm test` for the generated Vitest suite. For CI reports, run `npm test -- --reporter=junit --outputFile.junit=test-results.xml --coverage --coverage.reporter=lcov --coverage.reporter=text-summary`. The HTTP protocol tests exercise a spawned server process; V8 coverage measures modules imported in the Vitest worker, including the catalog and server modules exercised by unit tests, but does not include the spawned HTTP process.

## Environment variables

Set these before starting the server (see `.env.example` for the blank list).

| Variable | Required for | Where it comes from |
| --- | --- | --- |
| `UPSTREAM_BASE_URL` | Every HTTP-bound tool | The target API's base URL (https://api.frankfurter.dev). |

## Credentials managed in ForgeSphere

When the deployment sets `FORGESPHERE_CREDENTIALS_URL`, `FORGESPHERE_RUNTIME_CLIENT_ID` and
`FORGESPHERE_RUNTIME_CLIENT_SECRET` (shown on the server's Credentials page in ForgeSphere), the server asks
ForgeSphere for its credentials instead of reading them from the environment:

- **Access keys** are the ones created on that page. A key you create works at once; a key you rotate or revoke
  stops working within a few seconds. `MCP_API_KEYS` is not read.
- **The upstream credential** is the one ForgeSphere found for the API this server was made from (the Apigee
  app that may call the proxy, or the client of the generated microservice). `UPSTREAM_*` values are used only
  when ForgeSphere has none.

The server keeps ForgeSphere's answer for the few seconds ForgeSphere says. If ForgeSphere cannot be reached it
keeps using the last answer for at most a minute more, then refuses access keys rather than trust an answer
that may be out of date. Without these three settings the server works from the environment as described above.
