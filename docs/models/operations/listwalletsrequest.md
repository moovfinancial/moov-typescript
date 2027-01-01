# ListWalletsRequest

## Example Usage

```typescript
import { ListWalletsRequest } from "@moovio/sdk/models/operations";

let value: ListWalletsRequest = {
  skip: 60,
  count: 20,
  accountID: "<id>",
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                    | [components.WalletStatus](../../models/components/walletstatus.md)                                          | :heavy_minus_sign:                                                                                          | Optional parameter for filtering wallets by status.                                                         |                                                                                                             |
| `walletType`                                                                                                | [components.WalletType](../../models/components/wallettype.md)                                              | :heavy_minus_sign:                                                                                          | Optional parameter for filtering wallets by type.                                                           |                                                                                                             |
| `skip`                                                                                                      | *number*                                                                                                    | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *number*                                                                                                    | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `accountID`                                                                                                 | *string*                                                                                                    | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |