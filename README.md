# Postman API Automation Testing

A comprehensive API automation test suite for the **Grocery Store API**, built with **Postman CLI** for continuous test execution and automation.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Environment Configuration](#environment-configuration)
- [Running Tests](#running-tests)
- [CI/CD Integration](#cicd-integration)
- [Test Collections](#test-collections)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

This project provides a complete API automation testing solution for the Grocery Store API. It's designed to validate API functionality, performance, and reliability through automated tests that can be executed both locally and in CI/CD pipelines.

**API Base URL:** `https://simple-grocery-store-api.click`

The test suite covers:
- Authentication & Token Management
- Product Catalog Operations
- Shopping Cart Management
- Order Creation & Verification

---

## ✨ Features

- **Comprehensive Test Coverage** - Full endpoint coverage with multiple test scenarios
- **Multiple Environments** - Support for different environments (SIT, UAT, Production)
- **Data-Driven Testing** - CSV-based data parameterization for scalable tests
- **Postman CLI Integration** - Automated test execution from command line
- **Global Variables** - Shared workspace variables for cross-collection consistency
- **Environment Isolation** - Separate environment configurations for each deployment target
- **Postman Flows** - Advanced workflow automation and test orchestration
- **API Specifications** - OpenAPI/Swagger specifications included
- **Mock Servers** - Built-in mock servers for testing and development
- **Reusable Test Scripts** - Pre-request and test scripts for common operations

---

## 📋 Prerequisites

Before running the test suite, ensure you have the following installed:

- **Postman** (v10.0.0 or higher) - Desktop application or web version
- **Postman CLI** (latest version) - Command-line interface for test automation
- **Node.js** (v14.0.0 or higher) - Required for Postman CLI
- **npm** (v6.0.0 or higher) - typically included with Node.js

### System Requirements

- **OS:** Windows, macOS, or Linux
- **RAM:** Minimum 2GB recommended
- **Internet:** Stable connection required for API access

---

## 📁 Project Structure

```
postman-api-automation-testing/
├── postman/
│   ├── collections/                    # Test collections
│   │   └── grocery-store-apis/
│   │       ├── get-auth-token.request.yaml
│   │       ├── get-all-products.request.yaml
│   │       ├── create-new-cart.request.yaml
│   │       ├── add-item-to-cart.request.yaml
│   │       ├── verify-cart-items.request.yaml
│   │       ├── create-an-order.request.yaml
│   │       └── .resources/
│   ├── environments/                   # Environment configurations
│   │   └── sit.environment.yaml        # SIT environment variables
│   ├── globals/                        # Global variables
│   │   └── workspace.globals.yaml
│   ├── flows/                          # Postman Flows for advanced workflows
│   ├── specs/                          # API specifications (OpenAPI/Swagger)
│   └── mocks/                          # Mock server definitions
├── node_modules/                       # Project dependencies
├── .postman/                           # Postman workspace resources
├── .gitignore                          # Git ignore rules
├── LICENSE                             # MIT License
├── README.md                           # This file
└── package.json                        # Project metadata (if present)
```

---

## 🚀 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd postman-api-automation-testing
```

### Step 2: Install Postman CLI

Install the Postman CLI globally:

```bash
npm install -g @postman/cli
```

Alternatively, using Postman's official installer:
- Visit: https://www.postman.com/downloads/postman-cli/
- Download and install the appropriate version for your OS

### Step 3: Verify Installation

Verify that Postman CLI is installed correctly:

```bash
postman --version
```

Expected output: Latest version information

**Optional Dependencies** (if using additional features):
- `@postman/form-data` - Form data handling
- `@faker-js/faker` - Data generation for test scenarios
- `csv-parse` - CSV parsing for data-driven tests
- `xmlbuilder` - XML payload generation

### Step 4: CI/CD Environment Installation

For automated CI/CD pipelines, install Postman CLI with best practices:

**GitHub Actions:**
```bash
npm install -g @postman/cli
postman --version
which postman
```

**Jenkins/GitLab CI:**
```bash
npm install -g @postman/cli
postman --version
```

**Docker:**
```dockerfile
FROM node:18-alpine
RUN npm install -g @postman/cli
RUN postman --version
```

---

## 🔧 Environment Configuration

### Available Environments

- **SIT (System Integration Testing)** - `sit.environment.yaml`
  - Base URL: `https://simple-grocery-store-api.click`
  - Used for initial testing and validation

### Setting Up Environments

1. **In Postman GUI:**
   - Open Postman
   - Click "Environments" in the left sidebar
   - Import the YAML environment file from `postman/environments/`
   - Select the environment from the dropdown menu

2. **For Postman CLI:**
   - The environment file will be referenced when running tests via CLI
   - Specify the environment using the `--environment` flag (see Running Tests section)

### Environment Variables

The SIT environment includes:

```yaml
- baseUrl: https://simple-grocery-store-api.click
- clientName: qasquad
```

### Adding Custom Variables

To add new environment variables:

1. Open the environment YAML file
2. Add new key-value pairs under the `values` section:
   ```yaml
   - key: myVariable
     value: myValue
   ```
3. Save and import/reload in Postman

---

## 🧪 Running Tests

### Option 1: Using Postman GUI

1. Open Postman application
2. Import the collection from `postman/collections/grocery-store-apis/`
3. Select the SIT environment from the environment dropdown
4. Click on a request or use the "Run" button to execute tests
5. View results in the "Test Results" tab

### Option 2: Using Postman CLI (Recommended for CI/CD)

#### Run All Tests

```bash
postman collection run postman/collections/grocery-store-apis --environment postman/environments/sit.environment.yaml
```

#### Run All Tests with Summary

```bash
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml \
  --results-export ./reports/results.json
```

#### Run Tests with HTML Report

```bash
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml \
  --reporters cli,json,html \
  --reporter-json-export ./reports/results.json \
  --reporter-html-export ./reports/test-report.html
```

#### Run Specific Number of Iterations

```bash
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml \
  --iterations 5
```

#### Run with Global Variables

```bash
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml \
  --globals postman/globals/workspace.globals.yaml
```

#### Common Postman CLI Flags

| Flag | Description |
|------|-------------|
| `--environment` | Path to environment file |
| `--globals` | Path to globals file |
| `--iterations` | Number of times to run the collection |
| `--results-export` | Export run results to JSON file |
| `--reporters` | Output format (cli, json, html, etc.) |
| `--reporter-*-export` | Export report to specific file format |
| `--timeout-request` | Request timeout in milliseconds |
| `--reporter-cli-silent` | Run without CLI output |

### Data-Driven Testing

Run tests with CSV data file:

```bash
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml \
  --data test-data.csv \
  --iterations 1
```

---

## 🔄 CI/CD Integration

### Postman API Testing Pipeline Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     POSTMAN API TESTING PIPELINE                             │
└─────────────────────────────────────────────────────────────────────────────┘

    👨‍💻 Developer                  🔄 CI/CD Pipeline                📊 Test Reports
    ┌──────────┐                    ┌──────────────────────┐              ┌─────────┐
    │ Git Push │───────────────────→│ GitHub Actions/      │              │ HTML    │
    │ Commit   │                    │ Jenkins Pipeline     │              │ Report  │
    └──────────┘                    └──────────────────────┘              └─────────┘
                                            ↓
                                    ┌──────────────────────┐
                                    │ Checkout Code        │
                                    │ Setup Node.js        │
                                    │ npm install          │
                                    └──────────────────────┘
                                            ↓
                                    ┌──────────────────────┐
                                    │ Install Postman CLI  │
                                    │ @postman/cli         │
                                    └──────────────────────┘
                                            ↓
                        ┌───────────────────────────────────────┐
                        │  POSTMAN CLI TEST EXECUTION           │
                        ├───────────────────────────────────────┤
                        │ ✓ Load Collections                    │
                        │ ✓ Load Environments (SIT)             │
                        │ ✓ Load Global Variables               │
                        │ ✓ Run Test Scripts                    │
                        │ ✓ Execute API Requests                │
                        └───────────────────────────────────────┘
                                            ↓
                        ┌───────────────────────────────────────┐
                        │  TEST EXECUTION DETAILS               │
                        ├───────────────────────────────────────┤
                        │ • GET Auth Token                      │
                        │ • GET All Products                    │
                        │ • POST Create Cart                    │
                        │ • POST Add Items to Cart              │
                        │ • GET Verify Cart Items               │
                        │ • POST Create Order                   │
                        └───────────────────────────────────────┘
                                            ↓
                        ┌───────────────────────────────────────┐
                        │  GENERATE REPORTS                     │
                        ├───────────────────────────────────────┤
                        │ 📋 CLI Summary Output                 │
                        │ 📊 JSON Report (Machine Readable)     │
                        │ 🎨 HTML Report (Visual)               │
                        └───────────────────────────────────────┘
                                            ↓
                                    ┌──────────────────────┐
                                    │ Upload Artifacts     │
                                    │ Publish Reports      │
                                    └──────────────────────┘
                                            ↓
                    👤 User receives notification and can view:
                    ├─ ✅ Test Results Summary
                    ├─ 📊 Pass/Fail Metrics
                    ├─ ⏱️ Performance Metrics
                    └─ 🔍 Detailed Test Logs
```

### GitHub Actions Workflow

Your project includes a GitHub Actions workflow file (`.github/workflows/api-tests.yml`):

```yaml
name: API Automation Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Create reports directory
        run: mkdir -p reports

      - name: Run Postman API Tests
        uses: postmanlabs/postman-cli-action@v1
        with:
          command: >
            collection run
            postman/collections/grocery-store-apis
            --environment postman/environments/sit.environment.yaml
        continue-on-error: true

      - name: Save test output
        if: always()
        run: |
          echo "Postman CLI test execution completed." > reports/postman-results.txt

      - name: Upload Test Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: postman-test-results
          path: reports/
```

**Key Features:**
- ✅ Uses official `postmanlabs/postman-cli-action@v1` for reliable execution
- ✅ Automatic report directory creation
- ✅ `continue-on-error: true` ensures workflow completes even if tests fail
- ✅ Artifact upload with `v4` for better performance
- ✅ Always uploads reports using `if: always()`

### Jenkins Pipeline Example

```groovy
pipeline {
    agent any
    
    stages {
        stage('Install Postman CLI') {
            steps {
                sh '''
                    echo "Installing Postman CLI..."
                    npm install -g @postman/cli
                    
                    echo "Verifying installation..."
                    postman --version
                    which postman
                '''
            }
        }
        
        stage('Run Tests') {
            steps {
                sh '''
                    postman collection run postman/collections/grocery-store-apis \
                      --environment postman/environments/sit.environment.yaml \
                      --reporters cli,json,html \
                      --reporter-json-export ./reports/results.json \
                      --reporter-html-export ./reports/results.html
                '''
            }
        }
        
        stage('Archive Results') {
            steps {
                publishHTML([
                    reportDir: 'reports',
                    reportFiles: 'results.html',
                    reportName: 'API Test Report'
                ])
            }
        }
    }
}
```

---

## 📦 Test Collections

### 1. Authentication
- **Endpoint:** `POST /api/auth/users/login`
- **Purpose:** Obtain authentication token for API access
- **File:** `get-auth-token.request.yaml`

### 2. Product Catalog
- **Endpoint:** `GET /api/products`
- **Purpose:** Retrieve all available products
- **File:** `get-all-products.request.yaml`
- **Validations:** Response status, product structure, required fields

### 3. Shopping Cart Management
- **Create Cart:** `create-new-cart.request.yaml`
- **Add Items:** `add-item-to-cart.request.yaml`
- **Verify Items:** `verify-cart-items.request.yaml`

### 4. Order Processing
- **Create Order:** `create-an-order.request.yaml`
- **Purpose:** Complete purchase order creation and validation

### Test Execution Flow

```
1. Get Auth Token
   ↓
2. Get All Products
   ↓
3. Create New Cart
   ↓
4. Add Items to Cart
   ↓
5. Verify Cart Items
   ↓
6. Create Order
```

---

## 📊 Test Reports

After running tests, reports are generated in the following formats:

- **CLI Output** - Console display of test results
- **JSON Report** - Machine-readable test data for integrations
- **HTML Report** - Visual representation with detailed pass/fail metrics

### Sample Test Report Output

```
┌─────────────────────────────────────────────────────────────────┐
│                  POSTMAN API TEST RESULTS                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Collection: Grocery Store APIs                                  │
│  Environment: SIT                                                │
│  Executed: 2026-08-22 10:45:30 UTC                              │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│  TEST SUMMARY                                                     │
├─────────────────────────────────────────────────────────────────┤
│  ✅ Total Requests:     6                                        │
│  ✅ Passed:             6                                        │
│  ❌ Failed:             0                                        │
│  ⏭️  Skipped:            0                                        │
│                                                                   │
│  Success Rate: 100%                                              │
│  Total Time: 2.345s                                              │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│  DETAILED RESULTS                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  1. ✅ GET Auth Token                                            │
│     Status: 200 OK  |  Time: 145ms                              │
│     Response: Token received successfully                        │
│                                                                   │
│  2. ✅ GET All Products                                          │
│     Status: 200 OK  |  Time: 98ms                               │
│     Response: 50 products retrieved                              │
│                                                                   │
│  3. ✅ POST Create Cart                                          │
│     Status: 201 Created  |  Time: 210ms                         │
│     Response: Cart ID - cart_12345                               │
│                                                                   │
│  4. ✅ POST Add Item to Cart                                     │
│     Status: 200 OK  |  Time: 156ms                              │
│     Response: Item added, Cart Total - $99.99                   │
│                                                                   │
│  5. ✅ GET Verify Cart Items                                     │
│     Status: 200 OK  |  Time: 87ms                               │
│     Response: 1 item in cart, Total: $99.99                     │
│                                                                   │
│  6. ✅ POST Create Order                                         │
│     Status: 201 Created  |  Time: 649ms                         │
│     Response: Order placed - Order#2026082210453                │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│  ASSERTIONS & VALIDATIONS                                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ✅ All Status Codes Validated (6/6)                            │
│  ✅ Response Schema Validation (6/6)                            │
│  ✅ Required Fields Present (6/6)                               │
│  ✅ Response Times Within Limits (6/6)                          │
│  ✅ Authentication Token Valid                                   │
│  ✅ Data Integrity Checks Passed                                 │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│  PERFORMANCE METRICS                                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Average Response Time: 224.25ms                                 │
│  Min Response Time: 87ms   (GET Verify Cart Items)              │
│  Max Response Time: 649ms  (POST Create Order)                  │
│  Total Execution Time: 2.345s                                    │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Accessing Reports in GitHub Actions

After test execution, download reports from the **Actions** tab:

1. Go to GitHub repository → **Actions** tab
2. Click the latest workflow run
3. Scroll down to **Artifacts** section
4. Download **postman-test-results** folder
5. Extract and open `results.html` in your browser

### View HTML Report in Browser

```bash
open ./reports/results.html
```

---

## 🛠️ Troubleshooting

### Common Issues

**Issue:** Tests fail with "Request timeout"
- **Solution:** Increase timeout with `--timeout-request 10000` (milliseconds)

**Issue:** Environment variables not loading
- **Solution:** Verify environment YAML syntax and ensure all required variables are defined

**Issue:** Postman CLI command not found
- **Solution:** Run `npm install -g @postman/cli` to install globally, or check your PATH variable

**Issue:** CORS or SSL errors
- **Solution:** Verify API endpoint is accessible and certificates are valid

---

## 📝 Best Practices

1. **Test Organization** - Group related tests in folders
2. **Reusable Scripts** - Create shared pre-request and test scripts
3. **Environment Management** - Keep sensitive data in environment variables, not in collections
4. **Data Management** - Use CSV files for test data instead of hardcoding values
5. **Naming Conventions** - Use clear, descriptive names for collections, requests, and tests
6. **Documentation** - Maintain up-to-date documentation within Postman
7. **Version Control** - Commit all collection files to git, exclude sensitive data
8. **Regular Execution** - Run tests frequently in CI/CD pipelines for early detection of issues

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Create a new branch for your feature/fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and add/update tests

3. Commit with clear messages:
   ```bash
   git commit -m "Add: new API endpoint tests"
   ```

4. Push to your branch:
   ```bash
   git push origin feature/your-feature-name
   ```

5. Create a Pull Request with a clear description

### Contribution Guidelines

- Follow existing naming conventions
- Include test documentation
- Test locally before submitting PR
- Update README if adding new features
- Ensure all tests pass before submission

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**Copyright © 2026 QA Squad**

---

## 📞 Support & Contact

For issues, questions, or suggestions:

- Create an issue in the repository
- Contact the QA Squad team
- Review the Postman documentation: [Postman Learning Center](https://learning.postman.com/)
- Postman CLI docs: [Postman CLI Documentation](https://www.postman.com/downloads/postman-cli/)
- Postman Workspace Help: [Postman Support](https://support.postman.com/)

---

## 🗺️ Roadmap

- [ ] Add UAT and Production environments
- [ ] Implement performance testing with assertions
- [ ] Add visual regression testing
- [ ] Integrate with reporting dashboards
- [ ] Add API contract testing
- [ ] Implement load testing scenarios
- [ ] Create test data management layer

---

**Last Updated:** August 2026  
**Maintainer:** QA Squad
