# ERP–Shopware API Automation & Product Data Validation

## Project Overview

Postman API automation project developed to validate product data consistency between an ERP system and Shopware.

The automation retrieves 1,600+ products from both APIs and performs field-by-field comparisons to identify data mismatches.

## Key Features

- Two GET API requests for ERP and Shopware.
- JavaScript automation using Pre-request and Post-response scripts.
- Automated retrieval and comparison of product data.
- Multilingual validation (EN, IT, DE).
- Field-level validation of names, descriptions, stock, unit, weight, color, dimensions, and other attributes.
- Mismatch detection and console logging.
- CSV and JSON mismatch report generation.

## Execution Evidence

See the `Screenshots/` folder for collection structure, automation scripts, API responses and execution results.
[Please click to watch demo video](https://drive.google.com/file/d/1Bz36nSthB0r39MOyHwSPVEcjHDebolLI/view?usp=sharing)

## Postman Collection Structure

The automation is organized into one parent collection containing two GET requests.

```text
LedTec Automation Script
│
├── Get All Products URLs List
│   ├── Before Request Script
│   └── After Response Script
│
└── Compare Product
    ├── Before Request Script
    └── After Response Script
```

### Automation Workflow

1. **Get All Products URLs List:** Retrieves product URLs from the ERP API.
2. **Compare Product:** Retrieves product information and compares ERP and Shopware data field by field.
3. **Before Request Scripts:** Handle request preparation and required dynamic variables.
4. **After Response Scripts:** Process API responses, execute validation logic, identify mismatches, and generate comparison results.
