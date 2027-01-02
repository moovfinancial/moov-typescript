# ListRTAMessagesResponse

## Example Usage

```typescript
import { ListRTAMessagesResponse } from "@moovio/sdk/models/operations";

let value: ListRTAMessagesResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: [],
};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `headers`                                                        | Record<string, *string*[]>                                       | :heavy_check_mark:                                               | N/A                                                              |
| `result`                                                         | [components.RTAMessage](../../models/components/rtamessage.md)[] | :heavy_check_mark:                                               | N/A                                                              |