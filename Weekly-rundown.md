The scope is 10 weeks and that's to leave in some buffer time.

# Week 1
This week will be focused around laying out the basic infrastructur, implementing the Oauth flow through GitHub Oauth App and laying down the base of the GitHub App integration.

- [ ] Repo initialization (`api` - Loopback4, `web-client` - Angular, `mobile-client` - Flutter)
- [ ] Database connection (db-migrate and a new postgres loopback datasource)
- [ ] Basic CI (lint + test)
- [ ] Vitest setup (loopback uses mocha by default, I prefer Vitest)
- [ ] Oauth flow project (will be detailed seperately, involves a basic UI for both the web-client and the mobile-client)
- [ ] GitHub App Integration project (will be detailed seperately)

### Acceptance
- Logging in from each client is possible
- The API can receive webhook events from GitHub with deduping

# Week 2
The second week will be focused around the Playwright Interface. It will be later used by the agent to execute the tests.

- [ ] Browser worker architecture and lifecycle design
- [ ] Playwright browser/context lifecycle
- [ ] Test run domain model and persistence
- [ ] Browser action interface
  - navigate
  - click
  - fill
  - select
  - scroll
  - wait
- [ ] Page state extraction
- [ ] Interactive element representation
- [ ] Screenshot capture
- [ ] Console event collection
- [ ] Network request/response collection
- [ ] Execution limits (timeout, max actions)
- [ ] Cancellation
- [ ] Basic run detail UI in the web client

### Acceptance

- A test run can be created through the API
- A run can execute a predefined sequence of browser actions
- Browser state can be queried after every action
- Screenshots, console events and network events are persisted
- A running test can be cancelled

# Week 3
This week will focus on implementing the first autonomous bug reproduction
agent on top of the Playwright interface.

- [ ] Agent loop design
- [ ] Tool definitions based on the Playwright interface
- [ ] Issue context -> reproduction objective generation
- [ ] Page state → agent context representation
- [ ] Agent action history
- [ ] Loop/stuck detection
- [ ] Token/action/time budgets
- [ ] Reproduction outcome model
  - reproduced
  - not reproduced
  - inconclusive
- [ ] Structured reproduction report generation
- [ ] Agent run UI / action timeline

### Acceptance
- Given a URL and natural-language bug description, Relay can autonomously
  interact with the application
- The agent terminates with a structured outcome
- Every browser action is observable and persisted
- Infinite/repeated action loops are bounded