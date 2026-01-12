# OpenTelemetry Node.js Instrumentation

## Installation

```bash
npm install github:QL-Yugesh-Gupta/observability-tool#development:otel-node
```

> **Note:** If dependencies are missing, run:
> ```bash
> cd node_modules/otel-node
> npm install
> cd ../..
> ```

## Usage

Create `otel.env` in your project root, then run:

```bash
node --import otel-node/instrumentation.js app.js
```
