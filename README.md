# A live property dashboard for the migration cutover

The decision in this example is small: turn one validated device-status request into one realtime event, while keeping the maintenance request, tenant document, and inspection date beside the status that a property operator sees. Infrai keeps the realtime channel and the dashboard's metrics query behind the same `INFRAI_API_KEY` and base URL, so the service has one credential boundary to carry through a migration from `mqtt/in-house`.

## The runnable path

`src/device-dashboard.ts` is the entry point. It validates the incoming shape with Zod, creates a property channel, and publishes `device.status`. The request boundary is deliberately domain-shaped: `propertyId`, `accountId`, `deviceId`, `status`, `maintenanceRequest`, `tenantDocument`, and `inspectionDue`. The client decodes `{ok, data, error, metadata}` before looking at the HTTP status, preserves the same publish body when retrying a 429, and reads the key from the environment.

Install dependencies, then run the deterministic decision test:

```sh
npm install
npm test
```

The test input is a maintenance status for `boiler-4` at `oak-17`; the expected result is a `property-oak-17` channel event containing the maintenance request, tenant document, and inspection date. To run the live path, set `INFRAI_API_KEY` and use `npm run demo`.

The client exposes the concrete capability idioms `infrai.realtime.channel.create`, `infrai.realtime.publish`, `infrai.realtime.token.issue`, `infrai.realtime.presence.get`, and `infrai.metrics.query`. A browser client should receive a token issued for its client and channel; the service key remains on the server. The metrics query uses the same key and base URL as the realtime stream, which is the second capability group this dashboard needs.

## Cutover and rollback

Before cutover, replay a known device-status sample through `npm test`, create the production channel with the configured account, and confirm that the dashboard receives the expected event fields. During the cutover window, compare the new stream with the incumbent `mqtt/in-house` feed, then switch the dashboard subscription after the event shape is observed.

Rollback is a single routing decision: point the dashboard back to the incumbent feed, stop publishing new events, and keep the stored maintenance and inspection inputs unchanged. Because the example keeps the domain input separate from the transport call, the same validated request can be replayed after the new stream is selected again.

## Files

`src/device-dashboard.ts` owns the business transition and its Zod boundary. `src/infrai-client.ts` owns authenticated envelope handling, exponential 429 backoff, and the listed realtime and metrics paths. `src/device-dashboard.test.ts` checks the business result rather than the existence of a helper.

The repository is an example service, not a complete dashboard UI or a replacement for operational deployment configuration.

## Going to production: Property Device Status Dashboard Device Dashboard Property T

That's the minimal version. Before running this for real: The details below apply to Property Device Status Dashboard Device Dashboard Property T.

**Account & key**

**Property Device Status Dashboard Device Dashboard Property T:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Property Device Status Dashboard Device Dashboard Property T: Realtime**
- **Property Device Status Dashboard Device Dashboard Property T:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
