# UpdateUnderwritingErrorError

## Example Usage

```typescript
import { UpdateUnderwritingErrorError } from "@moovio/sdk/models/errors";

let value: UpdateUnderwritingErrorError = {};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `averageMonthlyTransactionVolume`                                                                | *string*                                                                                         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `averageTransactionSize`                                                                         | *string*                                                                                         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `maxTransactionSize`                                                                             | *string*                                                                                         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `volumeByCustomerType`                                                                           | [components.VolumeByCustomerTypeError](../../models/components/volumebycustomertypeerror.md)     | :heavy_minus_sign:                                                                               | Validation errors for `volumeByCustomerType`.                                                    |
| `cardVolumeDistribution`                                                                         | [components.CardVolumeDistributionError](../../models/components/cardvolumedistributionerror.md) | :heavy_minus_sign:                                                                               | Validation errors for `cardVolumeDistribution`.                                                  |
| `fulfillment`                                                                                    | [components.FulfillmentDetailsError](../../models/components/fulfillmentdetailserror.md)         | :heavy_minus_sign:                                                                               | Validation errors for `fulfillment`.                                                             |