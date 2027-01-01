# VolumeShareByCustomerType

The percentage of transactions by customer type. The percentages should total 100.

## Example Usage

```typescript
import { VolumeShareByCustomerType } from "@moovio/sdk/models/components";

let value: VolumeShareByCustomerType = {};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `business`                                                                                      | *number*                                                                                        | :heavy_minus_sign:                                                                              | Percentage of transactions with business customers (B2B). Minimum value is 0, maximum is 100.   |
| `consumer`                                                                                      | *number*                                                                                        | :heavy_minus_sign:                                                                              | Percentage of transactions with consumers (B2C). Minimum value is 0, maximum is 100.            |
| `p2p`                                                                                           | *number*                                                                                        | :heavy_minus_sign:                                                                              | Percentage of transactions that are person-to-person (P2P). Minimum value is 0, maximum is 100. |