# GetApplePayMerchantDomainsResponse

## Example Usage

```typescript
import { GetApplePayMerchantDomainsResponse } from "@moovio/sdk/models/operations";

let value: GetApplePayMerchantDomainsResponse = {
  headers: {
    "key": [],
  },
  result: {
    accountID: "<id>",
    displayName: "Jadyn64",
    domains: [
      "checkout.classbooker.dev",
    ],
    createdOn: new Date("2027-03-08T08:59:44.332Z"),
    updatedOn: new Date("2027-11-27T17:38:51.120Z"),
  },
};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `headers`                                                                                | Record<string, *string*[]>                                                               | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `result`                                                                                 | [components.ApplePayMerchantDomains](../../models/components/applepaymerchantdomains.md) | :heavy_check_mark:                                                                       | N/A                                                                                      |