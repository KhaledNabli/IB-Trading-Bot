# IB Trading Bot

Historical TypeScript prototype for an Interactive Brokers trading-bot project.

## Current state

The repository currently contains an Express server scaffold. Despite the project name and the `ib-tws-api` dependency, the checked-in application does not connect to Interactive Brokers, consume market data, or place orders.

This project has not been maintained since 2021 and should be treated as an experiment, not trading software.

## Run locally

```bash
npm install
npm run dev
```

The example server listens on `http://localhost:3000`. `npm start` compiles the TypeScript source into `dist/` before starting it.

## Limitations

- No brokerage integration is implemented.
- No trading strategy or risk controls are implemented.
- No automated tests are present.
- The dependency versions are historical and may require an older Node.js environment.

Do not use this repository to make financial decisions or submit real orders.
