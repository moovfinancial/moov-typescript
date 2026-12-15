# RTASigningSecret

A secret Moov uses to sign real-time authorization messages (`X-Moov-Signature`).

Moov signs each message with the `primary` secret and, when one exists, the `secondary` secret, one signature for each.

A message is valid if any signature matches a non-retired secret you have, so you can deploy a new secret at any time after you generate it.

## Example Usage

```typescript
import { RTASigningSecret } from "@moovio/sdk/models/components";

let value: RTASigningSecret = {
  signingSecretID: "<id>",
  status: "retired",
  createdOn: new Date("2024-07-07T00:36:07.061Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `signingSecretID`                                                                             | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [components.RTASigningSecretStatus](../../models/components/rtasigningsecretstatus.md)        | :heavy_check_mark:                                                                            | Where a signing secret is in its rotation.                                                    |
| `createdOn`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `retiredOn`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |