# TermsOfServicePayload

Terms of service acceptance is required for every Moov account that uses wallets, send-funds or collect-funds capabilities.

## Example Usage

```typescript
import { TermsOfServicePayload } from "@moovio/sdk/models/components";

let value: TermsOfServicePayload = {
  manual: {
    acceptedDate: new Date("2025-09-16T01:19:22.457Z"),
    acceptedIP: "2001:db8::1",
    acceptedUserAgent:
      "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.71 Safari/537.36",
    acceptedDomain: "https://example.com",
  },
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `token`                                                                                                          | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Generate a token with the [Terms of Service endpoint](https://docs.moov.io/api/moov-accounts/accounts/get-tos/). |
| `manual`                                                                                                         | [components.ManualTermsOfService](../../models/components/manualtermsofservice.md)                               | :heavy_minus_sign:                                                                                               | Describes the acceptance of the Terms of Service. All data is required, and must be from the user.               |