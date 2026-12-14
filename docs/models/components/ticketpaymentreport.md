# TicketPaymentReport

A payment report that a ticket was created from.

## Example Usage

```typescript
import { TicketPaymentReport } from "@moovio/sdk/models/components";

let value: TicketPaymentReport = {
  reason: "<value>",
  paymentID: "<id>",
  paymentType: "request",
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `reason`                                                                                | *string*                                                                                | :heavy_check_mark:                                                                      | Why the payment was reported, such as `sent-by-mistake` or `suspected-scam`.            |
| `subreason`                                                                             | *string*                                                                                | :heavy_minus_sign:                                                                      | A more specific reason, such as `wrong-person` or `wrong-amount` for `sent-by-mistake`. |
| `paymentID`                                                                             | *string*                                                                                | :heavy_check_mark:                                                                      | ID of the reported payment.                                                             |
| `paymentType`                                                                           | [components.TicketPaymentType](../../models/components/ticketpaymenttype.md)            | :heavy_check_mark:                                                                      | Whether the reported payment is a payout or a request.                                  |