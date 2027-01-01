# Underwriting

Describes underwriting values (in USD) used for card payment acceptance.

## Example Usage

```typescript
import { Underwriting } from "@moovio/sdk/models/components";

let value: Underwriting = {
  averageTransactionSize: 875982,
  maxTransactionSize: 59658,
  averageMonthlyTransactionVolume: 147884,
  status: "notRequested",
  volumeByCustomerType: {
    businessToBusinessPercentage: 787377,
    consumerToBusinessPercentage: 665130,
  },
  cardVolumeDistribution: {
    ecommercePercentage: 616555,
    cardPresentPercentage: 770976,
    mailOrPhonePercentage: 643918,
    debtRepaymentPercentage: 613082,
  },
  fulfillment: {
    hasPhysicalGoods: false,
    isShippingProduct: true,
    shipmentDurationDays: 253308,
    returnPolicy: "exchangeOnly",
  },
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `averageTransactionSize`                                                                                             | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | The average transaction amount, in whole US dollars.                                                                 |
| `maxTransactionSize`                                                                                                 | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | The largest single transaction amount, in whole US dollars.                                                          |
| `averageMonthlyTransactionVolume`                                                                                    | *number*                                                                                                             | :heavy_check_mark:                                                                                                   | The average total transaction volume per month, in whole US dollars.                                                 |
| ~~`status`~~                                                                                                         | [components.UnderwritingStatus](../../models/components/underwritingstatus.md)                                       | :heavy_check_mark:                                                                                                   | :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible. |
| `volumeByCustomerType`                                                                                               | [components.VolumeByCustomerType](../../models/components/volumebycustomertype.md)                                   | :heavy_check_mark:                                                                                                   | The percentage of transactions by customer type. Should total 100.                                                   |
| `cardVolumeDistribution`                                                                                             | [components.CardVolumeDistribution](../../models/components/cardvolumedistribution.md)                               | :heavy_check_mark:                                                                                                   | Describes the distribution of card transactions by payment type. Should total 100.                                   |
| `fulfillment`                                                                                                        | [components.FulfillmentDetails](../../models/components/fulfillmentdetails.md)                                       | :heavy_check_mark:                                                                                                   | Details about how the business fulfills orders.                                                                      |