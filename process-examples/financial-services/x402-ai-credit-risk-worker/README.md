# Example: Autonomous AI Agent with x402 Spend Bounds

This example demonstrates how an enterprise workflow running on FINOS Fluxnova delegates a credit risk evaluation external task to an autonomous AI agent with **strict single-transaction and cumulative process spend ceilings**.

## Contents

- `credit-risk-assessment.bpmn` — BPMN 2.0 workflow with external task topic `ai-credit-assessment` and risk-score routing gateway.
- `client-sdk/` — Self-contained TypeScript example connector (`FluxnovaX402Connector`) and external task worker (`FluxnovaX402Worker`) with Fluxnova External Task REST helpers (`fetchAndLock`, `completeTask`, `handleFailure`).
- `index.ts` — Runnable end-to-end simulation demonstrating HTTP 402 negotiation, spend-policy enforcement, and SCITT audit variable binding (uses deterministic simulated settlement when no `signer` is configured).

> For Model Context Protocol (MCP) integration with Fluxnova, use the official plugin at [`finos/fluxnova-plugins/tree/main/agentic/mcp-server-plugin`](https://github.com/finos/fluxnova-plugins/tree/main/agentic/mcp-server-plugin).

## Workflow Architecture

1. **BPMN Engine**: Generates an external task on topic `ai-credit-assessment`.
2. **Fluxnova Worker**: Polls the topic and invokes the external AI agent API.
3. **HTTP 402 Negotiation**: The agent returns `HTTP 402 Payment Required` with a $0.05 fee.
4. **Spend Guard Enforcement**:
   - The worker verifies the $0.05 fee does not exceed `maxSingleSpendUsd` ($0.10).
   - The worker verifies the cumulative spend does not exceed `maxCumulativeSpendUsd` ($1.00).
5. **Execution & Audit Binding**: The worker settles the challenge and commits the SCITT L1 audit receipt (`x402ev/1:sha256:...`) to the process instance execution variables.

## Running the Example

```bash
cd process-examples/financial-services/x402-ai-credit-risk-worker/client-sdk
npm install
npm run build
npm test
npm run demo
```
