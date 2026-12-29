# Contributing to GoodyPOS

Start with the [local setup](README.md#local-setup). Use a disposable database and fictional customers, suppliers and transactions.

## Report a bug

Open an issue with your operating system, Node.js version, database backend and steps to reproduce. Include the expected and actual results. For a stock or payment discrepancy, show the starting values and each transaction in order. Remove credentials and personal data from logs.

## Propose a change

1. Fork the repository and create a branch from main.
2. Keep the change focused. Add a regression test for a bug or an example for a documentation change.
3. Run the relevant [checks](README.md#checks). For vendor balances, run npm run test:api-rules. For checkout changes, check both the receipt total and the remaining stock.
4. Open a pull request explaining the problem, the change and which checks you ran. Mention any untested database backend. Include before and after screenshots for interface changes.

Keep secrets, local databases and real business records out of commits. Submit only material you have the right to contribute under the [Apache License 2.0](LICENSE).
