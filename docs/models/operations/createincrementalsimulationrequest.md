# CreateIncrementalSimulationRequest

## Example Usage

```typescript
import { CreateIncrementalSimulationRequest } from "@moovio/sdk/models/operations";

let value: CreateIncrementalSimulationRequest = {
  accountID: "<id>",
  authorizationID: "<id>",
  createIncrementalAuthorizationSimulation: {
    amount: "-14.89",
  },
};
```

## Fields

| Field                                                                                                                      | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                                | *string*                                                                                                                   | :heavy_check_mark:                                                                                                         | The Moov business account for which the card was issued.                                                                   |
| `authorizationID`                                                                                                          | *string*                                                                                                                   | :heavy_check_mark:                                                                                                         | The ID of the authorization to increment.                                                                                  |
| `createIncrementalAuthorizationSimulation`                                                                                 | [components.CreateIncrementalAuthorizationSimulation](../../models/components/createincrementalauthorizationsimulation.md) | :heavy_check_mark:                                                                                                         | N/A                                                                                                                        |