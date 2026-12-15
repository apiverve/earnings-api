Earnings Report API
============

Earnings Report returns a company's complete financial statements - income statement, balance sheet and cash flow together - in a single call from SEC filings, making it a one-stop earnings API for fundamental stock data. Look up by ticker or CIK; paid plans add calculated margins and year and quarter filters. For a single focused statement, see the Income Statement, Balance Sheet, Cash Flow and Financial Ratios APIs.


[![NuGet version](https://img.shields.io/nuget/v/APIVerve.API.EarningsReport.svg)](https://www.nuget.org/packages/APIVerve.API.EarningsReport)

This is a .NET wrapper for the [Earnings Report API](https://apiverve.com/marketplace/earnings?utm_source=nuget&utm_medium=referral&utm_content=readme)

---

## Installation

Using the .NET CLI:
```
dotnet add package APIVerve.API.EarningsReport
```

Using the Package Manager:
```
nuget install APIVerve.API.EarningsReport
```

Using the Package Manager Console:
```
Install-Package APIVerve.API.EarningsReport
```

From within Visual Studio:

1. Open the Solution Explorer
2. Right-click on a project within your solution
3. Click on Manage NuGet Packages
4. Click on the Browse tab and search for "APIVerve.API.EarningsReport"
5. Click on the APIVerve.API.EarningsReport package, select the appropriate version in the right-tab and click Install

---

## Configuration

Before using the Earnings Report API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=nuget&utm_medium=referral&utm_content=readme)

---

## Quick Start

Here's a simple example to get you started quickly:

```csharp
using System;
using APIVerve.API.EarningsReport;

class Program
{
    static async Task Main(string[] args)
    {
        // Initialize the API client
        var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");

        var queryOptions = new EarningsReportQueryOptions {
            Ticker = "ADBE",
            Year = 0,
            Quarter = 0
        };

        // Make the API call
        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
            }
            else
            {
                Console.WriteLine("Success!");
                // Access response data using the strongly-typed ResponseObj properties
                Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Exception: {ex.Message}");
        }
    }
}
```

---

## Usage

The Earnings Report API documentation is found here: [https://docs.apiverve.com/ref/earnings](https://docs.apiverve.com/ref/earnings?utm_source=nuget&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

###### Authentication
Earnings Report API uses API Key-based authentication. When you create an instance of the API client, you can pass your API Key as a parameter.

```csharp
// Create an instance of the API client
var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");
```

---

## Usage Examples

### Basic Usage (Async/Await Pattern - Recommended)

The modern async/await pattern provides the best performance and code readability:

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.EarningsReport;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");

        var queryOptions = new EarningsReportQueryOptions {
            Ticker = "ADBE",
            Year = 0,
            Quarter = 0
        };

        var response = await apiClient.ExecuteAsync(queryOptions);

        if (response.Error != null)
        {
            Console.WriteLine($"Error: {response.Error}");
        }
        else
        {
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
    }
}
```

### Synchronous Usage

If you need to use synchronous code, you can use the `Execute` method:

```csharp
using System;
using APIVerve.API.EarningsReport;

public class Example
{
    public static void Main(string[] args)
    {
        var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");

        var queryOptions = new EarningsReportQueryOptions {
            Ticker = "ADBE",
            Year = 0,
            Quarter = 0
        };

        var response = apiClient.Execute(queryOptions);

        if (response.Error != null)
        {
            Console.WriteLine($"Error: {response.Error}");
        }
        else
        {
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
    }
}
```

---

## Error Handling

The API client provides comprehensive error handling. Here are some examples:

### Handling API Errors

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.EarningsReport;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");

        var queryOptions = new EarningsReportQueryOptions {
            Ticker = "ADBE",
            Year = 0,
            Quarter = 0
        };

        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            // Check for API-level errors
            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
                Console.WriteLine($"Status: {response.Status}");
                return;
            }

            // Success - use the data
            Console.WriteLine("Request successful!");
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
        catch (ArgumentException ex)
        {
            // Invalid API key or parameters
            Console.WriteLine($"Invalid argument: {ex.Message}");
        }
        catch (System.Net.Http.HttpRequestException ex)
        {
            // Network or HTTP errors
            Console.WriteLine($"Network error: {ex.Message}");
        }
        catch (Exception ex)
        {
            // Other errors
            Console.WriteLine($"Unexpected error: {ex.Message}");
        }
    }
}
```

### Comprehensive Error Handling with Retry Logic

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.EarningsReport;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");

        // Configure retry behavior (max 3 retries)
        apiClient.SetMaxRetries(3);        // Retry up to 3 times (default: 0, max: 3)
        apiClient.SetRetryDelay(2000);     // Wait 2 seconds between retries

        var queryOptions = new EarningsReportQueryOptions {
            Ticker = "ADBE",
            Year = 0,
            Quarter = 0
        };

        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
            }
            else
            {
                Console.WriteLine("Success!");
                Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Failed after retries: {ex.Message}");
        }
    }
}
```

---

## Advanced Features

### Custom Headers

Add custom headers to your requests:

```csharp
var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");

// Add custom headers
apiClient.AddCustomHeader("X-Custom-Header", "custom-value");
apiClient.AddCustomHeader("X-Request-ID", Guid.NewGuid().ToString());

var queryOptions = new EarningsReportQueryOptions {
    Ticker = "ADBE",
    Year = 0,
    Quarter = 0
};

var response = await apiClient.ExecuteAsync(queryOptions);

// Remove a header
apiClient.RemoveCustomHeader("X-Custom-Header");

// Clear all custom headers
apiClient.ClearCustomHeaders();
```

### Request Logging

Enable logging for debugging:

```csharp
var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]", isDebug: true);

// Or use a custom logger
apiClient.SetLogger(message =>
{
    Console.WriteLine($"[LOG] {DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}");
});

var queryOptions = new EarningsReportQueryOptions {
    Ticker = "ADBE",
    Year = 0,
    Quarter = 0
};

var response = await apiClient.ExecuteAsync(queryOptions);
```

### Retry Configuration

Customize retry behavior for failed requests:

```csharp
var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]");

// Set retry options
apiClient.SetMaxRetries(3);           // Retry up to 3 times (default: 0, max: 3)
apiClient.SetRetryDelay(1500);        // Wait 1.5 seconds between retries (default: 1000ms)

var queryOptions = new EarningsReportQueryOptions {
    Ticker = "ADBE",
    Year = 0,
    Quarter = 0
};

var response = await apiClient.ExecuteAsync(queryOptions);
```

### Dispose Pattern

The API client implements `IDisposable` for proper resource cleanup:

```csharp
var queryOptions = new EarningsReportQueryOptions {
    Ticker = "ADBE",
    Year = 0,
    Quarter = 0
};

using (var apiClient = new EarningsReportAPIClient("[YOUR_API_KEY]"))
{
    var response = await apiClient.ExecuteAsync(queryOptions);
    Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
}
// HttpClient is automatically disposed here
```

---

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

---

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=nuget&utm_medium=referral&utm_content=readme).

---

## Updates
Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=nuget&utm_medium=referral&utm_content=readme) and all legal documents and agreements.

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
