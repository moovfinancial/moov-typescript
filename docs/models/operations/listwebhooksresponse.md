# ListWebhooksResponse

## Example Usage

```typescript
import { ListWebhooksResponse } from "@moovio/sdk/models/operations";

let value: ListWebhooksResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
    ],
  },
  result: [
    {
      webhookID: "<id>",
      url: "https://colorful-pulse.biz",
      status: "enabled",
      eventTypes: [
        "networkID.updated",
      ],
      description: "kettledrum posh ha dissemble place stealthily",
      createdOn: new Date("2026-08-27T07:49:10.295Z"),
      updatedOn: new Date("2027-07-27T09:16:22.823Z"),
    },
  ],
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `headers`                                                  | Record<string, *string*[]>                                 | :heavy_check_mark:                                         | N/A                                                        |
| `result`                                                   | [components.Webhook](../../models/components/webhook.md)[] | :heavy_check_mark:                                         | N/A                                                        |