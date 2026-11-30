# Fluxnova x402 External Task Worker Example (`client-sdk`)

> Example TypeScript x402 HTTP Connector and External Task Worker for FINOS Fluxnova BPMN workflows.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![FINOS](https://img.shields.io/badge/FINOS-Project-green.svg)](https://finos.org)

## Overview

This self-contained example package demonstrates how a FINOS Fluxnova external task worker can delegate work to paid HTTP 402 AI agent endpoints under strict spend guardrails:

1. **Automated RFC 9110 HTTP 402 Negotiation**: Intercepts `402 Payment Required` challenges from external AI agents and paid APIs.
2. **Deterministic Spend Allowances**: Enforces hard ceilings on single-transaction spend (`maxSingleSpendUsd`), cumulative process instance budgets (`maxCumulativeSpendUsd`), and optional `allowedRails`.
3. **SCITT L1 Receipt Anchoring**: Records a transparency receipt anchor (`x402ev/1:sha256:...`) into the BPMN process instance execution variables. When no `signer` callback is supplied, settlement uses a deterministic local simulation for testing and demonstrations.
4. **Fluxnova External Task REST Helpers**: Includes `fetchAndLock`, `completeTask`, and `handleFailure` methods targeting `${engineUrl}/external-task/...`.

> For MCP server tooling against Fluxnova, see [`finos/fluxnova-plugins/tree/main/agentic/mcp-server-plugin`](https://github.com/finos/fluxnova-plugins/tree/main/agentic/mcp-server-plugin).

## Build, Test & Run

```bash
cd process-examples/financial-services/x402-ai-credit-risk-worker/client-sdk
npm install
npm run build
npm test
npm run demo
```

## Usage Example

```typescript
import { FluxnovaX402Worker } from './src/index.js';

const worker = new FluxnovaX402Worker({
  engineUrl: 'http://localhost:8080/engine-rest',
  workerId: 'credit-risk-agent-worker',
  topic: 'ai-credit-assessment',
  spendPolicy: {
    maxSingleSpendUsd: '0.10',
    maxCumulativeSpendUsd: '2.00',
    payerAddress: 'INSTITUTIONAL_PAYER_ACCOUNT_01'
  }
});

// Executes step, negotiates 402 challenge, and yields SCITT receipt variables
const result = await worker.executeTask(task, 'https://risk-agent.bank.com/assess');
console.log(result.variables.x402_settlement_scitt_anchor);
// -> { type: 'String', value: 'x402ev/1:sha256:...' }
```

## License

Apache-2.0. Copyright FINOS & Corrente Labs, Inc.
