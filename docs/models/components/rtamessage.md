# RTAMessage

A real-time authorization (RTA) message Moov created for an account, with its delivery status.
Exactly one of `outcome` or `notification` is present, matching `messageType`.

## Example Usage

```typescript
import { RTAMessage } from "@moovio/sdk/models/components";

let value: RTAMessage = {
  messageID: "<id>",
  messageType: "clearing",
  authorizationID: "<id>",
  createdOn: new Date("2025-06-06T11:05:15.369Z"),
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
};
```

## Fields

| Field                                                                                                                                                                          | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `messageID`                                                                                                                                                                    | *string*                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                             | Uniquely identifies the message. Matches the `envelope.messageID` of the `outcome` or `notification`.                                                                          |
| `messageType`                                                                                                                                                                  | [components.RTAMessageType](../../models/components/rtamessagetype.md)                                                                                                         | :heavy_check_mark:                                                                                                                                                             | Identifies the kind of real-time authorization (RTA) message, which determines how to interpret the rest of the message.                                                       |
| `authorizationID`                                                                                                                                                              | *string*                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                             | Identifies the authorization the message is about.                                                                                                                             |
| `createdOn`                                                                                                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                  | :heavy_check_mark:                                                                                                                                                             | N/A                                                                                                                                                                            |
| `outcome`                                                                                                                                                                      | [components.RTAAuthorizationOutcome](../../models/components/rtaauthorizationoutcome.md)                                                                                       | :heavy_minus_sign:                                                                                                                                                             | The authorization outcome. Present when `messageType` is `authorization-outcome`.                                                                                              |
| `notification`                                                                                                                                                                 | [components.RTAAuthorizationNotification](../../models/components/rtaauthorizationnotification.md)                                                                             | :heavy_minus_sign:                                                                                                                                                             | The authorization notification. Present when `messageType` is `authorization-advice`,<br/>`authorization-reversal`, `authorization-expired`, `clearing`, or `clearing-force-post`. |
| `delivery`                                                                                                                                                                     | [components.RTADelivery](../../models/components/rtadelivery.md)                                                                                                               | :heavy_minus_sign:                                                                                                                                                             | Provides information about the delivery of the message. Omitted for messages Moov does not deliver in the background.                                                          |