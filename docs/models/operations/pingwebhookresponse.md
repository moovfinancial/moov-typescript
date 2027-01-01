# PingWebhookResponse

## Example Usage

```typescript
import { PingWebhookResponse } from "@moovio/sdk/models/operations";

let value: PingWebhookResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    webhook: {
      webhookID: "<id>",
      url: "https://instructive-fort.org/",
      status: "disabled",
      eventTypes: [],
      description:
        "supposing loosely powerful hutch obediently after yesterday lieu strictly",
      createdOn: new Date("2027-09-15T03:47:01.299Z"),
      updatedOn: new Date("2025-12-20T00:42:21.104Z"),
    },
    requestBodySent: {},
    responseStatusCode: 741771,
  },
};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `headers`                                                          | Record<string, *string*[]>                                         | :heavy_check_mark:                                                 | N/A                                                                |
| `result`                                                           | [components.PingResponse](../../models/components/pingresponse.md) | :heavy_check_mark:                                                 | N/A                                                                |