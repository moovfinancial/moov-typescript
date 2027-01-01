# VolumeByCustomerType

The percentage of transactions by customer type. Should total 100.

## Example Usage

```typescript
import { VolumeByCustomerType } from "@moovio/sdk/models/components";

let value: VolumeByCustomerType = {
  businessToBusinessPercentage: 93174,
  consumerToBusinessPercentage: 466329,
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `businessToBusinessPercentage`                                                                      | *number*                                                                                            | :heavy_check_mark:                                                                                  | Percentage of transactions that are business-to-business (B2B). Minimum value is 0, maximum is 100. |
| `consumerToBusinessPercentage`                                                                      | *number*                                                                                            | :heavy_check_mark:                                                                                  | Percentage of transactions that are consumer-to-business (C2B). Minimum value is 0, maximum is 100. |