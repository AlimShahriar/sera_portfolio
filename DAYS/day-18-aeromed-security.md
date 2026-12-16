<!-- Source: 438c8736-a2e2-8107-9abd-c076e135f1b1 | Day 18 — AeroMed Security & State Management -->

# Day 18 — AeroMed Security & State Management

Make the order workflow enforce permissions and valid state transitions.

## Tasks

- [ ] Define who can create, view, update and cancel orders.
- [ ] Enforce permissions on the backend, not only in the UI.
- [ ] Validate every order-state transition.
- [ ] Prevent unauthorized access to another user's order.
- [ ] Add tests for forbidden and invalid requests.
- [ ] Review secrets, logs and error responses.

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Playwright](https://playwright.dev/docs/intro)

## Required output

A security-reviewed order workflow with tests for permissions and invalid transitions.
