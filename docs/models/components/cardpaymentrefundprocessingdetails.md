# CardPaymentRefundProcessingDetails

## Example Usage

```typescript
import { CardPaymentRefundProcessingDetails } from "@moovio/sdk/models/components";

let value: CardPaymentRefundProcessingDetails = {};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `networkTransactionID`                                                                         | *string*                                                                                       | :heavy_minus_sign:                                                                             | N/A                                                                                            |
| `failureCode`                                                                                  | [components.CardTransactionFailureCode](../../models/components/cardtransactionfailurecode.md) | :heavy_minus_sign:                                                                             | N/A                                                                                            |
| `failureDescription`                                                                           | *string*                                                                                       | :heavy_minus_sign:                                                                             | A user-friendly description about the failure. Present only if failureCode is set.             |