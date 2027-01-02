# RTADeliveryState

Whether Moov is delivering messages to one of the account's endpoints.

Moov pauses an endpoint after repeated delivery failures and resumes it when a delivery succeeds.

## Example Usage

```typescript
import { RTADeliveryState } from "@moovio/sdk/models/components";

let value: RTADeliveryState = {
  endpointKind: "notification",
  status: "active",
  consecutiveFailures: 440724,
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `endpointKind`                                                                                              | [components.RTAEndpointKind](../../models/components/rtaendpointkind.md)                                    | :heavy_check_mark:                                                                                          | The kind of endpoint hosted by the integrator that a real-time authorization (RTA) message is delivered to. |
| `status`                                                                                                    | [components.RTADeliveryStateStatus](../../models/components/rtadeliverystatestatus.md)                      | :heavy_check_mark:                                                                                          | Whether Moov is sending to an endpoint.                                                                     |
| `consecutiveFailures`                                                                                       | *number*                                                                                                    | :heavy_check_mark:                                                                                          | How many delivery attempts in a row have failed.                                                            |
| `pausedOn`                                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)               | :heavy_minus_sign:                                                                                          | When Moov paused the endpoint. Only present while `status` is `paused`.                                     |
| `nextTestOn`                                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)               | :heavy_minus_sign:                                                                                          | When Moov will next send a test message. Only present while `status` is `paused`.                           |
| `lastFailureOn`                                                                                             | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)               | :heavy_minus_sign:                                                                                          | When a delivery attempt to the endpoint last failed.                                                        |
| `lastOutcome`                                                                                               | [components.RTADeliveryOutcome](../../models/components/rtadeliveryoutcome.md)                              | :heavy_minus_sign:                                                                                          | The result of the last failed delivery attempt.                                                             |
| `updatedOn`                                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)               | :heavy_minus_sign:                                                                                          | When the state last changed. Omitted if the endpoint has never failed.                                      |