# Earnings Report API - PHP Package

Earnings Report returns a company's complete financial statements - income statement, balance sheet and cash flow together - in a single call from SEC filings, making it a one-stop earnings API for fundamental stock data. Look up by ticker or CIK; paid plans add calculated margins and year and quarter filters. For a single focused statement, see the Income Statement, Balance Sheet, Cash Flow and Financial Ratios APIs.

## Installation

Install via Composer:

```bash
composer require apiverve/earnings
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Earnings\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'ticker' => 'ADBE',
    'year' => 0,
    'quarter' => 0
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Earnings\Client;
use APIVerve\Earnings\Exceptions\APIException;
use APIVerve\Earnings\Exceptions\ValidationException;

try {
    $response = $client->execute(['ticker' => 'ADBE', 'year' => 0, 'quarter' => 0]);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

## Example Response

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

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/earnings?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/earnings?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/earnings?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).
