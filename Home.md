# 🏠 Ecommerce Web Automation Wiki

[![CI](https://github.com/MaryRes/ecommerce-web-automation/actions/workflows/full-pipeline.yml/badge.svg)](https://github.com/MaryRes/ecommerce-web-automation/actions)
[![Docker](https://img.shields.io/badge/Docker-Automated-blue?logo=docker)]()
[![Python](https://img.shields.io/badge/Python-3.12.3-blue)]()
[![Pytest](https://img.shields.io/badge/pytest-8.4.1-green)]()
[![Selenium](https://img.shields.io/badge/selenium-4.34.2-orange)]()
[![Allure](https://img.shields.io/badge/allure-2.15.0-red)]()
[![License](https://img.shields.io/badge/license-MIT-lightgrey)]()

Welcome to the Ecommerce Web Automation project documentation.

## Quick Navigation

- **[Test Documentation](Test-Documentation)** - What we test
- **[Installation Guide](Installation-&-Setup)** - How to set up  
- **[Docker Guide](Docker-Guide)** - Containerized testing
- **[Running Tests](Running-Tests)** - Execution commands
- **[Architecture](Architecture)** - Project structure

## About This Project

Automated test suite for e-commerce website verification using Python and Selenium WebDriver.

### Key Features
- ✅ User authentication (login/logout)
- ✅ Product search and filtering
- ✅ Shopping cart management
- ✅ Checkout process  
- ✅ Order management
- ✅ Docker support
- ✅ CI/CD with GitHub Actions

### Tech Stack
- **Language:** Python 3.12.3
- **Testing:** pytest + Selenium WebDriver
- **Reporting:** Allure Framework
- **CI/CD:** GitHub Actions
- **Containerization:** Docker

## Quick Start

```bash
# Clone and install
git clone https://github.com/MaryRes/ecommerce-web-automation.git
cd ecommerce-web-automation
pip install -r requirements.txt

# Run tests
pytest tests/ -v

# Or use Docker
docker-compose up --build

Project Status
Current: Active development
Test Coverage: Core user journeys
CI/CD: Automated on push/PR
```

Main repository: [github.com/MaryRes/ecommerce-web-automation](https://github.com/MaryRes/ecommerce-web-automation)

