# RTAAdvice

Details of a decision the card network made without asking Moov.

## Example Usage

```typescript
import { RTAAdvice } from "@moovio/sdk/models/components";

let value: RTAAdvice = {
  standIn: false,
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `networkResponseCode`                                                           | *string*                                                                        | :heavy_minus_sign:                                                              | The raw response code the card network returned.                                |
| `standIn`                                                                       | *boolean*                                                                       | :heavy_check_mark:                                                              | Indicates whether the card network decided through its own stand-in processing. |