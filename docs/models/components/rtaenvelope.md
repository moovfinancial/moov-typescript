# RTAEnvelope

Identifying details included with every real-time authorization (RTA) message.

## Example Usage

```typescript
import { RTAEnvelope } from "@moovio/sdk/models/components";

let value: RTAEnvelope = {
  messageID: "<id>",
  type: "clearing-force-post",
  schemaVersion: "<value>",
  createdOn: new Date("2026-10-24T18:24:30.411Z"),
  accountID: "<id>",
  cardID: "<id>",
  authorizationID: "<id>",
  deliveryAttempt: 212961,
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `messageID`                                                                                                              | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | Uniquely identifies this message. A redelivered message keeps the same ID,<br/>so use it to ignore duplicates.           |
| `type`                                                                                                                   | [components.RTAMessageType](../../models/components/rtamessagetype.md)                                                   | :heavy_check_mark:                                                                                                       | Identifies the kind of real-time authorization (RTA) message, which determines how to interpret the rest of the message. |
| `schemaVersion`                                                                                                          | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | The version of the message schema.                                                                                       |
| `createdOn`                                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                            | :heavy_check_mark:                                                                                                       | When the message was created.                                                                                            |
| `accountID`                                                                                                              | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | The account the card belongs to.                                                                                         |
| `cardID`                                                                                                                 | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | The card the authorization was made with.                                                                                |
| `authorizationID`                                                                                                        | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | Identifies the authorization. All messages about the same authorization share this ID.                                   |
| `respondBy`                                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                            | :heavy_minus_sign:                                                                                                       | The time by which a response is expected. Only present on authorization requests.                                        |
| `deliveryAttempt`                                                                                                        | *number*                                                                                                                 | :heavy_check_mark:                                                                                                       | How many times Moov has tried to deliver this message, starting at 1. Always 1 on authorization requests.                |