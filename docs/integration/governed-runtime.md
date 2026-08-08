# Governed runtime integration

Configure `decisao-agent` to call Governance instead of the Router directly.

```env
DECISAO_AGENT_GOVERNANCE_BASE_URL=http://governance-api:8000
DECISAO_AGENT_GOVERNANCE_AGENT_ID=<id returned by the canonical demo seed>

# Production:
DECISAO_AGENT_GOVERNANCE_BEARER_TOKEN=<workload identity token>

# Local/demo alternative only:
DECISAO_AGENT_GOVERNANCE_DEV_USER_ID=demo.requester

DECISAO_AGENT_GOVERNANCE_TIMEOUT_SECONDS=5
DECISAO_AGENT_GOVERNANCE_MAX_RESPONSE_BYTES=262144
```

Enable OpenTelemetry using the existing `a2a-otel-kit` environment contract:

```env
A2A_OTEL_ENABLED=true
A2A_OTEL_OTLP_ENDPOINT=http://otel-collector:4318/v1/traces
A2A_OTEL_OTLP_TIMEOUT_SECONDS=5
DECISAO_AGENT_ENV=demo
```

The client never forwards the A2A request body, arbitrary headers, API keys or
customer content to telemetry. Only W3C `traceparent`/`tracestate` are
propagated.

The Governance routing-decision ID is the durable audit correlation identifier;
the trace ID remains operational telemetry.
