# GoodyPOS

GoodyPOS is a TypeScript point-of-sale demo for retailers. It connects checkout, stock tracking and vendor balances so you can follow a sale from the shelf to the sales report.

[Try the demo](https://goodypos-demo-20260425.vercel.app) · [Contribute](CONTRIBUTING.md) · [License](LICENSE)

## Explore a consignment sale

Use the FreshMart sample data to explore how a retailer handles stock supplied on consignment.

1. Find a consignment item and note its stock level and supplier.
2. Sell one unit at checkout using sample data.
3. Compare the remaining stock, sales report and vendor balance with their values before the sale.

Use fictional data in the public demo. Keep real customer and payment information private.

## Local setup

Install Git, a current Node.js LTS release and npm. In a terminal, run

~~~sh
git clone https://github.com/Goody-c/goodypos-demo.git
cd goodypos-demo
npm ci
~~~

Review [.env.example](.env.example) for configuration options. Keep local settings in an untracked .env file. For PostgreSQL, follow the [database setup guide](POSTGRES_SETUP.md).

~~~sh
npm run dev
~~~

Open the local URL printed by the development server.

## Checks

Run checks against a disposable development database.

| Command | Purpose |
| --- | --- |
| npm run lint | Check TypeScript types |
| npm run test:api-rules | Test vendor payable rules |
| npm run build | Build the web client |
| npm run e2e | Run Playwright browser tests |

## Project layout

- [src](src/) contains the user interface.
- [server.ts](server.ts) starts the server. The server route and repository files handle business operations and data access.
- [serverDemoSeeder.ts](serverDemoSeeder.ts) defines the sample data.
- [tests](tests/) and [e2e](e2e/) contain automated checks.

## License

Copyright 2026 Goody POS. Licensed under the [Apache License, Version 2.0](LICENSE).
