# GovernmentID

A government ID, such as an SSN or ITIN.

## Example Usage

```typescript
import { GovernmentID } from "@moovio/sdk/models/components";

let value: GovernmentID = {};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `ssn`                                              | [components.Ssn](../../models/components/ssn.md)   | :heavy_minus_sign:                                 | Social security number.                            |
| `itin`                                             | [components.Itin](../../models/components/itin.md) | :heavy_minus_sign:                                 | Individual taxpayer identification number.         |