# RTAAuthorizationNotification

A message about a card authorization that doesn't need a decision: a reversal,
a clearing, network advice, or an expiry. Exactly one of `reversal`,
`clearing`, `advice`, or `expiry` is present, matching the envelope's `type`.
Each message is delivered to the integrator at least once, so use the
envelope's `messageID` to ignore duplicates.

## Example Usage

```typescript
import { RTAAuthorizationNotification } from "@moovio/sdk/models/components";

let value: RTAAuthorizationNotification = {
  envelope: {
    messageID: "<id>",
    type: "authorization-outcome",
    schemaVersion: "<value>",
    createdOn: new Date("2027-02-25T14:10:28.037Z"),
    accountID: "<id>",
    cardID: "<id>",
    authorizationID: "<id>",
    deliveryAttempt: 645966,
  },
  amounts: {
    requested: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    transaction: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    billing: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    settlement: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    fees: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    cashback: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    cumulative: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
  },
  transactionType: "purchase",
  reversal: {
    type: "full",
    amount: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
  },
  clearing: {
    originalAuthorizationAmount: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    remainingHoldAmount: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
  },
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `envelope`                                                                                | [components.RTAEnvelope](../../models/components/rtaenvelope.md)                          | :heavy_check_mark:                                                                        | Identifying details included with every real-time authorization (RTA) message.            |
| `amounts`                                                                                 | [components.RTAAmounts](../../models/components/rtaamounts.md)                            | :heavy_minus_sign:                                                                        | The amounts involved in an authorization. An amount is omitted when it does not apply.    |
| `metadata`                                                                                | [components.RTAMetadata](../../models/components/rtametadata.md)                          | :heavy_minus_sign:                                                                        | Key-value pairs the integrator has stored on each resource involved in the authorization. |
| `networkTransactionID`                                                                    | *string*                                                                                  | :heavy_minus_sign:                                                                        | The card network's identifier for the transaction.                                        |
| `transactionType`                                                                         | [components.RTATransactionType](../../models/components/rtatransactiontype.md)            | :heavy_check_mark:                                                                        | Indicates whether the transaction is a purchase or a refund.                              |
| `reversal`                                                                                | [components.RTAReversal](../../models/components/rtareversal.md)                          | :heavy_minus_sign:                                                                        | Present when the envelope's `type` is `authorization-reversal`.                           |
| `clearing`                                                                                | [components.RTAClearing](../../models/components/rtaclearing.md)                          | :heavy_minus_sign:                                                                        | Present when the envelope's `type` is `clearing` or `clearing-force-post`.                |
| `advice`                                                                                  | [components.RTAAdvice](../../models/components/rtaadvice.md)                              | :heavy_minus_sign:                                                                        | Present when the envelope's `type` is `authorization-advice`.                             |
| `expiry`                                                                                  | [components.RTAExpiry](../../models/components/rtaexpiry.md)                              | :heavy_minus_sign:                                                                        | Present when the envelope's `type` is `authorization-expired`.                            |