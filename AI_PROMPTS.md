# AI Prompts Used in This Project

## Master Prompt (Initial Setup)

```
Act as a Senior QA Engineer completing a 90-minute technical assignment. 
My goal is to demonstrate an "Automation-first mindset" and "Leadership judgment".

Please help me generate a complete Playwright (TypeScript) automation project targeting the demo site: "https://www.saucedemo.com".

We need to complete the following sections based on the assignment requirements:

1. **Project Setup (Section B1 - Architecture):**
   - Suggest a professional folder structure (e.g., /tests/e2e, /docker, /utils).
   - Provide the content for `playwright.config.ts` configured for CI (headless, screenshots on failure).

2. **Core Automation (Section A - Strategy & Code):**
   - Write a test file `tests/e2e/auth.spec.ts`: Cover Login (Happy path) and Invalid Login.
   - Write a test file `tests/e2e/cart.spec.ts`: Cover "Find item -> Add to Cart -> Verify Cart Persistence (after reload)".
   - Use stable selectors (prefer data-test attributes if available, or robust CSS/Text selectors).

3. **Infrastructure (Section E - Docker):**
   - Create a `docker/Dockerfile` to run these tests.
   - Create a `docker-compose.yml` that allows running tests with a single command (e.g., `docker-compose up`).

4. **Documentation & Leadership (Section A & D):**
   - Generate a `README.md` that includes:
     - **Strategy:** Why we use a Hybrid approach (API for data setup + UI for critical user journeys).
     - **Scenarios:** List the critical paths covered.
     - **Leadership (Section D1):** A section titled "What NOT to Automate" listing 3 things (e.g., Captcha, 3rd party payments, pixel-perfect visuals) and why.
     - **How to run:** Instructions for Docker execution.
   - Generate a `AI_PROMPTS.md` template listing this prompt as the starting point.

Please provide the code for all files and the terminal commands to initialize the project.
```

---

## Follow-up Prompts (If Needed)

### For Missing Docker Files
```
Now, please generate the `Dockerfile` inside a `/docker` folder and a `docker-compose.yml` in the root directory to run these tests.
```

### For Missing Documentation
```
Generate the `README.md` file. Make sure to include the 'Section D1: What NOT to Automate' section explaining why we shouldn't automate Captchas and external Payment Gateways.
```

### For Selector Improvements
```
Refactor selectors to be more robust, avoid long xpaths. Prefer data-test attributes or stable CSS selectors.
```

---

## Notes
- All prompts designed to align with "Signal > Coverage" principle
- Focus on demonstrating Senior-level judgment over exhaustive test coverage
- Emphasize maintainability and CI/CD readiness
