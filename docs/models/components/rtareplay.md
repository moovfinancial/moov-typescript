# RTAReplay

Request body to replay messages: Moov delivers them to the endpoint again.

Send exactly one of `messageIDs`, `authorizationID`, or a time range (`startDateTime` and `endDateTime`).
`statuses` can only be combined with a time range.

## Example Usage

```typescript
import { RTAReplay } from "@moovio/sdk/models/components";

let value: RTAReplay = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `messageIDs`                                                                                  | *string*[]                                                                                    | :heavy_minus_sign:                                                                            | The IDs of the messages to replay.                                                            |
| `authorizationID`                                                                             | *string*                                                                                      | :heavy_minus_sign:                                                                            | Replay every message about this authorization.                                                |
| `startDateTime`                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | Inclusive start of the time range of messages to replay. Requires `endDateTime`.              |
| `endDateTime`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | Exclusive end of the time range of messages to replay. Requires `startDateTime`.              |
| `statuses`                                                                                    | [components.RTADeliveryStatus](../../models/components/rtadeliverystatus.md)[]                | :heavy_minus_sign:                                                                            | Only replay messages with these delivery statuses. Defaults to all statuses.                  |