# AddTerminalApplicationSigningDigestsRequest

## Example Usage

```typescript
import { AddTerminalApplicationSigningDigestsRequest } from "@moovio/sdk/models/operations";

let value: AddTerminalApplicationSigningDigestsRequest = {
  terminalApplicationID: "12345678-1234-1234-1234-123456789012",
  addTerminalApplicationSigningDigests: {
    sha256Digests: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `terminalApplicationID`                                                                                            | *string*                                                                                                           | :heavy_check_mark:                                                                                                 | N/A                                                                                                                | 12345678-1234-1234-1234-123456789012                                                                               |
| `addTerminalApplicationSigningDigests`                                                                             | [components.AddTerminalApplicationSigningDigests](../../models/components/addterminalapplicationsigningdigests.md) | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |                                                                                                                    |