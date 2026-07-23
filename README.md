# CentralCloud shared specifications

This repository is the normative source for communications between the
Dashboard, the node installer, the Agent and CentralPanel. Implementations may
add fields only when the relevant schema allows them; they must not silently
change an existing field or error code.

- `enrollment-api.openapi.yaml`: node enrollment HTTP protocol.
- `agent-config.schema.json`: Agent YAML configuration represented as JSON.
- `agent-release-manifest.schema.json`: signed Agent release catalogue.
- `installer-state.schema.json`: resumable local installer state.
- `agent-api.md`, `centralpanel-runtime.md`: runtime contracts.
- `compatibility.md`, `security.md`, `errors.md`: cross-project invariants.

The protocol version is `1`. JSON Schema documents use draft 2020-12 and the
OpenAPI document uses OpenAPI 3.1.
