# CreateIncrementalSimulationResponse

## Example Usage

```typescript
import { CreateIncrementalSimulationResponse } from "@moovio/sdk/models/operations";

let value: CreateIncrementalSimulationResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    authorizationID: "<id>",
  },
};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `headers`                                              | Record<string, *string*[]>                             | :heavy_check_mark:                                     | N/A                                                    |
| `result`                                               | *operations.CreateIncrementalSimulationResponseResult* | :heavy_check_mark:                                     | N/A                                                    |