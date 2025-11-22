```text
ecommerce-web-automation/
├── .github/
│   └── workflows/
│       ├── full-pipeline.yml      # 🚀 Full CI/CD pipeline
│       ├── qodana_code_quality.yml # 📊 Code quality analysis
│       └── smart-docker-pipeline.yml # 🐳 Docker build & deployment
├── config/                        # ⚙️ Configuration management
│   ├── settings.py               # Global test settings
│   └── __init__.py
├── data/                         # 📁 Test data management
│   ├── api_endpoints.py         # API endpoints configuration
│   ├── data_manager.py          # Data handling utilities
│   ├── data_manager.json        # Test data sets
│   └── __init__.py
├── pages/                        # 🎯 Page Object Model
│   ├── base_page.py             # Base page class
│   ├── locators.py              # Centralized locators
│   ├── main_page.py             # Main page actions
│   ├── auth_page.py             # Authentication flows
│   ├── login_page.py            # Login functionality
│   ├── account_page.py          # User account operations
│   ├── catalog_page.py          # Product catalog
│   ├── product_page.py          # Product details
│   ├── basket_page.py           # Shopping cart
│   ├── checkout_page.py         # Checkout process
│   └── __init__.py
├── tests/                        # 🧪 Test suites
│   ├── api/                     # 🔌 API testing
│   │   ├── test_login_api.py
│   │   ├── test_basket_api.py
│   │   ├── conftest.py
│   │   └── __init__.py
│   ├── e2e/                     # 🔗 End-to-end tests
│   │   ├── test_smoke.py        # Critical path tests
│   │   ├── test_order_flow.py   # Complete order journey
│   │   └── __init__.py
│   └── ui/                      # 🖥️ UI testing
│       ├── functional/          # 🔧 Functional tests
│       │   ├── test_login_functional.py
│       │   ├── test_registration_functional.py
│       │   └── __init__.py
│       ├── regression/          # 📈 Regression tests
│       │   ├── test_login_regression.py
│       │   └── __init__.py
│       ├── smoke/               # 💨 Smoke tests
│       │   ├── test_auth_smoke.py
│       │   ├── test_login_smoke.py
│       │   └── __init__.py
│       ├── test_auth.py         # Authentication tests
│       ├── test_main_page.py    # Main page tests
│       ├── test_catalog.py      # Catalog tests
│       ├── test_basket_page.py  # Cart tests
│       └── __init__.py
├── utils/                       # 🛠️ Utilities & helpers
│   ├── api_client.py           # API client wrapper
│   ├── helpers.py              # Common utilities
│   ├── locators.py             # Locator strategies
│   └── __init__.py
├── logs/                       # 📋 Execution logs
├── screenshots/               # 🖼️ Test screenshots
├── requirements.txt           # Python dependencies
├── pytest.ini                # Pytest configuration
└── README.md                 # Project documentation
```