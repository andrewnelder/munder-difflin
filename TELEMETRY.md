# Telemetry

Munder Difflin has no usage telemetry. Nothing about how the app is used (launches,
agents started, messages sent, features used, session length) is reported anywhere.
There is no analytics client and no install identifier is created or read, so there
is nothing to opt out of.

Earlier builds sent a small set of anonymous usage events to PostHog, behind a
setting and the `DO_NOT_TRACK` variable. That client and its setting were removed.

## The loopback collector

One module keeps the name and never leaves the machine: `src/main/telemetry.ts`
listens on `127.0.0.1` only. Claude Code agents are pointed at it, and the token and
cost figures it reads there feed the cost meter and the circuit breaker. It makes no
outbound connection of its own.

## Other network use

Removing telemetry changes nothing else about what reaches the network. The agent
engines talk to their own vendors, and each optional feature (the update notice,
Slack, webhooks, the tunnel, voice, the integration broker) connects as before.
