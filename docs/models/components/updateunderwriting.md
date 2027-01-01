# UpdateUnderwriting

## Example Usage

```typescript
import { UpdateUnderwriting } from "@moovio/sdk/models/components";

let value: UpdateUnderwriting = {
  averageTransactionSize: 9241,
  maxTransactionSize: 688707,
  averageMonthlyTransactionVolume: 528202,
  volumeByCustomerType: {
    businessToBusinessPercentage: 524515,
    consumerToBusinessPercentage: 591999,
  },
  cardVolumeDistribution: {
    ecommercePercentage: 308893,
    cardPresentPercentage: 200339,
    mailOrPhonePercentage: 959660,
    debtRepaymentPercentage: 853495,
  },
  fulfillment: {
    hasPhysicalGoods: true,
    isShippingProduct: true,
    shipmentDurationDays: 781843,
    returnPolicy: "withinThirtyDays",
  },
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `averageTransactionSize`                                                               | *number*                                                                               | :heavy_check_mark:                                                                     | The average transaction amount, in whole US dollars.                                   |
| `maxTransactionSize`                                                                   | *number*                                                                               | :heavy_check_mark:                                                                     | The largest single transaction amount, in whole US dollars.                            |
| `averageMonthlyTransactionVolume`                                                      | *number*                                                                               | :heavy_check_mark:                                                                     | The average total transaction volume per month, in whole US dollars.                   |
| `volumeByCustomerType`                                                                 | [components.VolumeByCustomerType](../../models/components/volumebycustomertype.md)     | :heavy_check_mark:                                                                     | The percentage of transactions by customer type. Should total 100.                     |
| `cardVolumeDistribution`                                                               | [components.CardVolumeDistribution](../../models/components/cardvolumedistribution.md) | :heavy_check_mark:                                                                     | Describes the distribution of card transactions by payment type. Should total 100.     |
| `fulfillment`                                                                          | [components.FulfillmentDetails](../../models/components/fulfillmentdetails.md)         | :heavy_check_mark:                                                                     | Details about how the business fulfills orders.                                        |