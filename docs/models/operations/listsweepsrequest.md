# ListSweepsRequest

## Example Usage

```typescript
import { ListSweepsRequest } from "@moovio/sdk/models/operations";

let value: ListSweepsRequest = {
  accountID: "<id>",
  walletID: "<id>",
  skip: 60,
  count: 20,
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                 | *string*                                                                                                    | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |
| `walletID`                                                                                                  | *string*                                                                                                    | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |
| `skip`                                                                                                      | *number*                                                                                                    | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *number*                                                                                                    | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `status`                                                                                                    | [components.SweepStatus](../../models/components/sweepstatus.md)                                            | :heavy_minus_sign:                                                                                          | Optional parameter to filter by sweep status.                                                               |                                                                                                             |
| `statementDescriptor`                                                                                       | *string*                                                                                                    | :heavy_minus_sign:                                                                                          | Optional string to filter by statement descriptor.                                                          |                                                                                                             |