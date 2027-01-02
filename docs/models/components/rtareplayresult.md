# RTAReplayResult

The outcome of a replay request.

## Example Usage

```typescript
import { RTAReplayResult } from "@moovio/sdk/models/components";

let value: RTAReplayResult = {
  messageCount: 210650,
};
```

## Fields

| Field                                             | Type                                              | Required                                          | Description                                       |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `messageCount`                                    | *number*                                          | :heavy_check_mark:                                | How many messages Moov queued for delivery again. |