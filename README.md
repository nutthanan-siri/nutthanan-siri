# QA Playwright Assignment - SauceDemo Automation

## 🎯 Test Automation Strategy

### Hybrid Approach: API + UI
- **API Testing**: Use for data setup, state management, and backend validation (fast, reliable)
- **UI Testing**: Focus on critical user journeys that require visual validation
- **Why Hybrid?**: Maximizes coverage while minimizing execution time and flakiness

### Critical Scenarios Covered
1. **Authentication Flow**
   - ✅ Valid login (Happy path)
   - ✅ Invalid credentials handling
   
2. **Shopping Cart Journey**
   - ✅ Add item to cart
   - ✅ Cart persistence after page reload
   - ✅ Cart badge counter validation

---

## 🚫 Section D1: What NOT to Automate

### 1. **CAPTCHA & Bot Detection**
**Why:** Designed to block automation. Attempting to bypass violates terms of service and creates brittle tests.

### 2. **Third-Party Payment Gateways**
**Why:** External dependencies outside our control. Use mocks/stubs instead. Real transactions risk financial issues and rate limits.

### 3. **Pixel-Perfect Visual Design**
**Why:** High maintenance cost with low ROI. Minor CSS changes break tests. Use visual regression tools sparingly for critical pages only.

---

## 🚀 How to Run

### Local Execution
```bash
# Install dependencies
npm install

# Run tests
npm test

# Run with UI mode
npm run test:ui

# View report
npm run report
```

### Docker Execution
```bash
# Run tests in Docker
docker-compose up --build

# View results in ./playwright-report
```

---

## 📁 Project Structure
```
qa-playwright-assignment/
├── tests/e2e/          # E2E test specs
├── docker/             # Docker configuration
├── playwright.config.ts # Playwright settings
└── docker-compose.yml  # Container orchestration
```

---

## 🔧 Tech Stack
- **Framework**: Playwright v1.40
- **Language**: TypeScript
- **CI/CD**: Configured for GitHub Actions
- **Containerization**: Docker + Docker Compose
