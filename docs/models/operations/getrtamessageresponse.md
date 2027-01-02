# GetRTAMessageResponse

## Example Usage

```typescript
import { GetRTAMessageResponse } from "@moovio/sdk/models/operations";

let value: GetRTAMessageResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    messageID: "<id>",
    messageType: "clearing",
    authorizationID: "<id>",
    createdOn: new Date("2026-03-08T14:52:26.845Z"),
    outcome: {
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
      decidedBy: "moov-preliminary",
      responseStatus: "received",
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
    },
    notification: {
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
      transactionType: "refund",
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
    },
  },
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `headers`                                                      | Record<string, *string*[]>                                     | :heavy_check_mark:                                             | N/A                                                            |
| `result`                                                       | [components.RTAMessage](../../models/components/rtamessage.md) | :heavy_check_mark:                                             | N/A                                                            |