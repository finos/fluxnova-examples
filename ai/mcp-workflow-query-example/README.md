# MCP workflow query example

A Fluxnova Spring Boot application that exposes the process engine's query API as
[MCP](https://modelcontextprotocol.io/) tools using the
[`mcp-query-workflow`](https://github.com/finos/fluxnova-plugins/tree/main/agentic/mcp-query-workflow) plugin. An LLM
connected to the MCP server can answer questions such as *"Which orders have open incidents?"* or *"What is Alice
working on?"* without opening the Monitoring webapp or Control Center.

On start-up the application deploys an order fulfilment process and a discount decision table, then seeds three
orders:

| Order | Reviewer task | Credit check (external task) | Notes |
|---|---|---|---|
| `ORD-1001` | alice | waiting on topic `credit-check` | tier Gold |
| `ORD-1002` | bob | waiting on topic `credit-check` | tier Silver |
| `ORD-1003` | alice | waiting on topic `credit-check` | tier Bronze, **open incident** `paymentProviderUnavailable` |

## Requirements

- Java 21
- Maven 3.9+
- The `fluxnova-plugins` agentic modules in your local Maven repository. Until `mcp-query-workflow` is released, build
  them from [finos/fluxnova-plugins](https://github.com/finos/fluxnova-plugins):

  ```bash
  cd fluxnova-plugins/agentic
  mvn install -DskipTests -pl mcp-server-plugin,mcp-query-workflow -am
  ```

  If you build a different version, pass `-Dfluxnova-ai-plugins.version=<version>` to the commands below.

## Run

```bash
mvn spring-boot:run
```

- MCP endpoint (streamable HTTP): `http://localhost:8080/mcp`
- Fluxnova webapps (Monitoring, Tasklist, Admin): `http://localhost:8080/fluxnova/app/` (user `demo` / `demo`)

Set `example.seed-data=false` to start without the demo data.

### Connect an MCP client

With [MCP Inspector](https://github.com/modelcontextprotocol/inspector):

```bash
npx @modelcontextprotocol/inspector
```

Choose transport **Streamable HTTP**, URL `http://localhost:8080/mcp`, then **List Tools**. Try `queryIncidents` with
no arguments, or `queryTasks` with:

```json
{ "queryDto": { "assignee": "alice" } }
```

Any MCP-capable client (Claude Desktop, Claude Code, a Spring AI `ChatClient`, ...) can be pointed at the same URL.

## Configuration

See [`application.yaml`](src/main/resources/application.yaml). The query plugin is configured under
`fluxnova.mcp.query`:

```yaml
fluxnova:
  mcp:
    query:
      max-results: 50          # ceiling for any single tool call
      variable-values:
        enabled: true          # off by default in the plugin; on here for the seeded demo data
      tools:
        identity:
          enabled: true        # off by default in the plugin; on here for queryUsers/queryGroups/queryTenants
        exclude: querySchemaLog  # hide individual tools
        # history:
        #   enabled: false       # or switch off a whole engine service
```

The example exposes the plugin's default tool groups (repository, runtime, task, external task, history, management,
XML) plus the identity tools, and returns variable values. The authorization and filter tools stay off, as they are by
default, and so does case-service, which means no CMMN tools at all. The identity tools and variable values are
switched on only because this is a local demo with seeded data: MCP calls currently run without an engine user, so
authorization, tenant and restricted-variable checks are not applied. Read the plugin README's
[Security](https://github.com/finos/fluxnova-plugins/tree/main/agentic/mcp-query-workflow#security) section before
enabling them anywhere else.

The full list of tools and options is in the plugin's README.

## Tests

`McpWorkflowQueryE2ETest` starts the application on a random port and drives the tools through a real MCP client
(MCP Java SDK, streamable HTTP): tool discovery (service toggles and exclusions), process/decision definitions,
BPMN/DMN XML retrieval, process instances, incidents, runtime and historic variable values, user and external tasks,
history, users (no passwords), `maxResults` handling, and that the plugin does not override the host application's
configuration. No LLM is involved.

```bash
mvn verify
```
