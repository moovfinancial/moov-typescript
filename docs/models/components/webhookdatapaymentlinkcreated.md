# WebhookDataPaymentLinkCreated

## Example Usage

```typescript
import { WebhookDataPaymentLinkCreated } from "@moovio/sdk/models/components";

let value: WebhookDataPaymentLinkCreated = {
  code: "uc7ZYKrMhi",
  partnerAccountID: "<id>",
  merchantAccountID: "<id>",
  paymentLinkType: "payment",
  status: "disabled",
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  | Example                                                                      |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `code`                                                                       | *string*                                                                     | :heavy_check_mark:                                                           | Unique code identifying this payment link.                                   | uc7ZYKrMhi                                                                   |
| `partnerAccountID`                                                           | *string*                                                                     | :heavy_check_mark:                                                           | The partner's Moov account ID.                                               |                                                                              |
| `merchantAccountID`                                                          | *string*                                                                     | :heavy_check_mark:                                                           | The merchant's Moov account ID.                                              |                                                                              |
| `paymentLinkType`                                                            | [components.PaymentLinkType](../../models/components/paymentlinktype.md)     | :heavy_check_mark:                                                           | N/A                                                                          |                                                                              |
| `status`                                                                     | [components.PaymentLinkStatus](../../models/components/paymentlinkstatus.md) | :heavy_check_mark:                                                           | N/A                                                                          |                                                                              |