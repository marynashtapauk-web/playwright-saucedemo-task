Markdown
# Playwright Automation Project - SauceDemo Login

This repository contains automated tests for the login functionality of the SauceDemo website, built using **Playwright** and **TypeScript** with the **Page Object Model (POM)** design pattern.

## Prerequisites
Before running the tests, make sure you have the following installed:
* [Node.js](https://nodejs.org/) (v18 or higher recommended)

## Installation & Dependencies
1. Clone this repository to your local machine.
2. Open your terminal in the project folder and install the dependencies:
```bash
npm install

1. Install the required Playwright browsers:
Bash
npx playwright install

2. Running the Tests
You can run the tests in both headless and headed modes:

Run tests in Headless mode (Default / background execution):
Bash
npx playwright test

Run tests in Headed mode (With visible browser UI):
Bash
npx playwright test --headed

To view the HTML test report after execution:
Bash
npx playwright show-report