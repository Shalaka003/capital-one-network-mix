# Acceptance explorer · Capital One

**Explain a network dip before escalating it.** A network analyst can hold segment weights constant and see how much of an acceptance change remains.

[Open the interactive concept](https://shalaka003.github.io/capital-one-network-mix/) · [One-page proposal](brief.pdf) · [Product reference](https://www.discoverglobalnetwork.com/solutions/enable-payments/accept-discover-network/)

![Interactive preview of Acceptance explorer](preview.png)

## Try both paths

Start in **Network monitor · Two segments**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Reweight baseline | At the current mix the baseline is 83%. The apparent decline is fully explained by the mix change. |
| Isolate segment change | A 5.2 percentage point gap remains after adjustment. Send the segment breakdown to partner analytics. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

At 95% and 80% segment baselines, shifting from an 80/20 to a 20/80 mix takes the combined rate from 92% to 83% with no within-segment decline. Use unique completed attempts and report unresolved outcomes separately. This measure does not establish issuer fault.

## Pilot and rollback

**Primary measure** · Acceptance gap at constant mix

Reconcile seven days of mature partner records by market and channel. Compare accepted attempts per completed attempt and monitor missing outcomes. Escalate a gap over one point with redacted examples. Suppress the comparison if segment definitions or reporting windows differ.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Capital One. No production connections, transactions or live writes.
