# RTAAuthorizationOutcome

A message about the final decision on a card authorization. Each decision is
delivered to the integrator at least once, so use the envelope's `messageID`
to ignore duplicates.

## Example Usage

```typescript
import { RTAAuthorizationOutcome } from "@moovio/sdk/models/components";

let value: RTAAuthorizationOutcome = {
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
  result: "partially-approved",
  approvedAmount: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  decidedBy: "integrator",
  responseStatus: "late",
  transactionType: "refund",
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
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `envelope`                                                                                                        | [components.RTAEnvelope](../../models/components/rtaenvelope.md)                                                  | :heavy_check_mark:                                                                                                | Identifying details included with every real-time authorization (RTA) message.                                    |
| `requestMessageID`                                                                                                | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The `messageID` of the authorization request this outcome answers. Omitted if no request was sent.                |
| `result`                                                                                                          | [components.RTAResult](../../models/components/rtaresult.md)                                                      | :heavy_check_mark:                                                                                                | The decision made on a card authorization.                                                                        |
| `approvedAmount`                                                                                                  | [components.AmountDecimal](../../models/components/amountdecimal.md)                                              | :heavy_minus_sign:                                                                                                | The amount approved. Omitted when the authorization was declined.                                                 |
| `declineReason`                                                                                                   | [components.RTADeclineReason](../../models/components/rtadeclinereason.md)                                        | :heavy_minus_sign:                                                                                                | Why the authorization was declined. Always present when the result is declined.                                   |
| `networkResponseCode`                                                                                             | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The raw response code returned to the card network.                                                               |
| `decidedBy`                                                                                                       | [components.RTADecidedBy](../../models/components/rtadecidedby.md)                                                | :heavy_check_mark:                                                                                                | Identifies who made the decision on a card authorization.                                                         |
| `responseStatus`                                                                                                  | [components.RTAResponseStatus](../../models/components/rtaresponsestatus.md)                                      | :heavy_check_mark:                                                                                                | Identifies what happened to the integrator's response to a request for an authorization decision.                 |
| `responseLatencyMs`                                                                                               | *number*                                                                                                          | :heavy_minus_sign:                                                                                                | How long the integrator took to respond, in milliseconds. Omitted if the integrator was not asked for a decision. |
| `metadata`                                                                                                        | [components.RTAMetadata](../../models/components/rtametadata.md)                                                  | :heavy_minus_sign:                                                                                                | Key-value pairs the integrator has stored on each resource involved in the authorization.                         |
| `transactionType`                                                                                                 | [components.RTATransactionType](../../models/components/rtatransactiontype.md)                                    | :heavy_check_mark:                                                                                                | Indicates whether the transaction is a purchase or a refund.                                                      |
| `balanceChange`                                                                                                   | [components.RTABalanceChange](../../models/components/rtabalancechange.md)                                        | :heavy_minus_sign:                                                                                                | Indicates whether the transaction increases or decreases the cardholder's available balance.                      |
| `amounts`                                                                                                         | [components.RTAAmounts](../../models/components/rtaamounts.md)                                                    | :heavy_minus_sign:                                                                                                | The amounts for the authorization. Amounts that do not apply or are not available are omitted.                    |