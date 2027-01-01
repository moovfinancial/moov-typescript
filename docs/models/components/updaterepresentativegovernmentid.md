# UpdateRepresentativeGovernmentID

A government ID, such as an SSN or ITIN.

## Example Usage

```typescript
import { UpdateRepresentativeGovernmentID } from "@moovio/sdk/models/components";

let value: UpdateRepresentativeGovernmentID = {};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ssn`                                                                                      | [components.UpdateRepresentativeSsn](../../models/components/updaterepresentativessn.md)   | :heavy_minus_sign:                                                                         | Social security number.                                                                    |
| `itin`                                                                                     | [components.UpdateRepresentativeItin](../../models/components/updaterepresentativeitin.md) | :heavy_minus_sign:                                                                         | Individual taxpayer identification number.                                                 |