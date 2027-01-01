# WebhookDataAuthorizationExpiring

## Example Usage

```typescript
import { WebhookDataAuthorizationExpiring } from "@moovio/sdk/models/components";

let value: WebhookDataAuthorizationExpiring = {
  merchantAccountID: "<id>",
  partnerAccountID: "<id>",
  authorizationID: "<id>",
  expiresOn: new Date("2027-07-22T00:06:27.141Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `merchantAccountID`                                                                           | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `partnerAccountID`                                                                            | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `authorizationID`                                                                             | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `expiresOn`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |