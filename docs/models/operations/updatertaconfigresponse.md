# UpdateRTAConfigResponse

## Example Usage

```typescript
import { UpdateRTAConfigResponse } from "@moovio/sdk/models/operations";

let value: UpdateRTAConfigResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    notificationsEnabled: false,
    notificationURL: "https://livid-outlaw.net",
    decisionsEnabled: false,
    responseDeadlineMs: 896977,
    fallback: {
      timeout: "use-preliminary",
      invalid: "use-preliminary",
    },
    ledgerType: "external",
    createdOn: new Date("2025-02-01T00:27:52.278Z"),
    updatedOn: new Date("2026-07-14T10:29:42.773Z"),
  },
};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `headers`                                                    | Record<string, *string*[]>                                   | :heavy_check_mark:                                           | N/A                                                          |
| `result`                                                     | [components.RTAConfig](../../models/components/rtaconfig.md) | :heavy_check_mark:                                           | N/A                                                          |