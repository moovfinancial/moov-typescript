# ListProductsRequest

## Example Usage

```typescript
import { ListProductsRequest } from "@moovio/sdk/models/operations";

let value: ListProductsRequest = {
  accountID: "<id>",
  skip: 60,
  count: 20,
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                 | *string*                                                                                                    | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |
| `title`                                                                                                     | *string*                                                                                                    | :heavy_minus_sign:                                                                                          | Allows filtering products by title. This supports partial matches and is case-insensitive                   |                                                                                                             |
| `skip`                                                                                                      | *number*                                                                                                    | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *number*                                                                                                    | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |