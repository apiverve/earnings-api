# [Earnings Report API](https://apiverve.com/marketplace/earnings?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)

Earnings Report returns a company&#x27;s complete financial statements - income statement, balance sheet and cash flow together - in a single call from SEC filings, making it a one-stop earnings API for fundamental stock data. Look up by ticker or CIK; paid plans add calculated margins and year and quarter filters. For a single focused statement, see the Income Statement, Balance Sheet, Cash Flow and Financial Ratios APIs.

The Earnings Report API provides a simple, reliable way to integrate earnings report functionality into your applications. Built for developers who need production-ready earnings report capabilities without the complexity of building from scratch.

**[View API Details →](https://apiverve.com/marketplace/earnings?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![API Status](https://img.shields.io/badge/Status-Active-green.svg)](https://apiverve.com/marketplace/earnings?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
[![Method](https://img.shields.io/badge/Method-GET-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Multi--Platform-orange.svg)](#installation)

**Available on:**
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/@apiverve/earnings)
[![NuGet](https://img.shields.io/badge/NuGet-004880?style=flat&logo=nuget&logoColor=white)](https://www.nuget.org/packages/APIVerve.API.EarningsReport)
[![PyPI](https://img.shields.io/badge/PyPI-3776AB?style=flat&logo=python&logoColor=white)](https://pypi.org/project/apiverve-earnings/)
[![RubyGems](https://img.shields.io/badge/RubyGems-E9573F?style=flat&logo=rubygems&logoColor=white)](https://rubygems.org/gems/apiverve_earnings)
[![Packagist](https://img.shields.io/badge/Packagist-F28D1A?style=flat&logo=packagist&logoColor=white)](https://packagist.org/packages/apiverve/earnings)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](#-go)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)](https://pub.dev/packages/apiverve_earnings)
[![JitPack](https://img.shields.io/badge/JitPack-2E7D32?style=flat&logo=android&logoColor=white)](#-android-jitpack)

---

## Quick Start

### Using JavaScript

```javascript
async function callEarningsReportAPI() {
    try {
        const params = new URLSearchParams({
            ticker: 'ADBE'
        });

        const response = await fetch(`https://api.apiverve.com/v1/earnings?${params}`, {
            method: 'GET',
            headers: {
                'x-api-key': 'YOUR_API_KEY_HERE'
            }
        });

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Error:', error);
    }
}

callEarningsReportAPI();
```

### Using cURL

```bash
curl -X GET "https://api.apiverve.com/v1/earnings?ticker=ADBE" \
  -H "x-api-key: YOUR_API_KEY_HERE"
```

**Get your API key:** [https://apiverve.com](https://apiverve.com)

**📁 For more examples, see the [examples folder](./examples/)**

---

## Installation

Choose your preferred programming language:

### 📦 NPM (JavaScript/Node.js)

```bash
npm install @apiverve/earnings
```

[**View NPM Package →**](https://www.npmjs.com/package/@apiverve/earnings) | [**Package Code →**](./npm/)

---

### 🔷 NuGet (.NET/C#)

```bash
dotnet add package APIVerve.API.EarningsReport
```

[**View NuGet Package →**](https://www.nuget.org/packages/APIVerve.API.EarningsReport) | [**Package Code →**](./nuget/)

---

### 🐍 Python (PyPI)

```bash
pip install apiverve-earnings
```

[**View PyPI Package →**](https://pypi.org/project/apiverve-earnings/) | [**Package Code →**](./python/)

---

### 💎 Ruby (RubyGems)

```bash
gem install apiverve_earnings
```

[**View RubyGems Package →**](https://rubygems.org/gems/apiverve_earnings) | [**Package Code →**](./ruby/)

---

### 🐘 PHP (Packagist)

```bash
composer require apiverve/earnings
```

[**View Packagist Package →**](https://packagist.org/packages/apiverve/earnings) | [**Package Code →**](./php/)

---

### 🎯 Dart (pub.dev)

```bash
dart pub add apiverve_earnings
```

[**View pub.dev Package →**](https://pub.dev/packages/apiverve_earnings) | [**Package Code →**](./dart/)

---

### 🤖 Android (JitPack)

```gradle
implementation 'com.github.apiverve:earnings-api:1.0.0'
```

[**Package Code →**](./android/)

---

### 🐹 Go

```bash
go get github.com/apiverve/earnings-api/go
```

[**Package Code →**](./go/)

---

## Why Use This API?

| Feature | Benefit |
|---------|---------|
| **Multi-language SDKs** | Native packages for JavaScript, Python, C#, Go, and Android |
| **Simple Integration** | Single API key authentication, consistent response format |
| **Production Ready** | 99.9% uptime SLA, served from 24 global regions |
| **Comprehensive Docs** | Full examples, OpenAPI spec, and dedicated support |

---

## Documentation

- 🏠 **API Home:** [Earnings Report API](https://apiverve.com/marketplace/earnings?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 📚 **API Reference:** [docs.apiverve.com/ref/earnings](https://docs.apiverve.com/ref/earnings)
- 📖 **OpenAPI Spec:** [openapi.yaml](./openapi.yaml)
- 💡 **Examples:** [examples/](./examples/)

---

## What Can You Build?

The Earnings Report API is commonly used for:

- **Web Applications** - Add earnings report features to your frontend or backend
- **Mobile Apps** - Native SDKs for Android development
- **Automation** - Integrate with n8n, Zapier, or custom workflows
- **SaaS Products** - Enhance your product with earnings report capabilities
- **Data Pipelines** - Process and analyze data at scale

---

## API Reference

### Authentication
All requests require an API key in the header:
```
x-api-key: YOUR_API_KEY_HERE
```

Get your API key: [https://apiverve.com](https://apiverve.com)

### Response Format

Every APIVerve endpoint returns the same envelope — check `status`, then read `data`:

```json
{
  "status": "ok",
  "error": null,
  "data": { ... }
}
```

### Example Response

A real response from the Earnings Report API:

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "ticker": "ADBE",
    "company": "ADOBE INC.",
    "cik": "0000796343",
    "fiscalYear": 2026,
    "fiscalQuarter": 3,
    "filingType": "10-Q",
    "filingDate": "2026-09-22",
    "periodEnd": "2026-08-28",
    "income": {
      "revenue": 6760000000,
      "costOfRevenue": 763000000,
      "grossProfit": 5997000000,
      "operatingIncome": 2354000000,
      "netIncome": 1827000000,
      "eps": 4.62,
      "epsBasic": 4.63,
      "sharesOutstanding": 395500000,
      "sharesOutstandingBasic": 395000000,
      "researchAndDevelopment": null,
      "sellingAndMarketing": 1827000000,
      "sellingGeneralAndAdmin": null,
      "generalAndAdmin": 488000000,
      "interestExpense": null,
      "incomeTax": 530000000,
      "depreciation": 582000000,
      "stockBasedCompensation": 1582000000,
      "grossProfitDerived": false
    },
    "balance": {
      "totalAssets": 29981000000,
      "currentAssets": 9158000000,
      "cash": 4359000000,
      "receivables": 2081000000,
      "inventory": null,
      "propertyAndEquipment": 1870000000,
      "goodwill": 14037000000,
      "intangibles": 956000000,
      "totalLiabilities": 18217000000,
      "currentLiabilities": 11888000000,
      "accountsPayable": 529000000,
      "longTermDebt": 4766000000,
      "equity": 11764000000,
      "retainedEarnings": 50594000000
    },
    "cashFlow": {
      "operatingCashFlow": 7646000000,
      "capitalExpenditures": 180000000,
      "freeCashFlow": 7466000000,
      "investingCashFlow": -1908000000,
      "financingCashFlow": -6814000000,
      "dividendsPaid": null,
      "shareRepurchases": 6821000000
    },
    "cashFlowPeriod": "ytd",
    "fourthQuarter": null,
    "dividends": null,
    "lastUpdated": "2026-12-02T12:01:03.875Z",
    "periodType": "quarter",
    "metrics": {
      "grossMargin": 88.71,
      "operatingMargin": 34.82,
      "netMargin": 27.03,
      "revenueFormatted": "$6.76B"
    }
  }
}
```

---

## Support & Community

- 🏠 **API Home**: [Earnings Report API](https://apiverve.com/marketplace/earnings?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 💬 **Support**: [https://apiverve.com/contact](https://apiverve.com/contact)
- 🐛 **Issues**: [GitHub Issues](../../issues)
- 📖 **Documentation**: [https://docs.apiverve.com](https://docs.apiverve.com)
- 🌐 **Website**: [https://apiverve.com](https://apiverve.com)

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Security

For security concerns, please review our [Security Policy](SECURITY.md).

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with ❤️ by [APIVerve](https://apiverve.com)

Copyright © 2026 APIVerve. All rights reserved.
