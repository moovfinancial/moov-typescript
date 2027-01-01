# CreateAuthorizationSimulationResponseResult


## Supported Types

### `components.IssuedCardAuthorization`

```typescript
const value: components.IssuedCardAuthorization = {
  authorizationID: "<id>",
  issuedCardID: "<id>",
  fundingWalletID: "<id>",
  network: "shazam",
  authorizedAmount: "-14.89",
  status: "canceled",
  merchantData: {
    networkID: "111111111111111",
    name: "Whole Body Fitness",
    city: "San Francisco",
    country: "US",
    postalCode: "94107",
    state: "CA",
    mcc: "7298",
  },
  createdOn: new Date("2025-03-30T06:30:50.891Z"),
};
```

### `components.AuthorizationSimulationAsyncResponse`

```typescript
const value: components.AuthorizationSimulationAsyncResponse = {
  authorizationID: "<id>",
};
```

