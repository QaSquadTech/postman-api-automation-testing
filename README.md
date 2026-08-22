# Postman API Automation Testing

A streamlined API automation test suite for the **Grocery Store API** using **Postman CLI** for continuous testing and CI/CD automation.

**API:** `https://simple-grocery-store-api.click`

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** v14+ | **npm** v6+
- **Postman CLI** (latest)

### Install Postman CLI
```bash
npm install -g @postman/cli
postman --version
```

### Run Tests Locally
```bash
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml
```

---

## 📋 Features

✅ **Full API Coverage** - Authentication, products, cart, orders  
✅ **Multiple Environments** - SIT, UAT, Production ready  
✅ **CI/CD Ready** - GitHub Actions & Jenkins integration  
✅ **Data-Driven Testing** - CSV parameterization support  
✅ **Comprehensive Reports** - CLI, JSON, HTML outputs  
✅ **Global Variables** - Shared workspace variables  
✅ **API Specs & Mocks** - OpenAPI specs and mock servers  

---

## 📁 Project Structure

```
postman-api-automation-testing/
├── postman/
│   ├── collections/grocery-store-apis/     # Test requests
│   ├── environments/sit.environment.yaml    # SIT config
│   ├── globals/workspace.globals.yaml       # Global vars
│   ├── flows/                               # Workflows
│   ├── specs/                               # API specs
│   └── mocks/                               # Mock servers
├── .github/workflows/api-tests.yml          # GitHub Actions
└── README.md
```

---

## 🧪 Running Tests

### Command Line (Postman CLI)
```bash
# Basic run
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml

# With reports
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml \
  --reporters cli,json,html \
  --reporter-html-export ./reports/test-report.html

# Multiple iterations
postman collection run postman/collections/grocery-store-apis \
  --environment postman/environments/sit.environment.yaml \
  --iterations 5
```

### In Postman Desktop
1. Open Postman
2. Import collection from `postman/collections/grocery-store-apis/`
3. Select **SIT** environment
4. Click **Run** or execute individual requests

---

## 🔄 CI/CD Integration

### GitHub Actions (`.github/workflows/api-tests.yml`)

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
      - uses: actions/checkout@v4
      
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
      
      - name: Upload Test Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: postman-test-results
          path: reports/
```
---

## 📦 Test Collections

| Collection | Endpoint | Purpose |
|-----------|----------|---------|
| **Auth** | `POST /api/auth/users/login` | Get authentication token |
| **Products** | `GET /api/products` | Retrieve all products |
| **Cart** | `POST /api/carts` | Create shopping cart |
| **Add Item** | `POST /api/carts/{cartId}/items` | Add items to cart |
| **Verify** | `GET /api/carts/{cartId}/items` | Verify cart contents |
| **Order** | `POST /api/orders` | Place order |

---

## 📊 Test Execution Flow

```
Auth Token → Get Products → Create Cart → Add Items → Verify Items → Create Order
    ✅           ✅            ✅           ✅           ✅            ✅
```

---

## 📈 Test Reports

After execution, reports are available in:

- **CLI Output** - Terminal console results
- **JSON Report** - `./reports/results.json` (machine-readable)
- **HTML Report** - `./reports/test-report.html` (visual dashboard)

**GitHub Actions:** Download reports from Actions → Artifacts → `postman-test-results`

---

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| Postman CLI not found | `npm install -g @postman/cli` |
| Request timeout | Add `--timeout-request 10000` flag |
| Env variables not loading | Verify YAML syntax in environment file |
| Collection run fails | Check API endpoint is accessible |

---

## 📝 Best Practices

1. **Use Environments** - Keep configs separate from collections
2. **Global Variables** - Share data across requests
3. **Pre-request Scripts** - Setup data before requests
4. **Test Scripts** - Validate responses and assertions
5. **Version Control** - Commit collections, exclude `.env` files
6. **Regular Runs** - Execute tests in CI/CD on every commit

---

## 🤝 Contributing

1. Create feature branch: `git checkout -b feature/your-feature`
2. Make changes and test locally
3. Commit: `git commit -m "Add: description"`
4. Push: `git push origin feature/your-feature`
5. Create Pull Request

---

## 📄 License

MIT License © 2026 QA Squad

---

## 📞 Support

- **Postman Docs:** [learning.postman.com](https://learning.postman.com/)
- **Postman CLI:** [postman.com/downloads/postman-cli](https://www.postman.com/downloads/postman-cli/)
- **GitHub Issues:** Create an issue in this repository

---

**Last Updated:** August 2026 | **Maintainer:** QA Squad
