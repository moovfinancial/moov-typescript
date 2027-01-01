# FulfillmentDetails

Details about how the business fulfills orders.

## Example Usage

```typescript
import { FulfillmentDetails } from "@moovio/sdk/models/components";

let value: FulfillmentDetails = {
  hasPhysicalGoods: false,
  isShippingProduct: false,
  shipmentDurationDays: 973374,
  returnPolicy: "exchangeOnly",
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `hasPhysicalGoods`                                                         | *boolean*                                                                  | :heavy_check_mark:                                                         | Whether the business sells physical goods.                                 |
| `isShippingProduct`                                                        | *boolean*                                                                  | :heavy_check_mark:                                                         | Whether the business ships products to its customers.                      |
| `shipmentDurationDays`                                                     | *number*                                                                   | :heavy_check_mark:                                                         | The typical number of days it takes to ship an order.                      |
| `returnPolicy`                                                             | [components.ReturnPolicyType](../../models/components/returnpolicytype.md) | :heavy_check_mark:                                                         | The business's return policy.                                              |