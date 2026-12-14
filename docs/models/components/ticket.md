# Ticket

## Example Usage

```typescript
import { Ticket } from "@moovio/sdk/models/components";

let value: Ticket = {
  ticketID: "<id>",
  number: 84791,
  title: "<value>",
  contact: {
    email: "Icie46@gmail.com",
  },
  status: "on-hold",
  createdOn: new Date("2024-07-26T23:56:58.809Z"),
  updatedOn: new Date("2024-01-27T06:50:15.553Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `ticketID`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `number`                                                                                      | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `title`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `contact`                                                                                     | [components.TicketContact](../../models/components/ticketcontact.md)                          | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [components.TicketStatus](../../models/components/ticketstatus.md)                            | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdOn`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `updatedOn`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `latestMessageOn`                                                                             | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `closedOn`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `foreignID`                                                                                   | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `paymentReport`                                                                               | [components.TicketPaymentReport](../../models/components/ticketpaymentreport.md)              | :heavy_minus_sign:                                                                            | The reported payment and reason, present only on tickets created from a payment report.       |