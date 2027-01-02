# CardVolumeDistribution

Describes the distribution of card transactions by payment type. Should total 100.

## Example Usage

```typescript
import { CardVolumeDistribution } from "@moovio/sdk/models/components";

let value: CardVolumeDistribution = {
  ecommercePercentage: 574027,
  cardPresentPercentage: 158492,
  mailOrPhonePercentage: 322075,
  debtRepaymentPercentage: 222212,
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `ecommercePercentage`                                                                                                  | *number*                                                                                                               | :heavy_check_mark:                                                                                                     | Percentage of card transactions that are online (e-commerce) payments. Minimum value is 0, maximum is 100.             |
| `cardPresentPercentage`                                                                                                | *number*                                                                                                               | :heavy_check_mark:                                                                                                     | Percentage of card transactions that are in-person payments with the card present. Minimum value is 0, maximum is 100. |
| `mailOrPhonePercentage`                                                                                                | *number*                                                                                                               | :heavy_check_mark:                                                                                                     | Percentage of card transactions that are mail or phone payments. Minimum value is 0, maximum is 100.                   |
| `debtRepaymentPercentage`                                                                                              | *number*                                                                                                               | :heavy_check_mark:                                                                                                     | Percentage of card transactions that are debt repayments. Minimum value is 0, maximum is 100.                          |