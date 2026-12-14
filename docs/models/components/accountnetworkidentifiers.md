# AccountNetworkIdentifiers

Payment network merchant identifiers assigned to an account across enabled card programs.

## Example Usage

```typescript
import { AccountNetworkIdentifiers } from "@moovio/sdk/models/components";

let value: AccountNetworkIdentifiers = {
  accountID: "6e957ee4-d81a-48cd-a0b3-9016c9d50d9d",
  networkIDs: [
    {
      cardBrand: "visa",
      program: "acquiring",
      mid: "100000000001",
    },
    {
      cardBrand: "visa",
      program: "acquiring",
      mid: "000100000002",
    },
    {
      cardBrand: "visa",
      program: "card-present",
      mid: "100000000005",
    },
    {
      cardBrand: "visa",
      program: "push",
      mid: "100000000002",
    },
    {
      cardBrand: "visa",
      program: "pull",
      mid: "100000000003",
    },
    {
      cardBrand: "mastercard",
      program: "acquiring",
      mid: "200000000001",
    },
    {
      cardBrand: "mastercard",
      program: "push",
      mid: "200000000002",
    },
    {
      cardBrand: "mastercard",
      program: "pull",
      mid: "200000000003",
    },
    {
      cardBrand: "discover",
      program: "acquiring",
      mid: "300000000001",
    },
    {
      cardBrand: "amex",
      program: "acquiring",
      mid: "400000001",
    },
  ],
  updatedOn: new Date("2026-12-04T18:00:00Z"),
};
```

## Fields

| Field                                                                                                                                                                                                                                                                | Type                                                                                                                                                                                                                                                                 | Required                                                                                                                                                                                                                                                             | Description                                                                                                                                                                                                                                                          | Example                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                                                                                                                                                                          | *string*                                                                                                                                                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                                                                                   | Unique identifier for the account.                                                                                                                                                                                                                                   | 6e957ee4-d81a-48cd-a0b3-9016c9d50d9d                                                                                                                                                                                                                                 |
| `networkIDs`                                                                                                                                                                                                                                                         | [components.NetworkIdentifier](../../models/components/networkidentifier.md)[]                                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                                                                                                                   | Distinct enabled `(cardBrand, program, mid)` tuples across `acquiring`, `push`, `pull`, and separate `card-present` assignments. Multiple MIDs may be returned for the same brand and program; unconfigured combinations are omitted. Empty when no MIDs contribute. |                                                                                                                                                                                                                                                                      |
| `updatedOn`                                                                                                                                                                                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                                                                                                                        | :heavy_check_mark:                                                                                                                                                                                                                                                   | Timestamp of the latest update among records contributing a MID, or `null` when no MIDs contribute.                                                                                                                                                                  | 2026-12-04T18:00:00Z                                                                                                                                                                                                                                                 |