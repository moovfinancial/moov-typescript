# RTADelivery

The record of the delivery attempts of a real-time authorization (RTA) message.

## Example Usage

```typescript
import { RTADelivery } from "@moovio/sdk/models/components";

let value: RTADelivery = {
  status: "delivered",
  attempts: 669519,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `status`                                                                                      | [components.RTADeliveryStatus](../../models/components/rtadeliverystatus.md)                  | :heavy_check_mark:                                                                            | The delivery status of the message.                                                           |
| `attempts`                                                                                    | *number*                                                                                      | :heavy_check_mark:                                                                            | The number of delivery attempts Moov has made.                                                |
| `firstAttemptOn`                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | When Moov first attempted delivery. Omitted until an attempt is made.                         |
| `nextAttemptOn`                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | When Moov will next attempt delivery. Only present while `status` is `pending`.               |
| `lastResponseCode`                                                                            | *number*                                                                                      | :heavy_minus_sign:                                                                            | The HTTP status code the endpoint last responded with. Omitted if there was no response.      |
| `lastOutcome`                                                                                 | [components.RTADeliveryOutcome](../../models/components/rtadeliveryoutcome.md)                | :heavy_minus_sign:                                                                            | The result of the last delivery attempt. Omitted until an attempt is made.                    |