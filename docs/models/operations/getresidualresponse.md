# GetResidualResponse

## Example Usage

```typescript
import { GetResidualResponse } from "@moovio/sdk/models/operations";

let value: GetResidualResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    residualID: "<id>",
    partnerAccountID: "<id>",
    periodStart: new Date("2026-10-19T12:46:28.258Z"),
    periodEnd: new Date("2025-04-17T10:36:13.644Z"),
    merchantFees: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    partnerCost: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    netIncome: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    revenueShare: "2.25",
    residualAmount: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    createdOn: new Date("2025-12-13T08:15:38.833Z"),
    updatedOn: new Date("2027-02-14T08:03:26.881Z"),
  },
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `headers`                                                  | Record<string, *string*[]>                                 | :heavy_check_mark:                                         | N/A                                                        |
| `result`                                                   | [components.Residual](../../models/components/residual.md) | :heavy_check_mark:                                         | N/A                                                        |