# CreateOnboardingInviteResponse

## Example Usage

```typescript
import { CreateOnboardingInviteResponse } from "@moovio/sdk/models/operations";

let value: CreateOnboardingInviteResponse = {
  headers: {},
  result: {
    code: "N1IA5eWYNh",
    link: "https://decisive-disk.net/",
    termsOfServiceURL: "https://example.com/terms-of-service",
    scopes: [
      "accounts.read",
    ],
    grantScopes: [
      "transfers.write",
    ],
    capabilities: [
      "issuing.cardholder",
      "collect-funds",
    ],
    feePlanCodes: [
      "merchant-direct",
    ],
    prefill: {
      accountType: "business",
      profile: {
        business: {
          legalBusinessName: "Whole Body Fitness LLC",
        },
      },
    },
    partner: {
      accountID: "<id>",
      accountMode: "production",
      displayName: "Bob's Widgets",
    },
    createdOn: new Date("2026-08-14T06:15:45.847Z"),
  },
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `headers`                                                                  | Record<string, *string*[]>                                                 | :heavy_check_mark:                                                         | N/A                                                                        |
| `result`                                                                   | [components.OnboardingInvite](../../models/components/onboardinginvite.md) | :heavy_check_mark:                                                         | N/A                                                                        |