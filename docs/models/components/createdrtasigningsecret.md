# CreatedRTASigningSecret

A new signing secret, including its value. Moov returns the value only once when it is first created.

## Example Usage

```typescript
import { CreatedRTASigningSecret } from "@moovio/sdk/models/components";

let value: CreatedRTASigningSecret = {
  signingSecretID: "<id>",
  status: "retired",
  createdOn: new Date("2025-01-15T07:35:22.699Z"),
  secret: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `signingSecretID`                                                                             | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [components.RTASigningSecretStatus](../../models/components/rtasigningsecretstatus.md)        | :heavy_check_mark:                                                                            | Where a signing secret is in its rotation.                                                    |
| `createdOn`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `retiredOn`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `secret`                                                                                      | *string*                                                                                      | :heavy_check_mark:                                                                            | The secret value. Store it securely. Moov does not return it again.                           |