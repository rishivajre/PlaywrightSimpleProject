# Playwright Simple Demo Project

This is a simple demo project using [Playwright](https://playwright.dev/) for end-to-end testing. It demonstrates basic test automation for a sample Todo application.

## Features
- Automated UI tests using Playwright
- Cross-browser testing (Chromium, Firefox, WebKit)
- Easy to run and extend

## Getting Started

### Prerequisites
- Node.js (v16 or above recommended)
- npm (comes with Node.js)

### Installation
```
npm install
```

### Running Tests
```
npx playwright test
```

### Viewing Reports
After running tests, view the HTML report:
```
npx playwright show-report
```

## Project Structure
- `tests/` - Contains Playwright test specs
- `playwright.config.js` - Playwright configuration
- `playwright-report/` - Test reports
- `test-results/` - Test artifacts (traces, screenshots, etc.)

## Learn More
- [Playwright Documentation](https://playwright.dev/docs/intro)

---

Feel free to use or extend this project for your own automation learning or portfolio!
