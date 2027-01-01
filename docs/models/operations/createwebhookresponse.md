# CreateWebhookResponse

## Example Usage

```typescript
import { CreateWebhookResponse } from "@moovio/sdk/models/operations";

let value: CreateWebhookResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    webhookID: "<id>",
    url: "https://upbeat-duffel.info/",
    status: "disabled",
    eventTypes: [
      "bankAccount.updated",
    ],
    description: "till cuddly likewise quickly",
    createdOn: new Date("2027-07-10T14:28:18.296Z"),
    updatedOn: new Date("2027-03-27T01:55:17.876Z"),
  },
};
```

## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `headers`                                                | Record<string, *string*[]>                               | :heavy_check_mark:                                       | N/A                                                      |
| `result`                                                 | [components.Webhook](../../models/components/webhook.md) | :heavy_check_mark:                                       | N/A                                                      |