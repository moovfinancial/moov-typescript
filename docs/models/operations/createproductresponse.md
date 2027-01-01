# CreateProductResponse

## Example Usage

```typescript
import { CreateProductResponse } from "@moovio/sdk/models/operations";

let value: CreateProductResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key2": [
      "<value 1>",
    ],
  },
  result: {
    productID: "<id>",
    title: "<value>",
    basePrice: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    isTaxable: true,
    optionGroups: [
      {
        name: "<value>",
        minSelect: 59952,
        maxSelect: 887012,
        options: [],
      },
    ],
    images: [
      {
        imageID: "<id>",
        link: "https://api.moov.io/images/q7lKWleAy9fUNhEGezQ1g",
        publicID: "q7lKWleAy9fUNhEGezQ1g",
      },
    ],
    category: {
      categoryID: "<id>",
      name: "Beverages",
      fullName: "Food, Beverages & Tobacco > Beverages",
      level: 2,
    },
    createdOn: new Date("2027-03-02T01:10:58.417Z"),
    updatedOn: new Date("2027-06-09T00:23:16.339Z"),
  },
};
```

## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `headers`                                                | Record<string, *string*[]>                               | :heavy_check_mark:                                       | N/A                                                      |
| `result`                                                 | [components.Product](../../models/components/product.md) | :heavy_check_mark:                                       | N/A                                                      |